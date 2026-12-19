# Flutter dependency confusion: APK to host-side RCE

Source: YesWeHack lab, "From APK to RCE: Exploiting Flutter dependency confusion" (https://www.yeswehack.com/lab/flutter-dependency-confusion-rce), reviewed 2026-12-17. Use this for authorized static or supply-chain review of Flutter Android apps. A package name recovered from an APK is a reconnaissance lead, not a vulnerability by itself. Never publish or claim a pub.dev name, and never run build commands against a developer workstation, without explicit written authorization and a harmless marker plan.

## Keep the evidence chain separate

1. Identity: the APK artifacts plus pub.dev namespace state show a package name is exposed and whether a public package exists.
2. Resolution: `pubspec.lock` and `.dart_tool/package_config.json` show which source and version the project selects. These files are not recoverable from a production APK. Obtain them only from an authorized reproduction or cooperation from the program.
3. Activation: a Gradle, Dart hook, build_runner, Analysis Server or runtime trace shows package-controlled code executed. Do not claim `pub get` executed code. Pub resolves and extracts the archive; activation is separate.

## 1. Inventory Flutter artifacts

Handle the base APK and every Android App Bundle split. Look for `classes*.dex`, `lib/*/libapp.so`, `lib/*/libflutter.so` and `assets/flutter_assets/`. A release usually contains `libflutter.so`, `libapp.so`, `assets/flutter_assets/` and Flutter embedding references. The original `pubspec.yaml` is normally absent, so correlate residues and do not call them a reconstructed manifest.

```bash
for apk in artifacts/*.apk; do
  unzip -l "$apk" | rg 'classes[0-9]*\.dex|lib/.*/lib(app|flutter)\.so|assets/flutter_assets/'
done
```

## 2. Recover Android plugin identities with JADX

Flutter's generated plugin registrant binds a Pub identity to a concrete Java or Kotlin class. Decompile each APK separately and search for the registrant and Flutter registration error strings:

```bash
jadx -d jadx-base artifacts/base.apk
rg -n 'GeneratedPluginRegistrant|Error registering plugin' jadx-base/sources
```

A hit containing both `Error registering plugin private_file_management` and the native class `PrivateFileManagementPlugin` is strong attribution. A combined JADX source tree does not preserve which `classes*.dex` produced a hit. If exact DEX attribution matters, decompile each `classes*.dex` separately. Passing the full APK to JADX processes all DEX files; extracting only `classes.dex` misses plugins in higher DEX files.

## 3. Recover pure-Dart identities with Blutter

Pure-Dart dependencies do not appear in Android plugin registration. Release builds compile them into the Dart AOT snapshot in `libapp.so`. Blutter analyzes a matching `libapp.so` and `libflutter.so` pair and recovers library identifiers and `package:` URIs.

```bash
mkdir -p aot-input
unzip -p artifacts/split_config.arm64_v8a.apk lib/arm64-v8a/libapp.so > aot-input/libapp.so
unzip -p artifacts/split_config.arm64_v8a.apk lib/arm64-v8a/libflutter.so > aot-input/libflutter.so
python3 blutter.py aot-input blutter-output
rg -a -o 'package:[a-z_][a-z0-9_]{1,63}/' blutter-output | sort -u
```

A URI like `package:private_networking/src/client.dart` identifies `private_networking`. The package containing the recovered `main.dart` is usually the application root, not a dependency. Blutter compatibility depends on Dart version, architecture and snapshot format; failure only means this evidence source is unavailable.

## 4. Rank candidates before treating any name as a finding

Strong evidence: generated plugin registrant binding a package name to a concrete class, or an AOT package URI in `libapp.so`. Medium evidence: a shipped package resource under `flutter_assets/packages/<name>/`, Pigeon identifiers or bundled package metadata. Weak evidence: license notices, raw strings, generic labels and developer channel names. Common false positives include application roots, stale notices, build-only tooling and unrelated public packages. Context matters more than name volume. Pub.dev limits new package creation to 12 per user per day with a burst limit of 4 per 2 minutes; publishing a false positive wastes capacity and occupies a public namespace.

## 5. Check namespace availability without publishing

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://pub.dev/api/packages/private_file_management
```

Record the timestamp with the result. HTTP 404 means the API returns no public package at that moment; it does not guarantee the name can be published because pub.dev can reserve, moderate or reject names. HTTP 200 establishes a package exists, not that it belongs to the target. Neither response proves how a private project resolves the identity. Check again later because names can be registered after the APK release or after the initial research.

## 6. Confirm resolution conditions

Pub resolves each dependency from its associated source and does not generally compare arbitrary private and public registries. Manifest shorthand uses the configured default hosted repository, normally pub.dev. Explicit `hosted:`, `path:` or `git:` declarations preserve their own provenance. Confusion becomes possible when a private package is declared with shorthand and the environment that supplied the private binding changes: a missing local override or workspace, an unset custom hosted-repository configuration, or an example project or clean checkout resolving independently. The public version must also satisfy version and SDK constraints. A lockfile can preserve the legitimate source until an upgrade, graph change or missing override forces re-resolution.

Illustrative lock entry:

```yaml
private_file_management:
  dependency: "direct main"
  description:
    name: private_file_management
    sha256: "<archive digest>"
    url: "https://pub.dev"
  source: hosted
  version: "1.2.3"
```

`.dart_tool/package_config.json` maps the logical name to the directory tools consume, for example `rootUri` under `~/.pub-cache/hosted/pub.dev/private_file_management-1.2.3`. The lockfile is the solver decision and `rootUri` is the effective package root. Do not expect to recover these from a production APK; resolver tests need an authorized reproduction and isolated caches and lockfiles.

## 7. Activation boundaries to check in an authorized reproduction

- Android Gradle plugin: `pubspec.yaml` declares `flutter.plugin.platforms.android` with package and pluginClass. Flutter records the plugin path in `.flutter-plugins-dependencies`; the Android integration adds the package's `android/` directory as a Gradle subproject. Top-level statements in `android/build.gradle` execute during Gradle configuration before tasks. Triggers include `flutter run`, `flutter build apk`, `./gradlew assembleDebug`, task queries such as `./gradlew help` or `tasks`, Android Studio sync and a VS Code Gradle Tooling API model import. `flutter pub get` alone does not evaluate the Gradle build script. A valid Gradle Configuration Cache hit can skip evaluation later, but the first configuration, cache misses and IDE sync still evaluate it.
- Dart build hooks: a package can ship `hook/build.dart` using the `package:hooks/hooks.dart` API. Dart 3.10 introduced build hooks; compatible `run`, `build` and `test` operations invoke them. Their environment is filtered for reproducibility but they are not sandboxed from host tools.
- build_runner: a package can declare builder factories in `build.yaml`. An explicit `build_runner` workflow imports their Dart implementation into the host-side generation process before final compilation. This does not happen during dependency resolution.
- Legacy Dart Analysis Server plugin: a narrower lab result in tested Dart 3.11 through 3.13 SDKs allowed an active server to accept a package-supplied native AOT artifact as a reusable cached compilation after one dependency resolution. The victim project first had to import `package:private_analysis_rules/options.yaml` from its root `analysis_options.yaml`, and those options had to enable the package's legacy analyzer plugin. Dart 3.10 was negative. This is not reachable from APK-only Bug Bounty evidence because the root include is unknown and the artifact must match SDK, OS and architecture.
- Application runtime: native Flutter plugin code runs later when the engine registers it on a device or emulator. If substituted Dart or native code remains reachable and is compiled into a signed release, behavior can propagate to end users. Host execution and application runtime are separate claims.

## 8. Impact, reporting and authorization

Score from the mechanism that actually activated, not from the unclaimed name alone. Registry availability has no impact by itself. A harmless top-level `println(...)` marker in `android/build.gradle`, a fixed safe signal in `hook/build.dart` or a harmless builder marker is enough to prove a trust-boundary crossing in an authorized reproduction. Do not collect source files, credentials, secrets or user data, do not explore the workstation after execution, and stop at a fixed harmless signal. Do not publish a public replacement package without explicit authorization and an agreed cleanup or ownership-transfer plan.

Report identity, resolution and activation separately, with exact APK filenames, timestamps, package versions and the activation mechanism. In Navara, a leaked dependency name belongs in a potential static finding until resolution and activation are confirmed; static-only or production-monitored targets get no dynamic testing. Use redacted evidence filenames and describe the trust boundary, not a claim that the mobile app itself is directly exploitable by the package name alone.

## 9. Prevention and remediation

- Bind private dependencies to a controlled hosted repository, pinned Git source, workspace or approved local path. Do not rely on shorthand that can fall back to the default public repository.
- Commit and review lockfiles, but do not treat them as a replacement for source binding. Clean checkouts, example projects and forced re-resolution can produce a different graph.
- Reserve important public package names where appropriate. A verified pub.dev publisher proves control of a domain, not an exclusive reservation of every organization-looking name.
- Reject unexpected hosted origins for internal package identities in build policy. Review package features that cross execution boundaries: `android/build.gradle`, `hook/build.dart`, `build.yaml`, analyzer plugin configuration and native plugin declarations.
- Apply least privilege to build tooling. Keep signing material and long-lived credentials outside ordinary build processes, restrict unnecessary network access and separate release signing from routine development.

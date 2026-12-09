---
name: iphone-device-build
description: "Build, sign, install, and launch the native VocabularyWidget app on the user's physical iPhone. Use when asked to run this app on iPhone or install an iOS demo. Not for the Unity game, Simulator-only testing, TestFlight, or App Store distribution."
---

# Build and run VocabularyWidget on an iPhone

## Project

- Native SwiftUI app and WidgetKit extension: `VocabularyWidget.xcodeproj`
- App scheme: `VocabularyWidgetApp`
- Host target: `VocabularyWidgetApp`; extension target: `VocabularyWidgetExtension`
- Minimum iOS version: 17.0
- This is separate from the Unity `WordShooter` project.

## 1. Preflight

1. Read the current request and preserve all existing source and user data. Check `git status --short` and preserve unrelated worktree changes.
2. Verify Xcode and the currently paired device:

   ```bash
   xcode-select -p
   security find-identity -v -p codesigning
   xcrun devicectl list devices
   ```

3. Verify the Apple Development team, signing identity, device name/UDID, app bundle identifier, and App Group before using them. Do not infer that the Unity game's signing setup automatically applies to this app.
4. Use a fresh build directory outside the source tree. Do not remove previous builds or erase app data.

### Deployment version preparation

- Verify the Mac's local date with `date '+%Y.%m.%-d %Z'` before preparing an authorized deployment. Use `MARKETING_VERSION=yyyy.M.d` (three numeric components) and `CURRENT_PROJECT_VERSION=N` in all four host/extension Debug/Release target configurations. Do not use a four-part iOS marketing version.
- The app derives its `dd.MM.yyyy.N` footer only from `Bundle.main`'s `CFBundleShortVersionString` and `CFBundleVersion`; do not add a separate date literal, runtime clock, or runtime counter.
- Determine N from the last evidenced successful physical-iPhone installation AND launch: the next deployment on that same local day increments N by one; a new local day starts at 1. Verify the deployed metadata and success logs, not just the current source settings. If that evidence is missing or ambiguous, resolve it before choosing a counter.
- Preparing or compiling a build does not consume N. Failed build/install/launch attempts retain the pending N for same-day retries; only a successful installation plus launch consumes it. If the local day changes before retrying, prepare the new date with N=1.
- Successful physical deployment: `2026.11.15` / `1` (`15.11.2026.1`) on PQV IPhone (iPhone 17 Pro Max, UDID `00008150-000215C11E12401C`). Release build, signing, host/extension metadata and App Group entitlements, in-place installation, and `devicectl` launch all succeeded on 2026-11-15 (+07). Evidence: `/private/tmp/VocabularyWidgetBuilds/iphone-20261115-hOqzvJ/` contains `xcodebuild.log`, `install.log`, `launch.log`, and signed derived-data. The next successful deployment on the same local day uses build `2`; a new local day starts at `1`.
- Pending physical deployment: `2026.11.15` / `2` (`15.11.2026.2`) on PQV IPhone (UDID `00008150-000215C11E12401C`). Signed Release build and in-place installation succeeded, but iOS rejected launch because the phone was locked. Counter `2` was not consumed on that date; only retry that installed build for a same-day retry. On a new local date, start that date at build `1`. Evidence: `/private/tmp/VocabularyWidgetBuilds/iphone-20261115-nOQkJn/` (`xcodebuild.log`, `install.log`, `launch.log`, signed derived-data).
- Pending physical deployment: `2026.11.24` / `1` (`24.11.2026.1`). The signed Release build failed because Xcode has no Apple Developer account configured and no development provisioning profiles for the app or extension. The Keychain contains a valid Apple Development identity, but no app was installed or launched; counter `1` remains pending for this date. Evidence: `/private/tmp/VocabularyWidgetBuilds/iphone-20261124-kqU6c8/xcodebuild.log`. Add the existing developer account to Xcode and retry build `1` if still on this local date; a later local date starts at `1`.
- Successful physical deployment: `2026.11.29` / `1` (`29.11.2026.1`) on PQV IPhone (UDID `00008150-000215C11E12401C`). Signed Release build and in-place installation succeeded; the first launch was denied until the developer profile was trusted, then a manual `devicectl` launch succeeded on 2026-11-29 (+07). The next successful deployment on that date uses build `2`. Evidence: `/private/tmp/VocabularyWidgetBuilds/iphone-20261129-6ZEaHL/` (`xcodebuild.log`, `install.log`, `launch.log`, `launch-retry.log`). The MCP server disconnected before recording this launch, so its state file may still show the counter as pending.
- Successful physical deployment: `2026.12.9` / `1` (`09.12.2026.1`) on PQV IPhone (UDID `00008150-000215C11E12401C`). Signed Release build and in-place installation succeeded; after trusting the developer profile on the phone, `devicectl` launch succeeded on 2026-12-09 (+07). The deployment MCP rejected its generated build ID because the date omitted zero-padding, so install and launch used the documented manual `devicectl` fallback. The next successful deployment on this date uses build `2`. Evidence: `/private/tmp/VocabularyWidgetBuilds/iphone-2026129-dQ1rYt/` (`xcodebuild.log`, `install.log`, `launch.log`, `launch-retry.log`, signed derived-data).
- Before installation, verify the built host and embedded extension plists both contain the prepared `CFBundleShortVersionString` and `CFBundleVersion`; settings or an unsigned compile alone are not deployment evidence.

### Last observed configuration (verify before reuse)

- Verified on 2026-10-31: team `PD2729ZJNT` (the signing certificate subject `OU`; the `G9266R466P` in the certificate name is NOT the team ID and fails with "No Account for Team").
- App `com.phanquocviet.VocabularyWidget`, extension `com.phanquocviet.VocabularyWidget.WidgetKit`, App Group `group.com.phanquocviet.VocabularyWidget` (both entitlement files, `Shared/WidgetProgressStore.swift`, `Tests/run_progress_checks.sh`).
- Device: "PQV IPhone", iPhone 17 Pro Max, UDID `00008150-000215C11E12401C`. It may show `unavailable` until the phone is unlocked/connected; recheck `devicectl list devices`.
- Release signed build, install, and launch succeeded with these values.

## Build evidence and device-only behavior

- Keep the complete `xcodebuild` log in the build directory outside the source tree. Require both a zero exit code and `** BUILD SUCCEEDED **`; never report a failed build as successful because other checks passed.
- If a build fails, identify the first actionable diagnostic and classify it as a source, configuration/signing, or toolchain/environment failure. Keep compilation, signing, device availability, installation, and launch outcomes distinct.
- For behavior that reproduces only on a physical device—especially audio, App Intents, or background execution—capture a persistent device-side log before changing behavior. Copy the log from the device with `devicectl device copy from` and preserve it with the build evidence.
- Group device log events by `pid` and record how each process was launched (widget intent cold launch, user opening the app, or `devicectl` launch). These paths can behave differently. For widget audio checks, install the app and test by invoking the widget; do not launch the app with `devicectl process launch` first.

## MCP workflow

This workspace provides a local `vocabularywidget-iphone-deploy` MCP server in `tools/iphone-deploy-mcp/`, registered through `.vscode/mcp.json`. When available, use `iphone_preflight`, `iphone_build`, `iphone_install`, and `iphone_launch` in that order; use `iphone_deployment_status` to inspect the recorded result. `iphone_install` and `iphone_launch` are separate so a failed launch can be retried without rebuilding or consuming the counter. The server verifies the signing team, identifiers, App Group, built signatures and version metadata, keeps logs outside the source tree, and records the counter only after launch succeeds. Automatic provisioning may contact Apple.

Set it up with `npm install` from `tools/iphone-deploy-mcp/`, then reload VS Code. If the MCP server is unavailable, follow the manual commands below and keep this skill's verification gates unchanged.

## 2. Build and sign

Choose identifiers already available to the user's team, update the project/entitlements as needed, and confirm the configured Apple Development identity before invoking provisioning. Automatic provisioning may contact Apple's services. Do not create a new Apple account, switch teams, or reuse the Unity app's bundle identifier.

From the `VocabularyWidget` directory, create and record a unique output directory:

```bash
set -e
BUILD_ROOT="/private/tmp/VocabularyWidgetBuilds"
mkdir -p "$BUILD_ROOT"
VW_BUILD="$(mktemp -d "$BUILD_ROOT/iphone-$(date +%Y%m%d-%H%M%S)-XXXXXX")"
printf 'Build directory: %s\n' "$VW_BUILD"
```

After replacing `TEAM_ID` with the verified team, build the signed device app:

```bash
xcodebuild -project VocabularyWidget.xcodeproj \
  -scheme VocabularyWidgetApp -configuration Release \
  -destination 'generic/platform=iOS' \
  -derivedDataPath "$VW_BUILD/derived-data" \
  -allowProvisioningUpdates \
  DEVELOPMENT_TEAM=TEAM_ID \
  CODE_SIGN_STYLE=Automatic \
  CODE_SIGN_IDENTITY="Apple Development" \
  build > "$VW_BUILD/xcodebuild.log" 2>&1
```

Require exit code 0 and `** BUILD SUCCEEDED **`. If it fails, inspect focused error excerpts from the log. Find the host `.app` under `derived-data/Build/Products/Release-iphoneos`; verify its signature, bundle identifier, team, and App Group entitlements before installing.

## 3. Install and launch

Use the verified device UDID and the actual host `.app` path:

```bash
xcrun devicectl list devices
xcrun devicectl device install app --device DEVICE_UDID "/absolute/path/to/VocabularyWidgetApp.app"
xcrun devicectl device process launch --device DEVICE_UDID APP_BUNDLE_ID
```

Run installation and launch as separate steps; launch only after installation succeeds. Do not uninstall the existing app or reset its App Group data. A successful app launch does not automatically add the widget to the Home Screen: open the widget gallery on the iPhone and add **Vocabulary Widget** if it is not already there.

If the device is unavailable, report the exact `devicectl` result and ask the user to unlock/trust the iPhone, enable Developer Mode if needed, or reconnect it by USB. Do not claim the app is on the phone unless installation and launch both succeed.

## 4. Finish

- Keep the successful signed build and logs available; report their exact locations.
- Report build, signing, installation, and launch as separate outcomes.
- Ask the user to check the app's topic list and the widget's word, Vietnamese meaning, part of speech, and example on the phone.
- Do not commit, push, upload, or start TestFlight/App Store distribution unless requested.

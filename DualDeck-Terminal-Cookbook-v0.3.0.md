# Dual Deck
## Terminal command cookbook
**Companion to the DIY build prompt | Reference v0.3.0 | 20 December 2026**

**Conceived, designed and physically validated by Don W. Voorhies.**

Developed using OpenAI’s ChatGPT through an iterative, human-directed software development process. Originally developed on 20 December 2026.

**Copyright © 2026 Don W. Voorhies, to the extent copyright subsists.** This documentation (PDF and Markdown) is licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0): https://creativecommons.org/licenses/by-sa/4.0/

### How to use this cookbook
The build prompt describes what to create. This companion tells the human developer how to build, install, diagnose and test it. The commands assume the supplied v0.3.0 source archive or an equivalent generated project with the same layout. Use the actual paths, versions and MIDI port IDs on your machine. Read each block before running it; commands are not one giant install script.

**Evidence:** The original Android 10 Lenovo Tab M10 HD (TB-X306F) was built using Ubuntu MATE and tested with Mixxx on Ubuntu MATE 26.04, Omarchy (Arch Linux) and Windows 11. The source baseline passed local automated logic tests. The Linux workflow below reconstructs the development session; PowerShell, additional SDK setup, checksum and release-signing recipes are reference alternatives, not separately executed on the target machines. No universal Android 7–9 or 32-bit physical compatibility claim is made.

**AS IS.** This document and the reference implementation are supplied for DIY and experimental use without express or implied warranties, including reliability, fitness for purpose, accuracy, compatibility or non-infringement. Users must review, build, license, test and operate their own software and maintain backups. To the fullest extent allowed by applicable law, the project originator and contributors accept no liability for loss or damage resulting from use, modification, redistribution or inability to use the material or resulting software. Non-excludable rights and liabilities are unaffected. Dual Deck is independent; references to OpenAI, Ableton and Mixxx do not imply endorsement or support. Third-party terms still apply.

The documentation licence does not automatically govern independently generated software. Dual Deck's own application/source is designated for GNU GPL version 3 upon distribution, subject to dependency review and corresponding-source obligations. Mixxx mapping licensing still requires separate review. Debug-signed APKs are for local testing only.

---

## 1. Prepare the development environment
Use a terminal on Ubuntu MATE (or another suitable Linux distro). Java 17, Node 24, npm, Android Studio/SDK, ADB and SDK components must be available. The project requires the exact NDK version pinned below, not simply the latest NDK installed. Build tools can be newer than the target device's Android OS.

**Inspect the environment (run from anywhere):**

```bash
echo "=== Java ==="
java -version
echo "=== Node.js ==="
node -v
npm -v
echo "=== Android SDK ==="
SDK="${ANDROID_HOME:-${ANDROID_SDK_ROOT:-$HOME/Android/Sdk}}"
echo "$SDK"
ls "$SDK/platforms"
ls "$SDK/build-tools"
ls "$SDK/ndk"
"$SDK/platform-tools/adb" version
```

| Reference build setting | Value |
|---|---|
| Java / Node | Java 17 / Node 24 recommended |
| React Native / Gradle | 0.83.1 / wrapper 9.0.0 |
| compileSdk / targetSdk | 36 / 36 |
| minSdk / Build Tools | 24 / 36.0.0 |
| NDK / Kotlin | 27.1.12297006 / 2.1.20 |

If Android Studio does not start, locate its launcher rather than reinstalling everything blindly:

```bash
command -v android-studio
command -v studio
find /opt /usr/local "$HOME" -maxdepth 6 \
  -type f -name studio.sh 2>/dev/null
find "$SDK" -type f -name sdkmanager 2>/dev/null
# Example, ONLY if this is your identified installation:
# /opt/android-studio/bin/studio.sh
```

Use Android Studio's SDK Manager to install Android SDK Platform 36, Build Tools 36.0.0, Platform-Tools, and NDK (Side by side) 27.1.12297006 (Show Package Details). If using SDK command-line tooling instead, install it first and follow the current Android documentation; if sdkmanager is absent, do not assume the SDK itself is missing. In the actual session the initial NDK directory did not exist, and a newer NDK was installed before the successful build. The Gradle project's pinned version remains authoritative.

---

## 2. Install dependencies and build
**Run from the new project directory.** If the reference ZIP is in Downloads, extract into a fresh projects folder; if using an AI-generated project, skip extraction and use its actual root. Do not overwrite an existing working tree.

```bash
mkdir -p "$HOME/projects"
unzip -l "$HOME/Downloads/DualDeck_v0.3.0_source.zip"
# Extract only if DualDeck-0.3.0 does not exist yet:
unzip -n "$HOME/Downloads/DualDeck_v0.3.0_source.zip" \
  -d "$HOME/projects"
cd "$HOME/projects/DualDeck-0.3.0"
pwd
ls -l package.json package-lock.json android/gradlew
export ANDROID_HOME="$HOME/Android/Sdk"
export PATH="$ANDROID_HOME/platform-tools:$PATH"
npm ci
```

Use your actual SDK location if different. A project with a proper lockfile should use npm ci for reproducible dependency installation. During the original session, npm ci was initially run from the home directory and failed with EUSAGE. Changing to the project root fixed it. If a freshly generated project does not have a package-lock.json, first resolve the intended dependency versions and run npm install to create one; retain the resulting lockfile. Do not replace a known-good lockfile casually.

```bash
# From the project root:
npm run typecheck
npm test -- --runInBand
npm run test:core
# Optional: inspect lint and dependency audit findings
npm run lint
npm audit
# Build the offline, local test APK:
cd android
./gradlew assembleRelease
ls -lh app/build/outputs/apk/release/
```

The development build's release variant uses a debug signing certificate. It bundles JavaScript for offline testing: it is not a distributable production release. The first native build may take several minutes while downloading dependencies and compiling; wait for its actual exit status. The v0.1.0 build finished in 6m 39s; v0.2.0 took 3m 21s on the development machine. These are historical examples, not promised build times.

If npm reports deprecations or vulnerabilities, inspect the audit report and document impact. The original npm install reported 40 findings. Do not automatically run npm audit fix --force, which may change the dependency graph and minimum Android compatibility. Confirm changes with a clean build and tests.

**Windows build equivalent (PowerShell; reference only):** from the project root set the SDK path, then use the Windows Gradle wrapper.

```powershell
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
$env:Path = "$env:ANDROID_HOME\platform-tools;$env:Path"
npm ci
cd android
.\gradlew.bat assembleRelease
```

---

## 3. Inspect the APK and install it
Run from the project's android directory after a successful build:

```bash
APK="app/build/outputs/apk/release/app-release.apk"
ls -lh "$APK"
"$ANDROID_HOME/build-tools/36.0.0/aapt" dump badging "$APK" \
  | grep -E "package:|sdkVersion:|targetSdkVersion:|native-code:"
```

**Expected for the v0.3.0 reference:** package com.dualdeck, versionName 0.3.0, versionCode 3, sdkVersion 24, targetSdkVersion 36, native-code arm64-v8a, armeabi-v7a, x86 and x86_64. This is the build configuration to verify, not a quotation of a captured 0.3.0 badging result. The actual v0.2.0 APK badging confirmed API 24, target 36 and all four ABIs. Inspect each new APK; the correct metadata does not prove that every Android 7 device works.

On the Android device, enable Developer options and USB debugging for this installation procedure. Connect using a data cable, accept the computer authorization prompt only for your own trusted development computer, and run:

```bash
adb devices -l
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.product.cpu.abilist
adb shell pm list features | grep midi
```

Don's tablet reported Android 10, arm64-v8a / armeabi-v7a / armeabi, and feature:android.software.midi. A positive feature check is not proof of working USB peripheral MIDI. The on-device app diagnostics show further capability information.

```bash
# First install (from the android directory):
adb install "$APK"
# Update an existing installation with the same signing key:
adb install -r "$APK"
```

Choose the command appropriate to your situation, not both consecutively. A successful install normally prints Success. An install may require interaction with Android's security or app-verification UI. Verify the APK's provenance; do not disable device protection to get past a warning.

If adb says "no devices/emulators found", check cable, USB debugging, device authorization and USB mode; retry adb devices -l. If the device is unauthorized, unlock the tablet and review the prompt. If several devices are connected, select the intended device using adb -s SERIAL (copy your actual serial privately). For a certificate mismatch, first check whether the APK has the expected signature; uninstalling the old app deletes its local app data. Do not uninstall automatically or bypass signature verification.

---

## 4. Prove real USB MIDI communication
The computer is the USB host and the Android device is the USB MIDI peripheral. Disconnect/reconnect if necessary. In Android USB preferences choose MIDI or MIDI device, not file transfer. ADB may disappear when changing mode; that alone does not mean MIDI is broken. Open Dual Deck, choose USB / MIDI, refresh, select the appropriate endpoint (often Android USB Peripheral), and connect. No host mixer defaults should be transmitted at connection.

On Linux use ALSA MIDI tools. If missing, install alsa-utils using your distro's package manager (e.g. sudo apt install alsa-utils on Ubuntu; sudo pacman -S alsa-utils on Omarchy). Confirm the package and repository on your own system. First enumerate:

```bash
aconnect -l
aseqdump -l
amidi -l
```

The original session showed a Lenovo TB-X306F MIDI 1 endpoint, ALSA sequencer client 32:0 and raw MIDI device hw:4,0,0. These are **examples only**; hotplug and startup can change IDs. Substitute your actual values.

```bash
# Option A: sequencer monitor, use actual CLIENT:PORT
aseqdump -p 32:0
# Press Ctrl+C to stop the monitor.
# Option B: raw byte monitor, use actual DEVICE
amidi -p hw:4,0,0 -d
# Press Ctrl+C to stop the monitor.
```

Use one monitor at a time: quit it before attempting another monitor or enabling the Mixxx controller. Move one physical control or use USB / MIDI diagnostic CC. Compare the app's TX indication against received bytes. Example: the diagnostic slider sending channel 16, CC 30, value 127 should encode BF 1E 7F. In the original session, the sequencer test initially showed no messages even though the app logged TX; raw MIDI monitoring subsequently confirmed corresponding host bytes. A TX log alone is not proof of delivery.

| MIDI action | Expected wire bytes (hex) |
|---|---|
| Channel 1 fader, value 100 | B0 07 64 |
| Channel 2 fader, value 100 | B1 07 64 |
| Master fader, value 100 | BF 07 64 |
| Crossfader centre, value 64 | BF 0A 40 |
| Diagnostic CC, value 127 | BF 1E 7F |
| Request host state | BF 1F 7F |

On Windows, confirm the tablet appears as a MIDI controller in Mixxx Preferences > Controllers. A Windows terminal raw-MIDI monitor recipe is not supplied because one was not needed for the observed Windows test. Retain the same cable and Android MIDI mode on all hosts.

---

## 5. Install the matching Mixxx preset
Use the original, version-matched XML and JavaScript files, not a hand-edited MIDI Learn export as the universal preset. Close Mixxx first; keep earlier presets as fallback. The full source archive includes mappings/mixxx. From the project root:

```bash
cd "$HOME/projects/DualDeck-0.3.0"
ls -l mappings/mixxx/DualDeck-v03*
flatpak info org.mixxx.Mixxx
```

If flatpak info shows Mixxx is installed as a Flatpak, use the Flatpak user path. The original Ubuntu MATE test was Mixxx 2.5.6 Flatpak. The conventional installation typically uses the other path below. Choose **one**, after confirming the installation; creating a directory in the wrong location won't make Mixxx see the files.

```bash
# Flatpak Linux:
MAP_DIR="$HOME/.var/app/org.mixxx.Mixxx/.mixxx/controllers"
# Conventional Linux instead:
# MAP_DIR="$HOME/.mixxx/controllers"
ls -ld "$MAP_DIR"
# Only after verifying this is the correct settings directory:
mkdir -p "$MAP_DIR"
cp -i mappings/mixxx/DualDeck-v03.midi.xml "$MAP_DIR/"
cp -i mappings/mixxx/DualDeck-v03-scripts.js "$MAP_DIR/"
ls -lh "$MAP_DIR"/DualDeck-v03*
```

The -i flag asks before overwriting an existing file. If you have personal MIDI Learn changes, back them up before using the canonical version. For a separately downloaded mapping ZIP, extract both files to a known directory and change the copy source accordingly.

**Windows:** with Mixxx closed, from the project root in PowerShell, use the conventional settings directory only if confirmed for your installation:

```powershell
$map = Join-Path $env:LOCALAPPDATA 'Mixxx\controllers'
Get-ChildItem (Split-Path $map)
# Confirm this is the actual Mixxx settings location.
New-Item -ItemType Directory -Force $map | Out-Null
Copy-Item 'mappings\mixxx\DualDeck-v03.midi.xml' $map -Confirm
Copy-Item 'mappings\mixxx\DualDeck-v03-scripts.js' $map -Confirm
Get-ChildItem $map -Filter 'DualDeck-v03*'
```

Reopen Mixxx. Preferences > Controllers > Android MIDI device. Select "Dual Deck - Mixer + Decks 0.3", enable, apply. If the device name differs from the reference Lenovo, select the preset manually. If Enabled cannot be ticked, confirm that the matching mapping is discoverable in the correct settings folder. Mixxx's Preferences > Library > Open Mixxx Settings Directory can help identify the correct location; inspect the controllers subdirectory.

On the tablet, request host state (USB / MIDI). Choose the proper 3-band EQ with kills and Quick Effect filter in Mixxx. Verify controls with master down before performing. Do not use MIDI Learn to replace script bindings for nudges, beatsync or scratch touch; the scripted watchdogs and feedback depend on them.

---

## 6. Troubleshoot, validate and preserve
Before using the controller at a performance, validate both channels, faders, PFL, six kills and restoration, play/pause, nudge release, sync, CDJ and vinyl modes. Test both independent wheels and safe release on disconnect with master down. Reconnect and request state. No control vinyl is required for tests of the on-screen Vinyl mode; it is not Mixxx DVS control-vinyl mode. Scratch/turntablist performance has not been demonstrated.

| Symptom | First action |
|---|---|
| Android Studio won't start | Locate the launcher; inspect SDK separately |
| npm ci EUSAGE | Check pwd and package-lock.json |
| Missing SDK or NDK | Check Gradle's specific requirements; SDK Manager |
| adb no devices | Check cable, debugging, USB mode, phone authorization |
| adb install missing filename | Supply path to the actual built APK |
| App TX but no host bytes | Verify mode/endpoint and try correct ALSA monitor |
| Controller listed but disabled | Confirm matching XML/JS and preset |
| Mapping folder won't open | Verify Flatpak vs conventional settings path |
| Nudge/scratch doesn't release | Stop playback, master down; check canonical script and reconnect |
| Older Android cannot install | Inspect minSdk, ABIs, device's OEM MIDI feature |

Export your personalised mappings without overwriting the baseline. Close Mixxx, set MAP_DIR to its actual controllers folder as in section 5, then:

```bash
BACKUP="$HOME/DualDeck-mapping-backup-$(date +%Y%m%d-%H%M%S)"
mkdir "$BACKUP"
cp -i "$MAP_DIR"/DualDeck-v03.midi.xml "$BACKUP/"
cp -i "$MAP_DIR"/DualDeck-v03-scripts.js "$BACKUP/"
ls -lh "$BACKUP"
cmp "$MAP_DIR/DualDeck-v03.midi.xml" \
    "$HOME/projects/DualDeck-0.3.0/mappings/mixxx/DualDeck-v03.midi.xml"
```

A cmp difference indicates the XML differs, not that it is incorrect or that the JS has changed. Inspect a diff before merging. Transfer a consistent version-matched pair to other computers. Never casually replace the canonical scripted preset with modifications made by MIDI Learn.

Record the exact model, API, ABIs, software versions, endpoint names, tested controls and observed problems. Omit serial numbers, usernames and private paths from public logs. Distinguish an automated test from a real DJ test. The original user reported a successful transition and satisfactory operation across three host OS families, not a formal exhaustive hardware certification.

---

## 7. Release hygiene (for a future public build)
These release steps are forward-looking, not proof that the current debug-signed APK is production-ready. Preserve the proven source archive, XML/JS pair, APK and build log. Use a private release signing key created locally in Android Studio (Generate Signed Bundle / APK) or an equivalent reviewed Gradle configuration. Keep the key and all passwords outside Git, shared messages and public ZIPs; back up them securely. Do not distribute the reference debug-signed APK. A public release key must never be embedded in the repository. New versions need increasing versionCode and the correct signing identity. Replacing the development certificate may require uninstalling the earlier test installation, losing local data.

**Validate a signed release APK** (run after configuring release signing; select the actual file):

```bash
APK="app/build/outputs/apk/release/app-release.apk"
"$ANDROID_HOME/build-tools/36.0.0/apksigner" \
  verify --verbose --print-certs "$APK"
sha256sum "$APK"
```

Run from the android directory, or adapt APK to the actual signed output path. Verify that the reported certificate belongs to your independent private release key, not the template debug key. Share the checksum and certificate fingerprint, never the private key. To create a checksum file locally:

```bash
sha256sum "$APK" > "$APK.sha256"
sha256sum -c "$APK.sha256"
```

**For Windows (PowerShell):**

```powershell
Get-FileHash 'path\to\signed-release.apk' -Algorithm SHA256
```

A checksum is an integrity check, not by itself proof of authenticity. Before publication, review dependency licences/security, include required notices, complete GPL v3 corresponding-source obligations for distributing the APK, decide the separate mapping licence, and retest the actually signed release on the tablet and target hosts. Document both verified and unverified Android versions. Keep the CC BY-SA 4.0 cookbook and build prompt with the release documentation.

### Upstream references
- Android SDK setup and NDK: https://developer.android.com/studio/projects/install-ndk
- Android SDK command-line tools: https://developer.android.com/tools/sdkmanager
- Android Debug Bridge: https://developer.android.com/tools/adb
- Android app signing: https://developer.android.com/studio/publish/app-signing
- APK signature verification: https://developer.android.com/tools/apksigner
- Mixxx controller configuration: https://manual.mixxx.org/2.5/en/chapters/controlling_mixxx.html
- GNU GPL version 3: https://www.gnu.org/licenses/gpl-3.0.html

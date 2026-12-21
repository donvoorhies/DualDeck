# Dual Deck
## The DIY build prompt
**Reference implementation: v0.3.0 | 20 December 2026**


**Conceived, designed and physically validated by Don W. Voorhies.**

Developed using OpenAI’s ChatGPT through an iterative, human-directed software development process.

Originally developed on 20 December 2026.

**Copyright © 2026 Don W. Voorhies, to the extent copyright subsists.** This documentation (PDF and Markdown) is licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0): https://creativecommons.org/licenses/by-sa/4.0/

A standalone, source-grounded specification for generating a two-deck Android USB MIDI DJ controller with an AI coding assistant, not a transcript of the original prompts.

### How to use this document
Copy the complete prompt into a coding assistant with workspace access; use Markdown for copying and PDF for printing. Supply your own Android SDK, development machine, phone/tablet and Mixxx. Work in a new branch or directory. No original Dual Deck source is needed, but an independent build may require iteration to work.

The baseline was built and installed by Don on a Lenovo Tab M10 HD (TB-X306F), Android 10; DJ use was reported satisfactory with Mixxx on Ubuntu MATE 26.04, Omarchy (Arch Linux) and Windows 11. Android 7–9 and other device models have not been verified. Jog-wheel cueing/nudging was judged responsive; scratch fidelity and formal fault-injection tests remain unverified. Small EQ kill targets are a known ergonomic limitation. The original, scripted Mixxx preset is the reference contract; individual MIDI Learn edits are not part of it.

**Software licensing:** Dual Deck’s own application and React Native source are designated for GNU GPL version 3 on distribution, subject to dependency review and corresponding-source obligations: https://www.gnu.org/licenses/gpl-3.0.html. Mixxx mappings and third-party components require separate licence review. No APK or signing key is included. Debug-signed APKs are for local testing only.

### Disclaimer of warranty and limitation of liability

**AS IS.** This document, its build instructions and the reference implementation are supplied for DIY and experimental use, without express or implied warranties, including as to accuracy, reliability, quality, fitness for a particular purpose, compatibility or non-infringement. Independent AI-generated implementations may differ or fail. Users are responsible for reviewing, building, licensing, testing and operating their own software and for maintaining backups.

To the fullest extent allowed by applicable law, the project originator and contributors accept no liability for loss, damage, malfunction, interruption or other claims resulting from use, modification, distribution or inability to use the material or resulting software. Nothing in this notice excludes or limits liability or rights that cannot lawfully be excluded or limited.

Dual Deck is an independent project. References to OpenAI, ChatGPT, Ableton and Mixxx identify tools or compatibility targets, not sponsorship, endorsement or a support commitment. Third-party services and components remain subject to their own terms and licences. The documentation licence does not automatically license independently generated software.

---

# BEGIN BUILD PROMPT

## 1. Role, goal and scope

Act as a senior React Native/Android developer with MIDI 1.0 and Mixxx controller scripting experience. Implement a complete, buildable Android project called Dual Deck, reproducing the functional scope of the v0.3.0 reference. Do not merely produce mockups or snippets. Create a coherent source tree, dependency lockfile, Android build scripts, tested MIDI logic, Mixxx controller preset, installation instructions and acceptance evidence. Prefer straightforward, maintainable code over elaborate frameworks. Write an implementation plan, inventory requirements, execute the plan, and verify each requirement.

Dual Deck is a mixer-first touchscreen MIDI control surface for DJing, not an audio player or an audio-processing application. The connected desktop runs Mixxx or another MIDI-mappable host, and handles all sound, playback, cue monitoring, tempo, effects and crossfading. The tablet is a standard MIDI controller connected directly by USB. Do not make a clone of a proprietary DJ software interface. Use the original mixer layout described below.

**Core scope:** two channels, gain, high/mid/low EQ with independent kills, filter, PFL, play/pause, temporary nudge down/up and beat sync for each deck; two channel faders, master fader, crossfader; separate Decks page with dual circular jog wheels and independent CDJ/Vinyl modes. A third page handles USB/MIDI device selection and diagnostics. All shared controls must use the same underlying state and MIDI addresses regardless of page.

**Out of scope:** audio playback, streaming, DVS/timecode decoding, real vinyl hardware control, waveform or track metadata display, spinning platters, hot cues, loop editing, tempo faders, library browsing, deck loading, cloud accounts, telemetry, custom desktop driver, iOS MIDI support, a configurable MIDI mapping editor and automatic mappings for Ableton. Do not add these features without a separate requirement. Generic MIDI mapping to Ableton is a secondary capability, not a tested integration.

**Compatibility requirement:** Android 7.0 (API 24) minimum; retain 32-bit and 64-bit ARM plus x86 and x86_64 for development. Android 6.0 is outside this build. No mandatory network, companion app, TouchOSC, Google Play Services or login at runtime. Do not silently raise the minimum Android version or drop an ABI. USB peripheral MIDI must be provided by the device; Android version alone is insufficient.

---

## 2. Build foundations and project structure

Use a bare React Native project with TypeScript and a Kotlin native module. The known reference configuration is React Native 0.83.1, React 19.2.0, react-native-gesture-handler 2.30.0, react-native-safe-area-context 5.5.x (reference package range ^5.5.2), React Native Community CLI 20.0.0, Hermes and the New Architecture. Use a matching React Native template and dependencies, not Expo Go. Reproduce the pinned baseline first; if a newer supported framework is preferred for distribution, treat that as a separate upgrade with the same API 24 and ABI regression gates. Verify actual dependency compatibility rather than guessing.

Use Java 17, Node 20.19+ (Node 24 recommended for the supplied style of tests), npm, Gradle wrapper 9.0.0, Kotlin 2.1.20, SDK platform 36, Build Tools 36.0.0 and NDK 27.1.12297006 as the reference. Install the exact NDK required by Gradle; do not assume the newest installed NDK will be usable. Set minSdk 24, compileSdk 36 and targetSdk 36; app versionName 0.3.0, versionCode 3, namespace/applicationId com.dualdeck for the local reference. Choose an independent, unique application ID if publishing a fork. Keep the four ABI settings: armeabi-v7a, arm64-v8a, x86, x86_64. The wrapper and lockfile must be committed with the project.

Use a structure equivalent to:

```text
App.tsx
src/Controls.tsx
src/midi.ts
src/jog.ts
specs/NativeUsbMidi.ts
android/app/src/main/java/com/dualdeck/
  MainActivity.kt, MainApplication.kt
  UsbMidiModule.kt, UsbMidiPackage.kt
mappings/mixxx/
  DualDeck-v03.midi.xml
  DualDeck-v03-scripts.js
  INSTALL-v03.txt
tests/                    # MIDI, jog, host script, compatibility
__tests__/App.test.tsx
docs/                     # requirements, testing and limitations
README.md
```

Include the full standard Android scaffold, app registration, Codegen configuration, Gradle wrapper, npm lockfile, Babel/Metro/TypeScript/Jest configuration and all imports. Configure the TurboModule Codegen name DualDeckSpecs, modules type, specs directory and Java package com.dualdeck (or consistently rename for a fork). Register the native package in MainApplication. Set sensorLandscape orientation and handle window insets and safe areas. Make android.software.midi an optional manifest feature (required=false), so preview works even on devices without it. Do not request unnecessary permissions. A template Internet permission for development does not justify runtime network dependence.

Deliver an offline-bundled APK build path independent of Metro. Do not claim release signing or publish readiness merely because assembleRelease succeeds.

---

## 3. User interface and touch interaction

Design an original, sober dark mixer: background #10151b, panels #1b232d, outlines #374450, text #edf2f7, muted #a0afbd. Channel 1 cyan #41d1d8, channel 2 amber #ffb454, master/crossfader neutral #d3dce6. Use legible high-contrast labels and numeric MIDI value readouts. Keep chrome minimal with a small connection-status indicator and three tabs: Mixer, Decks, USB / MIDI. Show PREVIEW when disconnected and the selected endpoint when connected. A green indicator means a locally opened endpoint, not independently verified host receipt.

**Mixer:** In a sufficiently wide landscape layout, use three columns: Channel 1 strip, central fader panel, Channel 2 strip. Each strip has a PLAY/PAUSE button at the upper right, two columns of Gain/High/Mid/Low dials, a centred Filter dial, NUDGE - / NUDGE + / SYNC, and a wide PFL button. Place separate red-state HIGH/MID/LOW kill buttons next to their band labels. A kill must not alter the knob's continuous parameter. Avoid making a kill so tiny or close to a knob that accidental operation is likely. Retain the central three long faders in order CH 1, MASTER, CH 2, and a wide horizontal crossfader beneath. On smaller landscape phones use an adaptive, scrollable layout rather than clipping controls.

**Decks:** Two independent circular wheels with channel-color indicators, independent CDJ/VINYL mode selectors (CDJ initially), play/pause, nudge and sync. Use an angular marker for actual finger movement only, no fake audio progress. Adequate padding around each rim; preserve independent simultaneous operation. Keep controls accessible and avoid mandatory scroll at normal tablet size.

**Touch:** Use Gesture Handler pan gestures with explicit simultaneous relationships for different controls. Each physical control owns its gesture; one finger per physical control, independent fingers across controls. A vertical drag adjusts knobs/faders relatively to their initial value, horizontal drag adjusts crossfader; clamp and round to 0..127. Do not jump a fader when touched away from its handle. Provide labelled accessibility increment/decrement actions. Press states, finalization and cancellation must be reliable even when the finger leaves the hit area. Use native views, modest animation, stable gesture identities, and a bounded diagnostic log. Avoid excessive component re-renders.

**Local defaults:** gain, EQ, filter = 64; channel volume and master = 100; crossfader = 64; PFL, kill, play, nudge and sync = off; relative jog = 64. These are preview values only, not host initialization. Mixer and Decks must agree on transport. Show disconnected preview without pretending MIDI was delivered.

---

## 4. Exact MIDI contract

Use ordinary MIDI 1.0 control-change messages: status byte 0xB0 OR (human channel minus 1), controller 0..127, value 0..127. Keep assignments in one typed registry, and derive host XML, documentation and tests from the same contract. Human MIDI channels 1 and 2 correspond to wire status 0xB0 and 0xB1; global channel 16 is 0xBF. Never confuse the channel numbering or decimal controller values with hexadecimal bytes.

| Control (both decks) | CC decimal | Behaviour |
|---|---:|---|
| Channel fader | 7 | Absolute 0..127 |
| Gain | 20 | Absolute |
| High EQ | 21 | Absolute |
| Mid EQ | 22 | Absolute |
| Low EQ | 23 | Absolute |
| Filter | 24 | Absolute |
| PFL | 25 | Explicit 0/off, 127/on |
| Nudge down | 26 | 127 press/renew, 0 release |
| Nudge up | 27 | 127 press/renew, 0 release |
| SYNC | 28 | 127 one-shot (host pulses 1 / 0) |
| High EQ kill | 40 | Toggle command 127 (host ignores 0) |
| Mid EQ kill | 41 | Toggle command 127 (host ignores 0) |
| Low EQ kill | 42 | Toggle command 127 (host ignores 0) |
| Play/pause | 43 | Toggle command 127 (host ignores 0) |
| CDJ jog | 44 | Relative, 64 = zero |
| Vinyl jog | 45 | Relative, 64 = zero |
| Scratch touch | 46 | 127 start, 64 renew, 0 release |

| Global (channel 16) | CC decimal | Behaviour |
|---|---:|---|
| Master fader | 7 | Absolute |
| Crossfader | 10 | Absolute |
| Diagnostic CC | 30 | Absolute test only |
| Request host state | 31 | 127, read-only snapshot |

Diagnostic hold button: Note On pitch 60 velocity 100 and corresponding Note Off velocity 0 on channel 16. Ensure note-off on release/cancel when possible; warn that a routed instrument may sound. Channel 1 volume 100 = B0 07 64; Channel 2 = B1 07 64; master = BF 07 64; centre crossfader = BF 0A 40. The two sets of 17 deck controls plus master and crossfader yield 36 mixer/deck addresses; 37 mapped inputs including the request. Diagnostic messages are not mapped by the preset.

Coalesce absolute changes by control over roughly 16 ms, keeping the final value and flushing at gesture end; never coalesce relative deltas, button events, release or heartbeat messages. Cancel queued values on device change, disconnect or backgrounding. Distinguish the actual host's authoritative state from optimistic UI feedback. Do not echo incoming CC back to the host. Ignore host updates for a control during its active drag; request a fresh snapshot if values diverge.

---

## 5. Android native MIDI transport

Implement a typed TurboModule named NativeUsbMidi. Use the system MidiManager; the computer is USB host and Android is the USB peripheral. Do not implement a USB gadget, host-mode accessory protocol or custom Windows driver. The user manually selects MIDI in Android USB preferences with a data-capable cable. Detect the optional android.software.midi feature and system MIDI service. List device ID, name, type, input port count and output port count; the USB-peripheral endpoint may appear virtual rather than USB. Let the user select the correct endpoint, never silently assume all devices have identical naming.

Expose asynchronous methods getCompatibility(), listDevices(), connect(deviceId), disconnect(), send(bytes); use typed events onDevicesChanged, onDisconnected and onPacket. JSON strings are acceptable across the native bridge for device descriptors. Include Android release, API number, ABIs, low-RAM flag, MIDI feature and service availability in the compatibility result. For API 24–32 use MidiManager.getDevices and old DeviceCallback registration; conditionally use byte-stream enumeration and matching callback registration on API 33+. Stay with MIDI 1.0; do not require MIDI 2.0.

Serialize device opening, closing and native writes on a HandlerThread. A MidiInputPort writes to the selected MIDI device (Android TX); a MidiOutputPort receives from it (Android RX). Open input port 0 on an endpoint with a writable port and output port 0 when available. Clearly show TX and whether RX opened; support TX-only operation, with no promise of host feedback. Validate finite integer bytes 0..255 and length 1..256 before queuing writes. On open failure, timeout (5 s), device removal, replacement, write failure or module invalidation, close ports and device, reject pending requests, unregister callbacks as appropriate and reset state. Guard asynchronous opens with generation tokens so stale callbacks cannot revive a previous connection.

Return incoming chunks as spaced hexadecimal bytes. Implement an incremental CC parser in TypeScript: handle partial messages across packets, multiple messages, running status, interleaved realtime bytes, other channel messages, system common and SysEx. Validate bytes; reset on disconnect or malformed input; only emit valid Channel CC triples. Normalize binary feedback to 0/127, skip momentary controls and unknown addresses. Count feedback messages; never send an unsolicited echo.

**USB / MIDI page:** compatibility details, device list and refresh, connect/disconnect, port/open status, diagnostic CC slider and send button, hold-to-send Note test, explicit Request host state, clearable diagnostic log (last 60 entries), TX/RX/PREVIEW/ERROR labels. Missing native support leaves preview usable. A logged TX means local send completed; verify real reception with a host MIDI monitor. Reconnect cleanly and request host state. Do not transmit all defaults upon connect, refresh or tab switch.

---

## 6. Jog and transient safety

Use separate motion state per wheel. Compute atan2(y - centreY, x - centreX) and unwrap each delta with atan2(sin(delta), cos(delta)), clockwise positive. Scale accumulated signed angular deltas to 128 ticks/revolution, preserving fractional remainder. A centre dead zone at radius <12% of wheel size resets angular reference and avoids jumps when crossing the centre; start within the wheel. Quantize movement without accumulating drift or jumping at ±pi. Split large signed deltas into steps of -63..+63, encode 64 + step, skip zero. Relative CCs bypass the coalescing queue. Never use an absolute fader-like position for jog movement.

**CDJ:** CC44 sends motion only. Mixxx playing: set its transient jog parameter to clamp(delta * 0.12, -3, 3). Paused: adjust playposition by delta * 1.8 / (128 * track duration in seconds), clamped 0..1. No operation on an empty track with duration <= 0. These are provisional sensitivity values and should be tested on hardware.

**Vinyl:** CC46 127 on genuine scratch touch, then immediately send 64 heartbeat every 100 ms while held. CC45 carries relative ticks only while the matching deck scratch is active. Release sends CC46 0 and stops heartbeat. A 64 heartbeat must only renew an existing scratch and never activate an inactive one. On the host use engine.scratchEnable(deck, 128, 33 + 1/3, 1/8, 1/256, false), engine.scratchTick(deck, delta), and engine.scratchDisable(deck, true). This is on-screen scratch emulation, not DVS control-vinyl integration or a promise of turntablist performance.

**Nudge:** send CC26/27 127 when held, renew every 100 ms, and send 0 on release. Host uses rate_temp_down_small and rate_temp_up_small. Start on first press, renew a watchdog on each heartbeat without toggling or repeatedly activating the adjustment. SYNC sends a one-shot beat match, not a sync-lock toggle.

**Safety acceptance:** Mixxx maintains separate 350 ms one-shot watchdogs for each active nudge and each deck scratch. Replace the watchdog on each valid heartbeat, guard timer identity to avoid races, and release the corresponding temporary control or scratch on timeout. Stop timers and release operations on script shutdown. App stops held actions on gesture end/cancel, mode change, tab change, background, disconnect, replacement or unmount; best-effort release if connected. Do not let a gesture begun in preview start transmitting after connection mid-touch. Require lift and new touch. Test unplugging during active nudge/scratch with master down before real performance. Never represent a watchdog mock test as a verified physical audio-safety result.

---

## 7. Mixxx host mapping and feedback

Generate a matching two-file preset for Mixxx 2.5: DualDeck-v03.midi.xml and DualDeck-v03-scripts.js. XML root MixxxControllerPreset with mixxxVersion="2.5", schemaVersion="1", controller ID matching the reference device "Lenovo TB-X306F MIDI 1", script filename and functionprefix DualDeck. Name the preset "Dual Deck - Mixer + Decks 0.3". Other device names require manual selection. Exactly 37 unique (status, CC) input bindings using script-binding options. The script must use ES5-compatible syntax for the host runtime; no Node-specific modules. Use DualDeck.input for persistent controls, DualDeck.deckInput for nudges, sync and jog, and DualDeck.request for the state request.

For deck d = 1 or 2, let G = [Channeld], E = [EqualizerRack1_[Channeld]_Effect1], Q = [QuickEffectRack1_[Channeld]]. Substitute the actual deck number (e.g. [Channel1]); preserve the inner brackets in E/Q.

| CC | Host group, key | Treatment |
|---|---|---|
| 7, 20 | G: volume, pregain | Parameter |
| 21, 22, 23 | E: parameter3, parameter2, parameter1 | Parameter |
| 24 | Q: super1 | Parameter |
| 25 | G: pfl | Explicit binary |
| 40, 41, 42 | E: button_parameter3, button_parameter2, button_parameter1 | Toggle |
| 43 | G: play | Toggle |
| 26, 27 | G: rate_temp_down_small, rate_temp_up_small | Watchdog hold |
| 28 | G: beatsync | 1 then 0 |
| 44, 45, 46 | As specified in section 6 | Relative/touch |
| 7 (ch16) | [Master]: gain | Parameter |
| 10 (ch16) | [Master]: crossfader | Parameter |
| 31 (ch16) | Read-only state request | Snapshot |

For continuous values map MIDI 0..64 to 0..0.5 via v/128, and 65..127 to 0.5..1 via 0.5 + (v - 64)/126. Invert piecewise (round to nearest integer) for feedback. Use engine.setParameter/getParameter, and engine.setValue/getValue for binary operations. PFL follows explicit state. For kills and play, only value >= 64 toggles actual host state (ignore release) and return actual state even if the host refuses the change. Do not change continuous EQ when killing bands. Select a compatible 3-band EQ with kills and Quick Effect filter in Mixxx.

Register engine.makeConnection callbacks on the 24 persistent controls (11 per deck plus master/crossfader). Send MIDI CC feedback on actual change, deduplicate identical values, and force a complete 24-value snapshot only on BF 1F 7F. Read actual values; never write mixer state in init or snapshot. Disconnect callbacks and release transient states on shutdown. Do not rewrite CC46 as vinylcontrol_mode, map SYNC to sync_enabled, or replace the scripted nudges with direct MIDI Learn; those changes break the defined semantics.

---

## 8. Build, install, and prove operation

Write README and reproducible setup instructions for Linux and Windows. First install Node, Java 17, Android Studio or equivalent SDK tools, required SDK/NDK and ADB. Run commands from the correct project directory. Include a Gradle wrapper and package-lock.json before advising npm ci.

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
export PATH="$ANDROID_HOME/platform-tools:$PATH"
npm ci
npm run typecheck
npm test -- --runInBand
npm run test:core
cd android
./gradlew assembleRelease
adb devices -l
adb install -r app/build/outputs/apk/release/app-release.apk
```

Provide Windows Gradle wrapper equivalent. Explain that debug-signed release is strictly a local self-contained test build, not a distribution artifact. For distribution generate a private release signing key locally, keep passwords and keys out of repository/chat, back up securely, and verify signature with apksigner. Never reuse a public debug key for release distribution. Changing signing certificate on an existing package requires a reinstall (with data loss) unless a supported key rotation applies. Check merged APK badging with aapt and inspect its native ABIs; build success alone does not establish hardware support.

**USB check:** enable debugging for installation if needed. Unplug/reconnect using a data cable, choose MIDI in the Android USB menu. In the app refresh and choose the correct endpoint. On Linux, check aconnect -l, aseqdump -l (then select its port with aseqdump -p CLIENT:PORT) or amidi -l and amidi -p hw:X,Y,Z -d; use the actual IDs printed by the tool. Stop exclusive MIDI monitoring before opening Mixxx. Compare known byte sequences in the app log with host reception. On Windows check device enumeration and Mixxx controller input. ADB and MIDI USB modes vary by manufacturer; the bundled release must operate offline.

**Mixxx:** close application, copy both matching XML and JS files into the user controllers folder. Reference paths: Flatpak Linux ~/.var/app/org.mixxx.Mixxx/.mixxx/controllers/; conventional Linux ~/.mixxx/controllers/; Windows %LOCALAPPDATA%\Mixxx\controllers\ (verify actual folder for installation). Reopen Preferences > Controllers, select Android device, select the preset manually if needed, enable and apply. Request host state. Load analyzed tracks, choose EQ/Quick Effect, test mixer/transport/jogs at low or muted master output, then perform a transition.

**Ableton, secondary:** use standard MIDI mapping, enable Remote on the Android MIDI input, enter MIDI Map mode (Ctrl+M), select a destination and move a control; save the Live Set. No custom Remote Script or verified Ableton feedback/jog mapping is part of this reference.

---

## 9. Acceptance, evidence and delivery

Write automated tests for encoder boundaries and exact wire bytes, channel isolation, all 36 unique assignments plus request, coalescing/final flush/cancel, incremental MIDI parser and host feedback without echo. Test clockwise/anticlockwise motion, full turn, centre crossing, positive/negative deltas and splitting. Parse XML and check every script binding against the registry. Mock Mixxx engine/midi APIs to prove read-only init/state request, round-trip conversion, real host toggle semantics, EQ kill without parameter change, directional CDJ, vinyl active-only ticks, safety timeouts, separate decks and shutdown cleanup. Assert no MIDI feature means usable preview; test connection flow, feedback, shared play/kill state and gesture finalization. Typecheck and lint; document warnings rather than concealing them.

**Physical acceptance matrix:** verify actual APK installation, minimum SDK and packaged ABIs. Record exact device/OS/host/software versions and cable/MIDI mode. Test both decks' controls and host feedback, all four faders, simultaneous gestures, PFL monitoring, six EQ kills and restoration, play/pause, nudges release, beat sync, both jog modes/directions, no stale sends on reconnect, tab/background/cancel, disconnect during hold and no network/Metro requirement. Start with audio muted. Test phone layout, tablet layout, Android API 24–28 on real capable hardware if available, Android 10, API 33+ enumeration, 32-bit ARM and 64-bit ARM, Mixxx Linux and Windows. If a target is unavailable, state NOT TESTED. Do not infer universal compatibility from one tablet.

**Evidence requirements:** keep a requirements-to-test matrix. Record commands, versions, exit status, test counts, logs, build output and observed results. Distinguish generated code, mock tests, actual native APK builds and physical DJ trials. A passing mock does not equal a working USB connection. Report any deviations from the reference, user-facing limitations, dependencies needing security/maintenance assessment, and what cannot be checked in the workspace. Do not run forceful dependency upgrades without evaluating impact on API 24 and ABIs.

**Delivery:** provide complete source and lockfile, both versioned Mixxx files, README with install/reconnect steps, compatibility matrix, build and test commands, concise release notes, and known issues. User controls signing and any public distribution. If distributing a fork, choose a unique app identity and name where appropriate and respect licenses. Do not publish, create a store account or imply endorsement from Mixxx or Ableton without explicit authorization. A project that builds but cannot be tested on the hardware is a development candidate, not a fully validated controller.

# END BUILD PROMPT

## Reference reading
These upstream documentation entry points help a builder check the APIs and environment against the pinned reference and independently validate any upgrade:
- Android MIDI API: https://developer.android.com/reference/android/media/midi/package-summary
- React Native Android native modules: https://reactnative.dev/docs/turbo-native-modules-android
- Mixxx 2.5 controls: https://manual.mixxx.org/2.5/en/chapters/appendix/mixxx_controls.html
- Mixxx scripting: https://github.com/mixxxdj/mixxx/wiki/midi-scripting
- Android app signing: https://developer.android.com/studio/publish/app-signing

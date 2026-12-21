# Dual Deck — DIY Android USB MIDI DJ Controller

**Don't just download a DJ controller. Build your own!**

Dual Deck is a touchscreen USB MIDI DJ controller designed to give older Android tablets and smartphones a second life as dedicated DJ controllers.

Developed using React Native, it communicates directly with a computer via USB MIDI, requiring neither third-party controller software nor a network connection.

## Features

- Two-channel DJ mixer
- Individual channel faders, master fader and crossfader
- Gain, three-band EQ and filter controls
- Individual EQ kill switches
- PFL monitoring
- Play/Pause, Sync and Nudge controls
- Independent jog wheels with CDJ and Vinyl modes
- Built-in USB MIDI diagnostics
- Android 7.0 (API 24) minimum SDK
- Landscape tablet and smartphone layouts

## Compatibility

Dual Deck v0.3.0 has been physically tested using a Lenovo Tab M10 HD running Android 10 with Mixxx on:

- Ubuntu MATE 26.04
- Omarchy (Arch Linux)
- Microsoft Windows 11

Although the application targets Android 7.0 and newer, operation on all Android versions and hardware configurations cannot be guaranteed.

The Android device must support USB peripheral MIDI.

## Two Ways to Build Dual Deck

### 1. Build from the Existing Source Code

Download the React Native source code and accompanying Mixxx controller mappings. Follow the Terminal Command Cookbook to build, install and configure the application.

### 2. Recreate It Using AI

Use the comprehensive DIY Build Prompt with an AI coding assistant to recreate the application from scratch, explore alternative implementations or develop your own derivative controller.

## The DIY Approach

Beyond being a functional DJ controller, Dual Deck serves as a practical example of human-directed, AI-assisted software development, encompassing:

- Functional and non-functional requirements specification
- Iterative prototyping
- Human-directed AI-assisted programming
- Troubleshooting and debugging
- Physical hardware testing
- Cross-platform validation
- User acceptance testing
- Technical documentation

The previous development iterations have deliberately been retained in this repository to illustrate the project's evolution.

## Documentation and Downloads

### Documentation

- [DIY Build Prompt (PDF)](DualDeck-DIY-Build-Prompt-v0.3.0.pdf)
- [DIY Build Prompt (Markdown)](DualDeck-DIY-Build-Prompt-v0.3.0.md)
- [Terminal Cookbook (PDF)](DualDeck-Terminal-Cookbook-v0.3.0.pdf)
- [Terminal Cookbook (Markdown)](DualDeck-Terminal-Cookbook-v0.3.0.md)

### v0.3.0 — Latest Version

- [Source Code](DualDeck_v0.3.0_source.zip)
- [Mixxx Controller Mappings](DualDeck_Mixxx_0.3.0.zip)

### Previous Versions

**v0.2.0**

- [Source Code](DualDeck_v0.2.0_source.zip)
- [Mixxx Controller Mappings](DualDeck_Mixxx_0.2.0.zip)

**v0.1.0 — Initial MVP**

- [Source Code](DualDeck_v0.1.0_source.zip)
- [Initial Mixxx Controller Mapping](DualDeck-Mixer-Proof.midi.xml)

The v0.2.0 and v0.3.0 Mixxx mapping packages contain the corresponding XML and JavaScript files required for controller integration. The initial v0.1.0 proof-of-concept mapping uses XML only.

New users should start with v0.3.0.

## Getting Started

1. Download the latest source code and Mixxx controller mappings.
2. Follow the Terminal Command Cookbook to build and install the Android application.
3. Connect the Android device to the computer using a data-capable USB cable.
4. Select MIDI mode in Android's USB connection settings.
5. Configure Dual Deck and enable the corresponding controller mapping in Mixxx.
6. Start mixing!

The development APK signing configuration is intended for local testing, not public binary distribution.

## Credits

**Dual Deck**

Conceived, designed and physically validated by Don W. Voorhies.

Developed using OpenAI’s ChatGPT through an iterative, human-directed software development process.

Originally developed on 20 December 2026.

## Licensing

The original Dual Deck application and source code are licensed under the [GNU General Public License version 3](LICENSE).

The accompanying documentation is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

Third-party components retain their respective licences.

## Disclaimer

The material is provided AS IS, without warranties of any kind, to the extent permitted by applicable law.

Independent implementations generated using the DIY Build Prompt may differ from the original application. Users are responsible for reviewing, building, testing and operating their own implementations.

Dual Deck is an independent project and is not affiliated with, endorsed or supported by OpenAI, Mixxx or Ableton.

See the accompanying documentation for the full warranty and liability disclaimer.

---

**Happy building — and happy mixing!**

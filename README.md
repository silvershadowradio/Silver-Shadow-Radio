# Silver Shadow Radio

**v0.30.30 · Radio control, receive audio and digital decoding for Windows**

[Official website and downloads](https://www.silvershadowradio.com) · [GitHub release](https://github.com/silvershadowradio/Silver-Shadow-Radio/releases/tag/v0.30.30) · [English changelog](./CHANGELOG.md)

![Silver Shadow cockpit with IC-7300 receive data](https://www.silvershadowradio.com/media/releases/0.30.29/01-cockpit.webp)

*The cockpit image is from the approved v0.30.29 gallery. The current public Windows release is v0.30.30.*

## What changed in v0.30.30

- **Guided Icom setup.** The Dutch and English assistant covers 51 selectable Icom profiles. It guides you through connection and manufacturer driver checks, then checks live radio communication, spectrum and receive audio where supported. Known radios keep their existing settings.
- **IC-7610 receive controls.** Hardware verified via USB in RX for selected MAIN/SUB and DUAL Watch controls, dual spectrum scope and USB receive audio. Ethernet operation and stereo channel assignment to MAIN and SUB remain unverified.
- **Native RX Audio.** Select the radio input and Windows playback device in Audio & Recordings. PC volume, mute and Auto Level operate independently of the radio's AF gain. Audio Scope shows source peak, RMS and clipping.
- **Spectrum and waterfall.** Spectrum Focus, Peak Hold, optional spectrum trace averaging, and the MK2 / Detailed and Smooth waterfall styles.
- **Audio tools.** Voice Studio offers local microphone processing and A/B monitoring. Roger Studio offers local preview and presets. Radio output depends on the radio and the confirmed audio route.
- **Recording and playback.** QSO Recorder can preserve original received PCM. RX Time Machine, AI RX and Digital RX can share the same receive source.

![The new guided Icom setup checks the USB driver](https://www.silvershadowradio.com/media/releases/0.30.30/icom-assistant-driver.png)

## Digital reception and propagation

Digital RX supports FT8, FT4, CW, Multi-CW, RTTY 45.45, BPSK31 and BPSK63. RAW and READABLE views are available for supported messages. Live DX Globe plots reception with usable location data on a 2D map or 3D globe. Propagation Monitor provides space-weather observations and HF planning.

## Radio compatibility

Silver Shadow has **58 selectable radio profiles: 51 Icom and 7 Xiegu**. Commands, meters, audio and spectrum support vary by model, firmware and connection. The IC-705 native WLAN profile is experimental and receive-only. The IC-7110 is a research profile and is unavailable for selection. See the [complete v0.30.30 model list and limitations](https://www.silvershadowradio.com/radio-compatibility-v0.30.30.php).

## Install or update

1. Use Windows 10 or 11 x64 with .NET Framework 4.8. Get the [official portable ZIP](https://www.silvershadowradio.com/download-license.html).
2. Extract the complete ZIP to a writable folder and run **SilverShadow.exe**.
3. Start the **free 7-day trial** or activate an existing license. The paid license costs **€24.95 once per Windows computer**.

For an existing installation, use **UPDATE** when the application offers the new release. The built-in updater verifies the official signed offer and package integrity over HTTPS. Paid installations on v0.30.17 use the v0.30.17.1 bridge first.

## Documentation and community

- [Official release notes](https://www.silvershadowradio.com/release-v0.30.30.php)
- [Quick Start NL/EN](https://www.silvershadowradio.com/docs/releases/0.30.30/Quick-Start-NL-EN.html)
- [English manual](https://www.silvershadowradio.com/docs/releases/0.30.30/Manual-EN.html) · [Nederlandse handleiding](https://www.silvershadowradio.com/docs/releases/0.30.30/Handleiding-NL.html)
- [FAQ](./FAQ.md) · [Discussions](https://github.com/silvershadowradio/Silver-Shadow-Radio/discussions) · [Issues](https://github.com/silvershadowradio/Silver-Shadow-Radio/issues)

Silver Shadow Radio is proprietary commercial software. This repository hosts public documentation, release news and community support. Silver Shadow Radio is independently developed and has no affiliation with Icom Inc.

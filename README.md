# Silver Shadow Radio

**v0.30.29.3 · Radio control, receive audio and digital decoding for Windows**

[Download and licensing](https://www.silvershadowradio.com/download-license.html) · [GitHub release](https://github.com/silvershadowradio/Silver-Shadow-Radio/releases/tag/v0.30.29.3) · [Full English changelog](./CHANGELOG.md)

![Silver Shadow cockpit with IC-7300 receive data](https://www.silvershadowradio.com/media/releases/0.30.29/01-cockpit.webp)

*The approved gallery shows v0.30.29 example screens. The current public Windows release is v0.30.29.3.*

## What changed in v0.30.29.3

- Live DX Globe visualises real Digital RX observations on an interactive 2D map or 3D globe in Propagation Monitor. It shows day, night and greyline, local-station paths when both endpoints are known, graphic flags, activity statistics and a separate fullscreen window. Live FT4 was confirmed with the IC-7300 at 14.080 MHz. PSK Reporter remains off.
- Manual connection now comes first. Choose the model and COM port, check the baud rate and connect. Automatic detection, model-specific LAN/WLAN and reconnect remain available.
- Installation and radio reporting remain optional. Restarting or reconnecting with the same radio configuration does not create a duplicate radio report. Usage sessions and their dashboard remain inactive in production pending privacy and data retention checks.
- The COM and tuner readouts follow their confirmed values. Connection and spectrum status follow the selected language.
- The IC-7300 behaved the same on 10, 6 and 4 metres in a hardware comparison with v0.30.29.2. Reception of an identifiable external signal on those bands has yet to be verified.

## Highlights

- **58 selectable profiles:** 51 Icom and 7 Xiegu.
- **Digital RX:** FT8, FT4, CW, Multi-CW, RTTY 45.45, BPSK31 and BPSK63, with RAW and READABLE views for supported messages.
- **Propagation Monitor:** space-weather observations and conditional HF planning on a 24-hour timeline.
- **Spectrum and waterfall:** independent MK2 / Detailed and Smooth styles for the cockpit and external scope. AUTO FLOOR adjusts the noise reference separately.
- **Station tools:** central Appearance settings, model-aware meters, Smart Scan, Voice Studio, QSO Recorder and selected external app integrations.

![MK2 Detailed spectrum and waterfall](https://www.silvershadowradio.com/media/releases/0.30.29/02-spectrum-mk2-detailed.webp)

[See Smooth spectrum, Digital RX, Propagation Monitor and more in the approved gallery](https://www.silvershadowradio.com/#showcase)

## Compatibility

Available commands, audio, meters and scope depend on the radio, firmware and connection. IC-705 native WLAN is experimental and receive-only. Other direct native RX profiles are IC-9700, G7250, X6100 and X6200. The original IC-7300 has a separate USB-to-TLS receive bridge. IC-7110 appears in the research reference catalog and is unavailable for selection. [Model compatibility and limitations](https://www.silvershadowradio.com/radio-compatibility-v0.30.29.3.php)

## Install or update

1. Use **Windows 10 or 11 x64** with **.NET Framework 4.8**. Get the [official portable download](https://www.silvershadowradio.com/download-license.html).
2. Extract the entire ZIP into one writable folder. Keep the executable, updater and supplied DLLs together, then open **SilverShadow.exe**.
3. Start the **free 7-day trial** or activate your existing license. Internet access and the correct Windows time are required to start or resume the trial. A paid license is **€24.95 per Windows computer**.

Use **UPDATE** to upgrade an existing v0.30.29.2 installation. Existing paid users on v0.30.17 can use **UPDATE** to install v0.30.17.1, then accept the offer for v0.30.29.3 after restart. The updater verifies the signed offer and package SHA-256. Keep Windows security protections enabled.

## Documentation and community

- [Official website](https://www.silvershadowradio.com/)
- [Official release notes](https://www.silvershadowradio.com/release-v0.30.29.3.php)
- [Quick Start NL/EN](https://www.silvershadowradio.com/docs/releases/0.30.29.3/Quick-Start-NL-EN.html)
- [English manual](https://www.silvershadowradio.com/docs/releases/0.30.29.3/Manual-EN.html) · [Nederlandse handleiding](https://www.silvershadowradio.com/docs/releases/0.30.29.3/Handleiding-NL.html)
- [FAQ](./FAQ.md) · [Discussions](https://github.com/silvershadowradio/Silver-Shadow-Radio/discussions) · [Issues](https://github.com/silvershadowradio/Silver-Shadow-Radio/issues)

Silver Shadow Radio is proprietary commercial software, developed independently by Patrick in Groningen, the Netherlands. This repository hosts public documentation, release news and community support. Silver Shadow Radio is not affiliated with or endorsed by Icom Inc.

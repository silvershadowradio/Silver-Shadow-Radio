# Silver Shadow Radio · Changelog

## v0.30.30

- **Guided Icom setup.** Follow Dutch or English installation steps for 51 selectable Icom profiles. Choose the exact model and connection, review official manufacturer guidance and confirm live radio responses. The assistant retains the settings for an already known radio.
- **Native receive audio and PC listening.** Use Audio & Recordings to select the radio input and Windows output. PC volume, mute and Auto Level operate separately from the radio’s AF gain. Open Audio Scope to check the source peak, RMS and clipping.
- **Icom IC-7610 and advanced controls.** The IC-7610 has separate MAIN/SUB controls, DUAL Watch and dual scope on supported USB paths. Advanced panels display supported live state in the context of each receiver. Selected MAIN/SUB, DUAL Watch, dual scope and receive audio functions were hardware verified via USB in RX. Ethernet and stereo channel assignment to MAIN and SUB remain unverified.
- **Spectrum and waterfall.** Use Spectrum Focus and the established MK2 / Detailed and Smooth displays. Peak Hold and optional averaging apply to the spectrum display. Original waterfall data remains available.
- **Voice Studio and Roger Studio.** Use the local audio workspace for microphone processing, audible A/B comparisons and Roger presets. Radio output depends on model support, the correct audio route and a confirmed connection.
- **Digital RX and Live DX Globe.** Decode supported signals from your selected receive source and follow stations with a known grid locator. Decoder sensitivity depends on the source, signal conditions and an accurate Windows clock.
- **Record and listen back.** QSO Recorder preserves the original received PCM in RX recording. RX Time Machine, Digital RX and AI RX can share the same receive source. PC mute need not interrupt recording or decoding.
- **Secure updates.** The built-in updater uses HTTPS to check for a newer, officially signed release. You choose when to install it. Existing licences, Ultimate entitlements and personal settings retain their existing policy.

A selectable profile describes software capabilities. Specific IC-7610 features have been verified over USB, with additional tests replaying recorded CI-V and PCM data. Ethernet, the mapping of USB audio channels to MAIN/SUB and specific new hardware changes require separate evidence. Guided first start has been tested on Windows and with recorded data. Full physical first installation with the IC-7300 remains open.

[Official release notes](https://www.silvershadowradio.com/release-v0.30.30.php).

## v0.30.29.3

- Live DX Globe visualises real Digital RX observations on an interactive 2D map or 3D globe in Propagation Monitor. It shows day, night and greyline, local-station paths when both endpoints are known, graphic flags, activity statistics and a separate fullscreen window. Live FT4 was confirmed with the IC-7300 at 14.080 MHz. PSK Reporter remains off.
- Manual connection now comes first. Choose the model and COM port, check the baud rate and connect. Automatic detection, model-specific LAN/WLAN and reconnect remain available.
- Installation and radio reporting remain optional. Restarting or reconnecting with the same radio configuration does not create a duplicate radio report. Usage sessions and their dashboard remain inactive in production pending privacy and data retention checks.
- The COM and tuner readouts follow their confirmed values. Connection and spectrum status follow the selected language.
- The IC-7300 behaved the same on 10, 6 and 4 metres in a hardware comparison with v0.30.29.2. Reception of an identifiable external signal on those bands has yet to be verified.

[Official release notes](https://www.silvershadowradio.com/release-v0.30.29.3.php).

## v0.30.29.2 · Maintenance update

- Voice FX and USB Roger open normally from Voice Studio.
- The microphone, playback and USB Roger labels sit directly above their fields. The USB Auto Roger checkbox uses readable text, and Save is below the settings.

This update keeps the existing radio profiles and receive capabilities. [Official release notes](https://www.silvershadowradio.com/release-v0.30.29.2.php).

# Silver Shadow v0.30.29.1 · Full changelog

## Installation and radio reports

- Open Settings → Diagnostics & Tests → Installation Report to view your saved choice and delivery status. An earlier decision to decline remains in effect. A confirmed delivery shows its receipt number. Automatic radio reports remain optional and use confirmed connection details.
- The trial still lasts seven days from the first accepted activation. Restarting or updating leaves its original end time in place.

## Public release scope

- **Radio compatibility.** The public app offers 58 selectable profiles: 51 Icom and 7 Xiegu. The compatibility list identifies hardware-confirmed, offline-validated, experimental and unavailable functions by model and connection. Earlier hardware evidence applies only to the devices and functions listed.
- **Receive and control.** The application uses verified functions and model-specific connections. Experimental connection paths and unverified changes to radio settings are restricted. IC-7110 is listed for research only and is unavailable for selection in this release. Receive functionality depends on the radio, firmware and connection.
- **Meters and Smart Scan.** Analog and digital meters use the same model-specific readings. Cross Needle requires separate, reliable FWD and REF readings. When those readings are unavailable, the application keeps the saved Cross Needle preference and temporarily uses the analog meter style. Smart Scan uses confirmed receive data.
- **Installation and updates.** The Windows executables are not Authenticode-signed. Windows may show an unknown publisher or block execution under its current policy. Keep Windows protection enabled and use the official download. The UPDATE path from v0.30.17 installs an intermediate version before v0.30.29.1. The updater verifies the signed update offer and package SHA-256 and supports recovery on installation failure.

## Availability

- **Standard controls.** The cockpit, Appearance, Digital RX, meter styles, Smart Scan and documented radio paths are available through the normal interface. Availability depends on the radio, firmware and connection.
- **Additional receive paths.** The native Icom server, Icom TLS bridge, Pocket RX, Browser RX and specific logbook integrations have separate compatibility requirements. Limited-support paths need further practical acceptance.
- **Hardware evidence.** Selected connection, control and scope functions have been confirmed on a physical IC-7300. The USB audio input also provided audio with the speaker volume set to zero. This evidence covers only the controls and displays exercised. The comparative IC-7300MK2 ALC check remains open.
- **Known limitations.** See the compatibility list for exceptions involving model-specific meters, LAN/WLAN, independent receivers and RF spectrum. Weak FT4 signals may remain undecoded. Remote TX is outside these receive paths.

## From public v0.30.17 to v0.30.29.1

- These notes describe the changes since the public Windows release v0.30.17.

## Cockpit and controls

- The cockpit uses extra window space for panels and spectrum/waterfall. The left menu opens as an overlay. Scalable controls, frequency/STEP, full screen, the animated logo, contour glow and existing meter styles are retained.
- Shared mouse-wheel control works on eligible sliders and fields in the cockpit, audio, DSP, Voice Studio, scope/waterfall and settings. Manual input and confirmed readback remain separate. AUTO SQL ON/OFF sits directly below SQL in AUDIO & DSP, remembers LOW/NORMAL/HIGH and operates in the supported FM receive context.
- ATT, PREAMP, AGC, NB, NR and auto notch follow current radio state where supported. The original IC-7300 has IP+ in Settings. Twin PBT polling runs only in eligible modes and resumes when the radio returns to one.

## Radio identification and reporting

- CI-V address evidence and confirmed model identity are treated separately. On the IC-9700, AF Gain waits for a fresh confirmed MAIN/SUB context.
- You can save installation reports locally. Share a report only when you need it for support.
- Automatic radio reports have a dedicated consent option. Reconnects stay deduplicated and an earlier unconfirmed upload no longer blocks later connection reporting indefinitely.

## Stability, metering and diagnostics

- Silver Shadow uses bounded retries after transport loss. A new RX confirmation is required before requesting transmit after TX or an unknown transmit state.
- Po waits for a new reading after frequency or mode changes. Icom setup checks that the confirmed session and values still match before writing.
- The spectrum display gives strong signals more room. If you have connection problems, you can save the installation report locally.

## Spectrum and adaptive display

- The main cockpit uses the MK2 amplitude curve and automatic waterfall noise floor. These local display changes preserve the radio samples, original frequency bins and supported span and receiver functions.
- Appearance previews the trace, fill, background, grid and colour. Set the spectrum style and waterfall independently in the cockpit and MK2 window.
- The cockpit and MK2 display use the same received sweep. Their waterfalls retain the receive history until a new sweep arrives.

## Icom and CI-V

- The Universal Icom Engine supports 51 Icom profiles. The seven Xiegu profiles use their own radio settings. Identification, tuning limits, readback and connection changes follow each profile. Legacy CI-V radios retain the appropriate addressing, speed and frequency format.
- IC-7110 remains a research profile outside public controls. On the IC-9700, AF Gain waits for confirmed MAIN or SUB. The IC-R8600 uses receiver-oriented controls.
- The IC-7300/MK2, IC-705, IC-9700, IC-7610, IC-7760, IC-905, IC-R8600 and legacy models such as the IC-765 follow their individual capabilities. The compatibility list shows available functions and hardware checks still open for each radio. Firmware is shown only when the radio reports it.
- USB/CI-V diagnostics check port linking and scope output without changing connection settings. After reconnection, receive context is restored once confirmed.

## Xiegu, USB and network audio

- The G7250, X6200, X6100, G90, G106, X5105 and X108G have dedicated profiles. The X6100 and X6200 retain DATA and filter selection across supported mode changes. The G90 uses its own level readback. Supported SPLIT paths show the confirmed radio state.
- G7250 Ethernet supports receive control, 48 kHz PCM16 audio and RF scope with model-specific SPAN. The X6100 and X6200 can use WLAN audio when the radio offers PCM16. These network connections are for receive.
- Depending on the model, available Icom network audio includes 48 kHz mono or stereo and PCM16, PCM8 or µ-law. Volume and mute use the existing RX controls.

## Audio, recording and decoders

- VOICE TX for supported radio voice memories and USB TX for WAV/Roger have separate level controls. USB playback preserves digital headroom. Roger TEST, AUTO, PTT HOLD and T1–T8 remain accessible.
- The USB microphone sends audio to the radio only after the radio confirms TX. Receive playback handles queue pressure within fixed limits. Diagnostics track interruptions, buffer rejections and driver errors separately.
- AI NR uses RNNoise with a smooth transition. Audio Analyzer shows FFT, waveform, audio waterfall, RMS/dBFS, clipping, DC and headroom. Voice Studio, QSO Recorder and Replay share available audio sources. Digital RX offers FT8, FT4, CW, Multi-CW, RTTY, PSK31 and PSK63. FT8 and FT4 use UTC time slots and accept WAV input.

## Meters and exact values

- One model-specific layer supplies digital values, analog scales and bars. The display distinguishes RF SET, raw Po, indicated percentage and evidence-based watt values. TX readings require suitable fresh and confirmed context. FWD/REF requires proven separate directional readings; unknown values stay unknown.
- ALC separates the indicated range from the full response range. The IC-7300 supports local multi-point calibration by radio alias, band and mode within established bounds. Meter anchors have been refined for radios including IC-705, IC-7100, IC-9700, IC-905, IC-R8600, IC-7600, IC-7700, IC-7760 and G7250.

## Spectrum, waterfall and scanning

- Spectrum, waterfall and contour glow render more efficiently with the same visual style and frequency scale. Diagnostics distinguish received, assembled and displayed sweeps.
- SPAN, GRID, tuning bounds and receiver context follow the radio model. Smart Scan waits for frequency confirmation and prevents old SQL/S-meter readings from blocking a new channel. ACT, Smart Band and memory features follow available band and model context. DX spots can be filtered by band and explicit mode. Recent spots within a valid sweep can become spectrum labels. Replay offers a synthetic scope/waterfall demo.

## Propagation and DX planning

- Look up QTH and DX locations in the built-in offline place index. The Propagation Monitor uses Maidenhead locators and model inputs for HF planning.
- NOAA observations include their source and observation time. The built-in ITU-R P.533/P.372 model compares HF bands and shows 24 UTC hours for the selected date and R12 input. Results remain unknown for VHF hours without a suitable model.

## Remote and interoperability

- The local Icom RX server and USB bridge offer another receive path for the original IC-7300. TLS sharing is available for a designated device on the private network. Independent client and hardware combinations still need further acceptance.
- Pocket RX and Browser RX provide reception on supported local-network paths. Live audio, spectrum, waterfall, meters and limited manual receive controls have their own client requirements. These paths do not offer remote TX.

## Logbooks, settings and diagnostics

- The QSO window exports ADIF and can send one confirmed QSO to QRZ, Cloudlog, Wavelog, eQSL and HamQTH. Local paths include HRD and Log4OM over UDP and DXKeeper over TCP. External Connections brings together services such as AC Log, Hamlib and CAT Sharing. Verify the entry in your own logbook.
- Selected radio settings can be backed up and restored where supported, with user confirmation, a backup and readback. Diagnostics distinguish the selected and detected radio, firmware, connection, CI-V, audio and scope. Automatic reports respect consent and avoid duplicate reports on reconnection.

## Security, documentation and status

- The portable Windows version supports existing paid licences. Updates check version, validity and integrity. A failed installation can restore the previous program files. The paid licence’s offline validity is separate from the seven-day trial.
- The Dutch and English manuals are searchable offline. The compatibility list shows available functions and connections by radio model and identifies hardware checks that are still open.

## Demo, radio restore and FT8/FT4

- The local cockpit demo uses synthetic spectrum, waterfall, receive meter readings and tuning. The decoder windows offer separate examples for CW, Multi-CW, RTTY, FT8 and FT4.
- Swisslog shares the local one-QSO TCP route with DXKeeper. IC-7100 and IC-9100 gain bounded manual restore for RF/SQL Control and Transceive. IC-9100 uses documented scale points for S, Po, SWR, ALC and COMP.
- FT8 and FT4 recognise supported Roundup contest messages. On disconnect, the local Icom RX server closes the session and releases the connection.

## Receive demos, N3FJP and IC-705

- The cockpit demo can be viewed and heard over HTTPS and paired Pocket RX. Its audio tone, tuning, meter, spectrum and waterfall are simulated. Stopping Replay closes the demo endpoints.
- N3FJP Amateur Contact Log supports explicit local submission of one QSO over TCP API 2.0 or later. Check the target logbook to verify import.
- IC-705 CI-V Transceive can be backed up and restored after confirmation over a direct CI-V connection.
- CW suppresses low-level tone leakage between marks. The RTTY decoder offers a selectable lower tone with a 170 Hz shift and keeps the 2125 Hz default.

## Club Log, IC-7410 and display

- Club Log can receive one confirmed ADIF contact through the configured account connection.
- The IC-7410 can back up and restore USB AF squelch. The digital and analogue S-meters use the documented scale anchors.
- The IC-7300MK2 shows raw ALC separately from percentages. Physical comparison across the radio, RS-BA1 and Silver Shadow remains open.
- CW and Multi-CW suppress isolated detection windows at the edges of Morse characters. The spectrum and waterfall retain their existing resolution.
- Automatic display layout offers scrolling when the Windows work area is too small. Colour pickers stay with their settings window.
- Diagnostics separate scope commands, incoming data, accepted sweeps and rendered output. With a confirmed IC-7300 or IC-7300MK2 over serial, the user can explicitly enable scope output.

## Network security

- Licence and update connections check the identity of the service. Connection settings and diagnostics are kept separate from passwords and activation data.

## Waterfall, diagnostics and SWR

- The main cockpit slides received waterfall rows at the sweep cadence. Both displays use the same received sweep. Diagnostic text and ZIPs filter local identifiers. Unknown SWR is shown without a default measurement.

## Spectrum styles

- The cockpit and MK2 window each have Detailed and Smooth options with separate colours, spectrum gain, reference level and automatic vertical scaling. The MK2 window applies saved LEVEL, gain and waterfall speed immediately.

## Receivers and VFOs

- CI-V diagnostics distinguish independent receivers from relative VFOs. The IC-9700 requires confirmed RX and control band at transmission of receiver-level commands.

## Live decoders and scanning context

- One digital RX decoder for FT8, FT4, CW, Multi-CW and RTTY, with audio waterfall, UTC, audio frequency, a result filter and text export.
- The IC-9700 explains why receiver controls are waiting. Old TX-meter values expire after an RF context change. Unconfirmed radio reports can be retried on a later connection.

## Shared receive audio

- Open Digital RX directly from the cockpit. The decoder shares existing radio audio, keeps the cockpit usable and recovers after an audio-source change.

## Window recovery and taskbar

- Standard maximize respects the Windows work area and the auto-hide taskbar reveal edge. F11 remains a separate fullscreen mode. When restored, the cockpit resumes scope presentation after layout.

## Digital reception and window settings

- Digital RX offers Search, Pause scroll, a scale in hertz and saved window and column settings. Sender, addressee and locator are shown when the message structure supports them.
- Digital reception remains active through window restoration. An interrupted FT8/FT4 decode can end within its time limit.

## Smart Scan, radio settings and metering

- After finding a busy channel, Smart Scan resumes once current reception data confirms the channel is clear.
- Research, outside this public release: the IC-7110 retains separate MAIN and SUB readbacks when the same receiver is confirmed again. Switching receiver requires fresh readback.
- Automatic radio registration waits for a bounded interval for a late radio reply if only the transport has opened after five seconds. The existing consent setting remains in effect.
- Choose which 11 m channels Smart Scan skips. The selection is saved with the scanner settings.
- Safe settings restore now covers additional settings on the IC-9700 and IC-7760. The IC-7110 research variant is limited to read-only backup of documented CI-V settings.
- The meters use a scale matched to the selected power unit. The cockpit uses the analog meter style when Cross Needle is unavailable for the model.
- FT4 uses an additional timing phase. CW, Multi-CW and RTTY retain existing coherence checks on weaker PCM input.

## PSK, USB audio and metering

- Digital RX supports BPSK31 and BPSK63 through the existing RX audio path. Select the audio carrier. Results distinguish the signal report carried in a message from measured SNR.
- The USB input meter and QSO Recorder use the active Windows audio source. Diagnostics can report interruptions separately.
- Research, outside this public release: on request, IC-7110 displays the two MAIN VFOs separately from the physical MAIN/SUB receivers. Controlled settings restore now includes Transceive for the IC-7700 and RF Gain and squelch for the IC-7300MK2.
- Cross Needle requires a validated, independently measured FWD/REF pair. Smart Scan stops after a timeout when reception status is uncertain. Automatic radio reports use audio and scope data from the current session.

## Scope controls, sidebar and updater

- SPAN follows the radio on supported direct Icom connections. CENTER and SCROLL-C display the value per side. FIXED and SCROLL-F display EDGE and keep the sweep frequency range visible. A new setting appears once the radio confirms it.
- AUTO FLOOR is available next to LEVEL in both spectrum windows. It adjusts the relative noise floor gradually from received sweeps. MK2 / Detailed and Smooth keep their own window preferences and use the same received data.
- Digital RX uses the same band-limited resampler for 24 and 48 kHz WAV imports as for live audio. The window uses the existing dark controls and preserves the provenance of station information.
- The updater can restore previous program files after a failed installation, including in a deeply nested Windows folder.
- The left sidebar has a continuous bottom edge near Info. Its slide-out and pin controls remain available.

## Choosing SPAN and displaying the waterfall

- All model-specific SPAN choices are directly available. The readout follows the confirmed radio setting.
- AUTO FLOOR and MK2 / Detailed or Smooth are available on the scope toolbar in both windows.
- The MK2 waterfall uses the selected display scale from the first received sweeps.

## SPAN, GRID and frequency limits

- The scope shows the confirmed per-side SPAN and frequency per GRID division separately. For example, on an Icom CENTER scope, SPAN ±100 kHz gives a GRID of 20 kHz per division.
- The spectrum and waterfall use their original frequency limits. FIXED / EDGE retains the two endpoints reported by the radio.
- MK2 / Detailed and Smooth switch both the spectrum trace and the entire waterfall history. AUTO FLOOR adjusts the noise floor separately. Each window applies its saved preferences from the first received sweep.

## MK2 style and noise floor

- MK2 / Detailed uses sharp native pixels and its original contrast curve with AUTO FLOOR on or off. Smooth keeps a broader, softer display.
- AUTO FLOOR changes the waterfall's noise reference independently. Physical IC-7300 acceptance confirms that the software follows horizontal GRID changes made on the radio.

## Scope start-up, radio connection and audio

- With supported direct Icom scope connections, waveform output starts in confirmed receive. Startup uses scope readbacks and preserves the radio's bandwidth, mode, edges and receiver.
- The connection window provides actionable COM guidance and access to the existing automatic-radio-report choice. A LAN connection in progress retains its own status and diagnostics.
- Digital RX distinguishes the sender, recipient, exchanged signal report, PCM-derived SNR and timing offset when the decoder has sufficient confidence. The time source is displayed separately from synchronisation evidence.
- Windows playback safely releases network RX and local playback buffers when audio is finished.

## Tuning context, FT4 and the external display

- FT4 can analyse carriers up to the configured upper limit when their highest tones extend beyond it. Digital RX associates messages with the confirmed radio settings for the slot.
- After a verified tuning or mode change, CI-V measurements wait for fresh valid readback. Meter details show the received raw value.
- Connect Radio retains CI-V settings per model. Automatic radio reports also support legacy 300 baud serial connections.
- F11 and Escape restore the state and dimensions of the external MK2 window after full screen.
- On the IC-7760 and IC-7850/7851, Smart Scan runs on MAIN while the scanner uses confirmed MAIN measurements.

## Reporting, receiver context and FT4

- With consent, a rejected network attempt can produce a connection report. A confirmed radio report can be recovered after a temporary storage failure.
- Repeated clicks start only one network diagnostic at a time.
- Windows audio can briefly wait for space under load. Buffered audio stays within its existing limits.
- Addressed CI-V measurements are handled in their receiver context. The documented IC-7850/7851 meter anchors are used.
- Digital RX applies decode results within the radio and audio context of the received slot. The compact table and Windows Time status expose additional measurement details.
- After a valid FT4 decode, the synchronisation tones provide a more accurate audio frequency estimate. PCM slots containing only zeros are skipped.

## Readable messages and settings

- Switch between RAW and READABLE in Digital RX. READABLE explains recognised FT8 and FT4 messages. Select a row to see the original. Free text and unrecognised messages remain available as received.
- Open Settings → External Connections to view integration status, access and controls. Digital RX, Backup & Restore, and Diagnostics & Tests each have their own entry in Settings.
- Appearance brings together colours, themes, screen layout, meter and spectrum styles, waterfall, and visual level and noise-floor settings. Spectrum & Displays retains the scope controls that act on the radio.

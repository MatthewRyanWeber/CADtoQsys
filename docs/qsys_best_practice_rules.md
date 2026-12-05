# Q-SYS Design-File Rules for the CAD → Q-SYS Pipeline (QSC-sourced)

Compiled 2026-12-02. Every rule comes from QSC documentation and is cited.
Scope: only rules that apply to building or checking a Q-SYS design file (.qsys) from a drawing. Physical installation, switch/IT configuration, Core Manager-only settings and on-site commissioning steps are excluded.

## How to read this file

- **SET** — the generator should apply this when building the design.
- **CHECK** — the validator should test the built design (or the drawing data) and flag a failure.
- **FLAG** — not settable in the file; write it into the pipeline's report as an item the design depends on (license, version).

## Source key

- **[H 10.5.2]** Q-SYS Help page, footer Q-SYS 10.5.2. Path relative to `https://help.qsys.com/Content/`. Web pages have no page numbers; the locator is the URL.
- **[H 10.5.1] / [H 10.1.1]** Help page whose live footer shows an older release.
- **[DEV]** Q-SYS Developer Help, `https://help.qsys.com/DeveloperHelp/Content/`.
- **[KB date]** QSC support article (support.qsys.com) with its updated date.
- **[TR id @ mm:ss]** QSC training transcript, `https://training.qsc.com/mod/book/view.php?id=<id>`, with timestamp where captured.
- **[PDF p.N]** QSC PDF manual / white paper with printed page number (full URL in the rule).
- **[SPEC]** QSC architect/engineer specification text file (qsys.com resource-files); no page numbers.

Where QSC sources disagree, both are given and marked **QSC sources differ**.

---

## 0. How these relate to the pipeline's current rules (R1–R15, Validation Report 3)

These QSC rules **add to** the current pipeline rules; none of R1–R15 is removed. Suggested numbering when adopting: continue from R16 upward, keeping the IDs below as cross-references.

| Current rule | QSC rules that touch it | Relationship |
|---|---|---|
| R1 direction from device | — | No QSC overlap |
| (control system) Crestron default | EXT-02…08 (Script Access External/All, Change Groups, Crestron module practices, login) | New — applies whenever no Q-SYS panel is drawn |
| R2 Core model from labels/rack | CORE-04 (110 v2 GPIO), CORE-05 (I/O-Core when used as peripheral), CORE-09…11 (unsupported ports, vCore, RoomSuite), CAP-04/05 (per-model capacity) | Adds settings and capacity checks once the model is chosen |
| R3 FLEX n → Core I/O n | DEV-14 (8 Flex Flex ranges) | Adds level-range check |
| R4 Dante default; shared Software Dante RX/TX | DP-01 (Audinate QoS preset), DP-04/05, CORE-02 (Core name ≤31), NA-02 (RX 8/16/32, ≥1 flow each, multiple blocks allowed, Core max), LIC-02 (license by total count) | Adds required settings and checks. **Check:** report's 2-ch TX block vs NA-02 sizes |
| R5 no AEC unless drawing says AEC | AEC-12 (USB speakerphone → include AEC); AEC-01…19 once an AEC exists | **Conflict** on USB speakerphone; otherwise AEC rules apply only when R5 adds an AEC |
| R6 far end never invented | — | No QSC overlap |
| R7 one output + gain per amp zone | GAIN-04 (limiter last, −3 dBFS), GAIN-05 (user controls per source, not overall output), SPK-10…13, SPK-15…22 (MPA-Q, CX-Q family) | Adds output-chain and amp checks |
| R8 program feeds speaker + send mixes | AEC-01 (program goes to reference), AEC-07, MIC-04 (separate reference matrix) | Extends when AEC present |
| R9 drawing errors never stop the run | — | No QSC overlap |
| R10 condenser mics get phantom | DEV-14 (P48, 10 mA per channel on 8 Flex) | Adds spec check |
| R11 existing gear → change list | DEV-02 (Is Required), CORE-08 (Designer = firmware release) | Adds properties for existing vs new gear |
| R12 mix-minus | AEC-07 (far-end receive never back to transmit), AEC-08/AEC-15 (codec loops, codec AEC off), AEC-18 (mix-minus needs one AEC per mic) | Same intent; QSC adds codec checks |
| R15 Dante vs analog mic; preamp gain | GAIN-01 (−20 dBFS nominal), GAIN-02 (Max RMS from nominal + headroom), MIC-01/02, AUTO-01…03, MIC-03, MIC-04 (reference chain), CAP-07 (NM-T1 limits) | Adds mic chain, automixer and level targets |

Room combining is consolidated in section 19 (RC-01…11). Everything else in this file (Design Properties, naming, inventory properties, loudspeakers/Custom Voicing, capacity checks, licenses, Lua, QRC, paging, video) is **new** — not covered by R1–R15.

---

## 1. Design Properties (File > Design Properties)

**DP-01 · SET** — If the design contains any Dante (Software Dante or Dante hardware), set QoS Preset = **Audinate** (unless the site uses a Q-SYS NS Series switch). [H 10.5.2] Networking/Dante_Audio.htm

**DP-02 · SET** — Otherwise leave QoS Preset = Q-LAN (default: PTP 46, audio 34, video 26). Audinate preset: PTP 56, audio 46, video 26. [H 10.5.2] Networking/QoS.htm; Schematic_Library/design_properties.htm

**DP-03 · CHECK** — In Manual DSCP mode the priority order must stay PTPv2 > Q-SYS audio > Q-SYS video. [H 10.5.2] Networking/QoS.htm

**DP-04 · SET** — Software Dante always uses Audinate DSCP values regardless of preset; only Q-LAN values remap. Redundant Q-LAN + Dante: Audinate preset and Software Dante interface = Both. [TR 1597 @ 01:50–02:45]

**DP-05 · SET** — Software Dante Interface: LAN A (default); LAN B; or Both only for Dante primary/secondary redundancy. Receive Latency 1 / 2 (default) / 5 ms — when TX and RX differ the higher applies. [H 10.5.2] Schematic_Library/design_properties.htm

**DP-06 · CHECK** — Multi-Core designs that sync must use the same PTPv2 domain. Default PTP priorities: P1 = 254, P2 = 100 (lower wins); set priority deliberately on the most central Core when Cores share a network. [H 10.5.2] design_properties.htm; [TR 1595]

**DP-07 · SET** — MTU = 1500 unless the network is known to be incompatible. [H 10.5.2] design_properties.htm

**DP-08 · SET** — Network Receive Buffer: leave at default (1 ms max); extra buffer is for rare high-latency networks and doubles the added latency (system latency 3.17 ms default, up to 5.17 ms). [H 10.5.2] Q-Sys_Designer/properties_panel.htm; Networking/Clocking_Audio_Video_Control.htm


**DP-09 · CHECK** — Network Receive Buffer: leave at default unless needed; added buffer is for rare high-latency networks, and system latency increases by twice the added amount. [H 10.5.2] Schematic_Library/core_status.htm

---

## 2. Core component

**CORE-01 · CHECK** — Core Name: letters a–z, digits, hyphen; no leading/trailing hyphen; no spaces/symbols; ≤63 characters; must equal the Core Manager hostname; hostnames must be unique on the network. [H 10.5.2] Schematic_Library/core_status.htm; Core_Manager/Core_Management/Network_Settings.htm

**CORE-02 · CHECK** — With Software Dante in the design: Core name ≤31 characters (Audinate limit); Software Dante component names ≤28. [H 10.5.2] Schematic_Library/soft_dante_input.htm

**CORE-03 · CHECK** — Keep hostnames ≤32 characters: longer names truncate and can end in an invalid hyphen. [KB] "Troubleshooting | Invalid Hostnames with truncation"

**CORE-04 · SET** — Core 110 GPIO property: Disabled for Core 110 v2 (no GPIO hardware); Enabled for Core 110f v1 / 110c; Optional shows GPIO without hardware-presence faults. [H 10.5.2] core_status.htm; properties_panel.htm

**CORE-05 · SET** — A Core 110f / 8 Flex / Nano / 24f / 510i / NV-32-H used as an I/O device (not running the design) goes in the inventory as its I/O-Core peripheral (e.g. I/O-Core 8 Flex, I/O-Core 24f). Switching to Peripheral mode turns off its LAN B. [H 10.5.2] Core_Manager/Core_Management/Utilities.htm; Hardware/Processing/Core_24f.htm; Hardware/Processing/Core_8_Flex.htm

**CORE-06 · SET/CHECK** — Core redundancy only when the drawing shows a backup Core: Is Redundant = Yes + Backup Core name (same naming rules). NV-32-H (Core Capable) doesn't support Core redundancy. [H 10.5.2] Redundancy/Redundancy_Core.htm; properties_panel.htm

**CORE-07 · CHECK** — Redundant Cores: Mic/Line and Flex inputs must be paralleled; outputs, USB, POTS, RS232 and GPIO outputs can't be redundant — flag any design that relies on them for a redundant Core. [H 10.5.2] Redundancy_Core.htm

**CORE-08 · FLAG** — Designer and Core firmware must be the same release (report the Designer version the file was built with). [H 10.5.2] Q-SYS_Designer/0015_Installing_Q-SYS.htm


**CORE-09 · CHECK** — Don't generate components for ports a Core doesn't support. Server Core X20r and Core 610: USB, onboard LAN and VGA ports not supported; no onboard I/O, GPIO, USB audio or USB AV bridging. Server Core X10: HDMI and USB ports not supported, no USB audio channels, no onboard I/O or GPIO (1 RS-232 port). Server Core X50r: no onboard I/O, GPIO or RS-232. [H 10.5.2] Hardware/Processing/Server_Core_X20r.htm; Core_610.htm; Server_Core_X10.htm; Server_Core_X50r.htm

**CORE-10 · CHECK** — vCore (deprecated, no new features): no audio at all — no audio DSP, Q-LAN/AES67/Software Dante/WAN streams, softphone, USB bridging, loudspeakers, amps or mics. Max 16 controlled devices and 32 scripting components (plugins, Block/Text Controller, Control Script). License needed, re-verified online every 30 days (FLAG). [H 10.5.2] vCore/vCore_Requirements.htm

**CORE-11 · CHECK** — RoomSuite RMP-100 and QIO-VEN4 are **not configurable in Q-SYS Designer** (web workflow / Reflect only). If the drawing is a RoomSuite system, don't generate a .qsys for those devices — report it. [H 10.5.2] Hardware/RoomSuite/RMP-100.htm; [H 10.2] q-sys_10.2/Content/Hardware/RoomSuite/QIO-VEN4.htm (10.5.2 footer not checked for this page)
  - RoomSuite limits for the report: minimum 1 RMP-100 + 1 QIO-VEN4 + 1 NL speaker + 1 mic; maximum 3 QIO-VEN4, 4 mics (≤1 Dante), 6 speakers (≤4 NL-C4/NL-P4, ≤2 NL-SB42), 2 cameras, 2 touch panels. [SPEC] https://de.qsys.com/resource-files/productresources/dn/roomsuite/q_dn_roomsuite_archengspecs.txt


**CORE-12 · SET** — Core Clock Source: Internal (QSC: "typically" used). Use AES3 only to lock to an external AES3/AES3-black reference (option appears when a 16-ch AES3 card is in the Core slot); use GPIO only for an external word clock. AES3 In cards have one property, SRC Disabled. [H 10.5.2] Schematic_Library/io_aes_16_input_card.htm


**CORE-13 · CHECK** — Core redundancy (only when the drawing shows two Cores as primary/backup).
  - Set Is Redundant = Yes and Backup Name (same naming rules as the Core). Not supported on NV-32-H.
  - Both Cores need matching feature licenses, with identical licensed channel counts even if the design uses fewer.
  - Report that the Core Redundancy network service must be enabled on both Cores (FLAG).
  - Wiring: mic/line and Flex inputs in parallel; outputs, RS-232, USB, POTS and GPIO outputs can't be redundant. GPIO inputs in parallel only if they don't use +12 V/pull-ups or a pot. Mixed Core 110f v1/v2 needs GPIO disabled.
  - Scripts run only on the active Core; read-only controls aren't synced.
  - Failover ~10 s automatic (~3 s manual) with peripherals muted, and no automatic failback. Crestron must follow EXT-07. [H 10.5.2] Redundancy/Redundancy_Core.htm

---

## 3. Inventory devices (peripherals)

**DEV-01 · CHECK** — Every peripheral name follows the hostname rules (CORE-01) and must match the device hostname in Peripheral Manager. [H 10.5.2] Schematic_Library/lcqln_status.htm; core_status.htm

**DEV-02 · SET** — Is Required = Yes for gear that must be present (missing = "Missing" error); No for future/optional gear ("Not Present", no error). [H 10.5.2] properties_panel.htm; lcqln_status.htm

**DEV-03 · SET** — Is Network Redundant = Yes only when the device's LAN B is wired; otherwise no redundant streams are built. Each redundant stream counts as 2 streams on Core 110f, 24f, 8 Flex, Nano. [H 10.5.2] Redundancy/Redundancy_Network.htm

**DEV-04 · SET** — Dynamically Paired = No (default) unless the design calls for swap-able hardware; paired hardware must match type and configuration. [H 10.5.2] properties_panel.htm; Core_Manager/System_Management/Dynamic_Pairing.htm

**DEV-05 · SET** — Use the Location property to group components by room/rack from the drawing. [H 10.5.2] properties_panel.htm

**DEV-06 · SET** — Script Access: None (default) unless needed. Script = scripts/plugins; External = QRC only; All = both. Code Names must be unique. [H 10.5.2] Control_Scripting/Code_Name_Script_Access.htm; properties_panel.htm

**DEV-07 · CHECK** — Peripheral count must not exceed the Core's limit: Core Nano 32, Core 8 Flex 32, Core 24f 96 (Help tables; Check Design authoritative). [H 10.5.2] Hardware/Processing/Core_Nano.htm; Core_8_Flex.htm; Core_24f.htm

**DEV-08 · SET** — Touch screens: use the exact TSC component for the model (not interchangeable); portrait mounts need Portrait on both the TSC component and the UCI; Media Display disables UCI controls; Is Paging Station for TSC page stations. [H 10.5.2] Schematic_Library/touch_screen_status.htm

**DEV-09 · CHECK** — PS-TSCG3 page station works only with the TSC-70-G3. [PDF p.5] PS-TSCG3 Hardware User Manual WA-001006-01-A — https://in.qsys.com/resource-files/productresources/dn/page-station_peripherals/ps-tscg3/q_dn_ps_tscg3_usermanual.pdf

**DEV-10 · SET** — USB Bridge Name 1–24 characters (hostname character rules). Zoom Compatibility = Enabled only when HID Conferencing controls Zoom/Google Meet (then Bridge Name is disabled). [H 10.5.2] properties_panel.htm

**DEV-11 · SET** — NL network speakers: PoE+ Enable default No (Class 0, ≤15.4 W); set Yes only where the drawing shows a PoE+ (Type 2 Class 4) port — under-allocated power shows Compromised. [H 10.5.2] lcqln_status.htm; [KB 2023] NL Series PoE FAQs

**DEV-12 · CHECK** — NM-T1 mics: Mic In (NM-T1) has integrated AEC — don't add a separate AEC for them. Max NM-T1 / third-party AEC ch at 200 ms (wideband | fullband): Nano/8 Flex 3/0 | 2/0; with Collaboration Bundle 6/4 | 3/8; 110f 4/8 | 2/8; 24f 10/8 | 6/0. [H 10.5.2] Hardware/Audio_IO/NM-T1.htm; Application_Integration/AEC/Acoustic_Echo_Cancellation.htm

**DEV-13 · CHECK** — QIO-TEL2 lines connect to single PSTN (FXO) lines only — not a multi-line PBX or FXS. [PDF p.16] QIO Series Hardware User Manual TD-001667-01-F — https://in.qsys.com/resource-files/productresources/dn/qio_series/q_dn_qsys_qioseries_usermanual_en.pdf

**DEV-14 · CHECK** — Core 8 Flex Flex inputs: sensitivity −40 to +24 dBu, phantom P48 10 mA per channel; Flex outputs −40 to +20 dBu. [PDF p.12] Core Nano/8 Flex Hardware User Manual TD-001615-00-B — https://in.qsys.com/resource-files/productresources/dn/dsp_cores/q_dn_core_nano_8flex_usermanual.pdf


**DEV-15 · SET** — QIO-24f / QIO-FLEX4A Flex channels: set each channel's direction to match the drawing. A channel becomes an input by enabling Input on the Flex In component; to make it an output again, enable it on the Flex Out component. Flex In Preamp Sensitivity: slightly above the source's output level. Mic-detection thresholds default to none. QIO-FLEX4A Amplifier Disabled defaults to No. [H 10.5.2] Schematic_Library/io_card_flex_in_hdio.htm; io_card_flex_out_hdio.htm (footer not checked)

**DEV-16 · SET** — QIO-WP-BT: Audio Mode sets the pin counts — Media & Call Bridging (BT In 2, Out 1), Media Bridging (In 2, no Out), Call Bridging (In 1, Out 1), AuraCast (no In, Out 2). Pick the mode the drawing's use needs before wiring. [H 10.5.1] Schematic_Library/qio_wp_status.htm

**DEV-17 · CHECK** — Device swapped in the field (NVM, etc.): QSC recommends Dynamic Pairing so hardware can be paired at runtime without redeploying. [H 10.5.2] Application_Integration/NVM_Series_Application/NVM_Series_Overview.htm


**DEV-18 · CHECK** — GPIO outputs are undefined during boot-up and redeploy. Where the drawing has a GPIO output driving something that must not pulse (screen, lift, lighting, relay), check the output type against QSC's table:
  - These toggle when Off: Digital Output on QIO-GP8x8/QIO-FLEX4A, CX-Q/CXD-Q/DPA-Q, MPA-Q, I/O-22, Page Station, Core 510i. Open Collector on QIO-GP8x8/FLEX4A and Core 510i toggles when On.
  - Hold state: Core 8 Flex, Core 24f, Core 110f/110c (all types), SPA-Qf, QIO-LVR4 relays.
  - QIO-LVR4 relays or a holding device is the safer choice for such loads (implication of the table, not a QSC sentence). [H 10.5.2] Application_Integration/GPIO_Application/gpio_bootup_redeploy_behavior.htm
  - GPIO Out types: Digital Output (TTL 3.3 V), Open Collector (24 V, 200 mA, pull-up to 3.3 V), Raw. GPIO In types: Digital (TTL 3.3 V), Contact Closure, Potentiometer (10 kΩ 12 V or 2-wire; calibrate Min/Max), Analog (0–24 V), Raw. [H 10.5.2] Schematic_Library/lcqln_gpio_out.htm; lcqln_gpio_in.htm

**DEV-19 · SET** — QIO serial: a Serial Port pin does nothing on its own — wire it to the Serial Input of a scripting component (Block Controller, Text Controller, Control Script) configured for serial. QIO-S4 COM1 Com Mode RS232 (default) / RS485 Half TX / RS485 Half RX / RS485/422 Full; COM2–4 RS232 only; Flow Control default Disabled. [H 10.5.1] Schematic_Library/lcqln_serial_port.htm

**DEV-20 · SET** — QIO-IR1x4 IR Output: IR Source Count 1–50 (default 1) — set it to the number of IR Drivers feeding that emitter; only one command is sent at a time when several sources share an output. Data Format IR (default) or RS-232 (TX only). Debug default No. Drive Strength Low (default) / Medium / High. [H 10.5.1] Schematic_Library/lcqln_ir_output.htm

**DEV-21 · SET** — QIO-AES8x8 (4 in / 4 out AES3 ports = 8×8 channels): SRC Disabled per input pair; Clock Source per output pair, Internal (Q-SYS rate) or an AES3 input — each pair independent. [H 10.5.0] Schematic_Library/lcqln_aes3_in.htm; [H 10.5.2] lcqln_aes3_out.htm


**DEV-22 · SET** — Call Sync (mute/ring/LED sync).
  - Call Systems: HID Conferencing, Softphone, POTS Controller. Endpoints: NL-SB42/NM-T1 Control, TSC-G3/PS-TSCG3 Lightbar.
  - Number of Call Systems 0–8 (default 1); only one active call at a time.
  - Each participant needs Enable Call Sync = Yes and its Call Sync pin wired to the Call Sync component.
  - With Call Sync, NM-T1 mute buttons must be in Toggle mode (PTT/PTM only work without Call Sync). NM-T1 Mute Control default Local. [H 10.5.2] Schematic_Library/call_sync.htm

**DEV-23 · SET** — Touch screens.
  - Use the TSC component that matches the hardware (not interchangeable). UCI Assignment Static or Dynamic.
  - Portrait installs: TSC Orientation and the UCI's Orientation must both be Portrait.
  - TSC-70/101-G3 Media Display adds a Mediacast input, but UCI controls are unavailable while it's enabled — don't enable it on a control panel. [H 10.5.2] Schematic_Library/touch_screen_status.htm

**DEV-24 · SET** — DCIO/DCIO-H (discontinued cinema I/O): enable "AES 9–16" to expose channels 9–16; components Status, Digital In, Analog In, Analog Out, GPIO, Serial Port; HDMI and Dolby/DTS decoding only on DCIO-H. [H 10.5.2] Hardware/Audio_IO/DCIO.htm

**DEV-25 · CHECK** — CTEL4 analog telephony (POTS) card: four RJ-11 lines, configured through the POTS Controller, POTS In and POTS Out components. Each line connects to one PSTN line (FXO). The card doesn't control a multi-line PBX or interface with FXS, and doesn't support PABX loop or 1A2 line keys. Maximum is 3 CTEL4 cards per Core 510 Series (8 slots); the limit doesn't restrict other cards. If a drawing shows a PBX station port or FXS, FLAG it and use a SIP/softphone (CAP-01) or an FXO gateway instead. Older Help (9.x) also listed I/O Frame: 3; 10.5.2 lists only the Core 510. Core 110f/110c have one built-in POTS line. [H 10.5.2] Hardware/IO_Expanders/CTEL4.htm; [H 9.4] Hardware/Audio_IO/IO_Cards/CTEL4.htm

---

## 4. Amplifiers and loudspeakers

**SPK-01 · CHECK** — Design wiring must mirror the physical wiring; amp model must match the hardware (Q-SYS alerts on mismatch); the Intrinsic Correction loudspeaker model must match the hardware. [H 10.1.1] Application_Integration/Amp_Loudspeaker/001_Amp-Lspkr_Integration.htm

**SPK-02 · SET** — QSC/Q-SYS loudspeakers: use their Inventory loudspeaker blocks (Intrinsic Correction). Other loudspeakers: Generic Speaker + manufacturer EQ (via Custom Voicing). [KB 2024-04-30] "How To | Set proper gain structure in Q-SYS" section 7; [TR 1526]

**SPK-03 · SET** — Inline Processing: use it to apply QSC correction when the amp isn't directly supported by Q-SYS. Don't use it with DataPort amps (CX, DCA) or network amps (CXD-Q, CX-Q, DPA-Q) — they process internally. [H 10.5.2] Schematic_Library/loudspeaker_qsc_common.htm

**SPK-04 · SET** — Select the loudspeaker voicing that matches its physical directivity (e.g. PL-DC). Normal Xover contour when running with a subwoofer. [H 10.5.2] loudspeaker_qsc_common.htm

**SPK-05 · CHECK** — Loudspeaker high-pass must match the subwoofer low-pass (mismatch leaves a gap or overlap). Don't pair the 300 Hz Underbalcony setting with a subwoofer LPF. [H 10.5.2] loudspeaker_qsc_common.htm

**SPK-06 · SET** — Line arrays: Box Count = total boxes across segments; 1–8 segments; Splay = total array splay (sum of inter-box angles); array correction is computed from these, so they must be right. [H 10.5.2] loudspeaker_qsc_common.htm

**SPK-07 · FLAG** — Generic Speaker limiter values (RMS threshold/attack/release, peak voltage/attack/release) and, for 70/100 V, the high-pass frequency must come from the speaker manufacturer — wrong 70/100 V HPF can overheat the transformer. Generic 70/100 V always has an HPF; when it differs from the Custom Voicing HPF the higher one applies. [H 10.5.2] loudspeaker_qsc_common.htm

**SPK-08 · CHECK** — Custom Voicing: band count must equal the Generic Speaker's band count (1–8); the voicing name must match exactly; Coefficient Count must equal the FIR file taps and stay within limits (CX-Q/CXD-Q 4-ch 1,024; 8-ch 200; DataPort 200; Core 16,384; SPA-Q not supported). Assign one Custom Voicing to all identical speakers. [H 10.5.2] Schematic_Library/loudspeaker_custom_voicing.htm; loudspeaker_qsc_common.htm

**SPK-09 · SET** — Speaker Listen/monitoring needs the Loudspeaker Monitor component in the schematic and wired (works in Run, not Emulate). [H 10.5.2] loudspeaker_qsc_common.htm

**SPK-10 · CHECK** — Speaker component gain at or below about +10 dB on SPA-Qf and CX-Q (higher trips protect/DAC limiters). [PDF p.14] SPA-Qf Hardware User Manual TD-001669-01-A — https://in.qsc.com/resource-files/productresources/amp/spa-q/q_amp_spa-qf_usermanual.pdf; [PDF p.12] CX-Q Hardware User Manual TD-001661-01-C — https://in.qsc.com/resource-files/productresources/amp/cx-q/q_amp_cxqseries_usermanual.pdf

**SPK-11 · CHECK** — CX-Q: no bridged (BTL) mode for 70/100 V; bridged 2 Ω not recommended. 70/100 V gain is set in the High-Z Speaker component (50 Hz HPF automatic). [PDF p.12, p.18–20] CX-Q manual (above)

**SPK-12 · CHECK** — SPA-Qf loads: Lo-Z rated 4–8 Ω (min 2 Ω); 70 V rated 42 Ω (min 25 Ω); 100 V rated 83 Ω (min 50 Ω). Check against drawing loads/taps. [PDF p.12] SPA-Qf manual (above)
  - *QSC sources differ (same manual):* automatic 70/100 V HPF 80 Hz on p.12, 50 Hz on p.14.

**SPK-13 · CHECK** — Changing an amp's channel configuration mutes all outputs (SPA-Qf until Mute All is cleared; CX-Q reboots) — the generated configuration must match the drawing's output wiring. [PDF p.14] SPA-Qf manual; [PDF p.7] CX-Q manual

**SPK-14 · CHECK** — Standalone Mode is not supported on CX-Qn, CXD-Qn, DPA-Qn — don't set it there. [H 10.5.2] Schematic_Library/amplifier_cxq_status.htm


**SPK-15 · SET** — MPA-Q 70/100 V: wire a loudspeaker component to Amp Output and set its Mode to 70V or 100V; Q-SYS sets the amp channel mode on deploy and adds a 50 Hz HPF automatically. [H 10.5.2] Schematic_Library/ngcxq_amplifier.htm

**SPK-16 · SET** — MPA-Q Channel Configuration: 4 Channel; 3 Channel (A B C+D); 3 Channel (A+B C D); 2 Channel (A+B, C+D). 8-channel models repeat this for E–H. Inputs 5–8 and outputs E–H exist only on 8x125/8x250. The configuration applies after Run and the amp display prompts the installer — must match drawing output wiring. [H 10.5.2] Schematic_Library/amplifier_mpaq_status.htm; Hardware/Audio_Network_Amps/MPA-Q.htm

**SPK-17 · SET** — MPA-Q Standalone Mode: Off / One-to-one / One-to-all (input 1 to every output); countdown 15–60 s before switching after Core loss. Not supported on CX-Qn/CXD-Qn/DPA-Qn (see SPK-14). [H 10.5.2] amplifier_mpaq_status.htm
  - FLAG: the MPA-Q rear Mode switch must be in Q-SYS Mode (Analog Mode = no network audio); set before power-on. [H 10.5.2] MPA-Q.htm

**SPK-18 · CHECK** — MPA-Q defaults the generator writes unless the drawing says otherwise: PowerSave enabled, threshold −80 dB (−99…−50), timeout 10 min (1–99); channel gain −100…+20 dB, default 0. Coming out of Standby needs a DSP reboot. [H 10.5.2] ngcxq_amplifier.htm

**SPK-19 · SET** — MPA-Q GPIO (4 GPI + 2 NO/NC relays) is configured with the GPIO (MPA-Q) component; MPA-Q components: Status, Amp Output, Analog Input, GPIO. [H 10.5.2] MPA-Q.htm

**SPK-20 · CHECK** — Live check: MPA-Q DAC Limit indicates incorrect gain structure; Protect usually means too low an impedance for too long; Mute All overrides channel mutes. [H 10.5.2] ngcxq_amplifier.htm


**SPK-21 · CHECK** — MPA-Q manual (WA-001015-01-B, https://www.qsys.com/resource-files/productresources/amp/mpa-q/q_amp_mpa-q_series_usermanual.pdf):
  - In Q-SYS Mode the amp takes its output configuration from the design only when the amp's name and type match [PDF p.7].
  - Loudspeaker wiring must match the channel configuration before power is applied [PDF p.7].
  - Bridging is adjacent pairs only (A+B, C+D, E+F, G+H), each pair independent; bridged 2 Ω not supported [PDF p.8, p.20].
  - For 70/100 V, set gain in the High-Z Speaker component. The automatic 50 Hz HPF is adjustable in the Generic Speaker component [PDF p.13].
  - Without a Core connection the amp is in Fault and not operational unless failover/standalone was configured [PDF p.10].
  - The Mode switch is read only at boot [PDF p.9].


**SPK-22 · CHECK** — CX-Q / CXD-Q / DPA-Q Amp Output.
  - 70/100 V comes from the loudspeaker component's Mode property (applied on deploy, 50 Hz HPF added).
  - CXD4.2Q and DPA4.2Q must be configured A+B and C+D bridged to run 70 V or 100 V — flag any drawing with 70/100 V lines on these models in another configuration.
  - Channel configuration: single, parallel (AB/CD) or bridged (A+B/C+D); default four single channels.
  - PowerSave on by default (−80 dB, 10 min); leaving Standby needs a DSP reboot. [H 10.5.2] Schematic_Library/cxq_amplifier.htm

---

## 5. Gain structure (initial values the generator writes)

**GAIN-01 · SET** — Design for −20 dBFS nominal at every input and unity gain through the DSP. [KB 2024-04-30] section 2; [TR 1523 @ 04:31]; [TR 1524 @ 00:14–00:20]

**GAIN-02 · SET** — Mic/Line Max RMS Input = source nominal + headroom (e.g. +4 dBu + 17 dB = +21 dBu); digital gain typically 0 dB. Line Out Max RMS Output = receiving device nominal + headroom (e.g. 0 dBu + 17 = +17 dBu). [H 10.1.1] Troubleshoot/Gain_Structure.htm

**GAIN-03 · SET** — Keep digital output gain at 0 dB; scale with the analog Output Gain so each device in the chain clips at the same point (pro line +4 dBu nominal / +24 max; consumer ~−8 dBu with ~12 dB headroom). Prefer pro line level. [TR 1526]

**GAIN-04 · SET** — Peak Limiter as the last block in each output chain, threshold −3 dBFS (0 dB default leaves too little margin). With QSC amps + correctly configured QSC loudspeaker blocks, limiting is automatic. [KB 2024-04-30] section 7; [TR 1526]

**GAIN-05 · SET/CHECK** — User gain controls: on individual sources before the mixer (not one overall output gain); as few as possible; never ahead of an automixer; sensible upper/lower limits. [KB 2024-04-30] section 5; [TR 1525]; [TR 1526]

**GAIN-06 · SET** — Matrix mixers: set crosspoints relative to nominal inputs; use crosspoint mutes for routing so gains don't change. [TR 1525]

---

## 6. Mic processing and automixers

**MIC-01 · SET** — Standard mic chain: HPF ~60–80 Hz → parametric EQ → LPF (keep more HF for vocal performance, trim more for conferencing). [TR 1524]; [TR 1526]

**MIC-02 · SET** — Dynamics: AGC for quiet talkers, compressor for loud talkers. [KB 2024-04-30] section 3; [TR 1525]

**MIC-03 · CHECK** — No noise gate before an automixer. [TR 1525 @ 04:59–05:03]; [TR 1526]

**AUTO-01 · SET** — Automixer type: gating for any number of mics and reflective rooms; QSC strongly recommends gating over gain-sharing above 8 mics or in difficult rooms. Gain-sharing: ≤8 mics, good acoustics. [KB 2024-04-30] section 4; [KB 2024-04-30] "Difference between gating and gain sharing automixers"; [TR 1525 @ 02:57–03:13]

**AUTO-02 · SET** — Max NOM 1–3 (don't exceed 3). [KB 2024-04-30] section 4; [TR 1525]

**AUTO-03 · SET** — Conferencing automixers: enable "last mic on" so room noise always reaches the far end. [TR 1623 @ 00:46–00:56]


**MIC-04 · SET** — QSC's reference conferencing chain (Level 1 "Conferencing Default Design"; QSC says to use it as a reference, not mandatory):
  - Mic path: Mic/Line In (phantom on; sensitivity/gain start at 0) → 8-ch AEC (give it a strong, clean signal) → Channel Group with a high-pass near 120 Hz plus a PEQ for room/mic tuning → Gating Automixer (sums to one channel) → main Matrix Mixer.
  - Program path: stereo sources get device-tuning PEQ and gain blocks. POTS/USB far-end receive gets a low-end roll-off, EQ and gain.
  - Outputs: each output can get its own PEQ + gain.
  - AEC reference: build it in a separate Matrix Mixer that excludes the mics, so the reference mix is harder to break by accident.
  - Matrix crosspoints default to −100 dB (no audio); set active ones to 0 dB as the starting point. [TR 235 @ 05:01–08:52, 09:01–10:51, 14:40–15:12]


**AUTO-04 · SET** — Use the current Gating Automatic Mic Mixer (relative threshold with noise-floor tracking: 2–512 channels; outputs Mix Only / Channel Only / Both) rather than the "Gating Automatic Mic Mixer (Legacy)" absolute-threshold block. Last Mic On and Default are mutually exclusive, and only one channel can be Default. Max NOM counts from input 1, so put the highest-priority mics first. Direct Outs NOM Atten. defaults ON. Side-chain filters affect only gate control, not the audio. [H 10.5.2] Schematic_Library/auto_mixer_gating_adaptive.htm; [H] Schematic_Library/auto_mixer_gated.htm (Legacy; footer not checked)
  - *QSC sources differ:* mic HPF ~60–80 Hz (MIC-01) vs ~120 Hz in the Level 1 conferencing reference design (MIC-04).

**AUTO-05 · SET** — Priority Ducker: Channels 1–512 (default 8); the priority input is the last input pin. The priority signal is mixed into the outputs. Depth 0–100 dB (60 dB effectively mutes the program); Threshold −60…+20 dBFS RMS of the priority channel. [H 10.5.2] Schematic_Library/priority_ducker.htm

**AUTO-06 · SET** — Gain-Sharing Automatic Mic Mixer: set Channels to the drawn mic count (2–512). Use Outputs = Mix and Channel when per-channel outputs feed AEC or recording, otherwise Mix Only. Mix Gain and Mute affect only the Mix output, not the channel outputs. Gain sharing holds total system gain at unity, because each input's gain is its RMS level divided by the combined RMS of all inputs. The side-chain filter shapes only the detector, not the audio, and there is no dedicated side-chain input. The 10.5.2 page doesn't say where this mixer goes relative to AEC, or how to link it across rooms — see AEC-17 and RC-06 (FLAG). [H 10.5.2] Schematic_Library/auto_mixer.htm

---

## 7. AEC (Acoustic Echo Canceler component, third-party mics)

**AEC-01 · SET** — Reference: without voice lift, everything routed to the loudspeakers (all far-end audio and in-room program) goes to the Reference. [H 10.5.2] Application_Integration/AEC/AEC_Signal_Flow.htm; [TR 1623]

**AEC-02 · CHECK** — No mic in its own Reference (directly or indirectly); no mic in another mic's Reference if both hear the same talkers. [H 10.5.2] AEC_Signal_Flow.htm; AEC_Troubleshooting.htm; [TR 1623]

**AEC-03 · SET** — Several mics in one room: one multichannel AEC, one channel per mic, single shared reference. [H 10.5.2] AEC_Signal_Flow.htm; Schematic_Library/acoustic_echo_canceler_simd.htm; [PDF p.25] QSC AEC white paper v2.1 — https://www.qsys.com/resource-files/whitepapers/q_wp_sys_dn_qsys_acousticechocancellation.pdf

**AEC-04 · CHECK** — Mic processing after the AEC; no non-linear or other dynamics processing ahead of it (EQ, mixers, compressors, limiters outside the AEC loop). Exception: beamforming arrays may get low-frequency EQ before the AEC per the mic maker. [H 10.5.2] AEC_Signal_Flow.htm; [TR 1623 @ 01:24–02:13]; [PDF p.25] AEC white paper

**AEC-05 · SET** — Privacy mutes after the AEC (keeps it converged). [TR 1623]; [TR 1624]

**AEC-06 · SET** — End-user level controls ahead of the Reference pin; one overall transmit level control just before the conferencing transmit block, with limits; no per-mic user controls on conferencing mics. [H 10.5.2] AEC_Signal_Flow.htm; [TR 1623]

**AEC-07 · CHECK** — Far-end receive must never route back to transmit (no loops); only reference signals that are actually played in the room. [H 10.5.2] AEC_Troubleshooting.htm; [KB 2024-07-26] "AEC Reference Signal audible in Reinforcement Outputs when Mic Inputs are muted"

**AEC-08 · CHECK** — External codec in the design: its program input must not be fed from the Core, and its reinforcement mode must not loop mics back to the reference. [H 10.5.2] AEC_Troubleshooting.htm

**AEC-09 · SET/CHECK** — Tail length 200 ms default; 300–400 ms only for exceptionally reverberant rooms. Troubleshooting page: each increase "doubles DSP usage for each level of increase"; white paper: longer tails add compute and slow adaptation without benefit [PDF p.21]. Max AEC channels at 100/200/300/400 ms: NV-32-H, Nano and 8 Flex 12/8/6/4; 110f 24/16/12/8; 24f 36/24/16/12; 510i, X10 and 610 96/64/48/32; X20r 192/128/96/64; X50r 384/256/192/128; 5200 240/160/120/80; 6000 CXR 120/80/60/40. At 400 ms Check Design counts each channel double. Defaults: Reinforcement Output No, Max Noise Reduction 10 dB (leave it), Hold If Mic/Ref Level Below −100 dB, Reference Gain 0 dB. AEC latency: Nano, 8 Flex, NV-32-H, 110f and 24f 32 ms conference / 21.4 ms reinforcement; other Cores 26.7 / 10.7 ms. [H 10.5.2] acoustic_echo_canceler_simd.htm; AEC_Troubleshooting.htm; [TR 1624]

**AEC-10 · SET** — Leave Max Noise Reduction at 10 dB. Hold If Mic/Ref Level Below default −100 dB; change only if a mic's mute doesn't fully silence it — then set it just above the muted level. Higher residual echo suppression removes more echo but distorts the near-end mic. Set Comfort Noise so the line is never dead silent [PDF p.9]. [H 10.5.2] acoustic_echo_canceler_simd.htm; AEC_Troubleshooting.htm

**AEC-11 · SET/CHECK** — Reinforcement (voice-lift) output: taps after the adaptive filter, before NLP; adds 21.4 ms (32 ms to conference) on 110f/24f/8 Flex/Nano/NV-32-H. Use only where that delay is acceptable; otherwise feed local mics directly to reinforcement. [H 10.5.2] acoustic_echo_canceler_simd.htm; [PDF p.25, p.17] AEC white paper

**AEC-12 · CHECK** — USB Speakerphone-type bridge: include an AEC in the design; EC/NEC mode tells the PC whether to run its own echo canceling. [H 10.5.2] Schematic_Library/USB_Audio_Bridge.htm

**AEC-13 · SET** — Compressors/limiters belong before the far-end signal splits to loudspeaker and reference, and at the AEC output — not on the mic input. [PDF p.18] AEC white paper


**AEC-14 · SET** — Reference vs mic level. Target Reference-to-Mic Level Ratio ≈ 0 dB (far-end reference about equal to the near-end mic response). Help suggests the reference sit about 3–6 dB above the conference mics' response to far-end audio, using a gain block between the user level control and the Reference pin. If needed, lower mic gains and raise transmit to compensate. [H 10.5.2] Application_Integration/AEC/AEC_Troubleshooting.htm; acoustic_echo_canceler_simd.htm (Reference Gain −20…+10 dB, default 0)
  - *QSC sources differ:* white paper says keep the reference within about ±6 dB of the AEC mic input [PDF p.25].

**AEC-15 · CHECK** — External codec / soft codec in the design: its own AEC disabled, program input not fed from the Core, codec "reinforcement mode" off. Far-end receive never routed back to transmit. [H 10.5.2] AEC_Troubleshooting.htm

**AEC-16 · SET** — Receive-level calibration targets for the generated gains: far-end sources (POTS In, VoIP, USB) calibrated to the same level; output channel maximums below amp clip. [H 10.5.2] AEC_Troubleshooting.htm

**AEC-17 · CHECK** — Gain changes in front of a shared AEC force readaptation. Don't put an automixer or gate before the AEC. For push-to-talk, keep mics live and gate the AEC output (GPIO-controlled gain/mixer). An occasional mute button on the mic is acceptable. [PDF p.12, p.14] AEC white paper

**AEC-18 · SET** — Topologies (white paper):
  - All far-end callers go into one composite reference.
  - Several loudspeakers fed by one reference need only one AEC channel per mic.
  - Mix-minus / zoned / dais systems need one AEC per mic with separate references. Room-to-room full duplex: each room's AEC output is the other room's reference. [PDF p.13–16, p.19–20] AEC white paper
  - NM-T1 mics run their AEC inside the shared Cat 2 pool — count them with third-party AEC channels (CAP-07, CAP-09).

**AEC-19 · CHECK** — Latency: Q-SYS AEC adds about 21 ms; total delay above about 30 ms interferes with normal speech — check total delay on voice-lift paths. Help's figures: conference output 26.7–32 ms, reinforcement 10.7–21.4 ms depending on Core. [PDF p.21] AEC white paper; [H 10.5.2] acoustic_echo_canceler_simd.htm

**AEC-20 · SET** — PC/UC codec over USB (Teams/Zoom room PC): use a USB Speakerphone bridge, not Sound Card, for the far-end path whenever Q-SYS does the echo canceling. Speakerphone mode tells the host PC the Core has AEC, so the PC turns off its built-in AEC — and the design must then contain an AEC (AEC-12). None of that signaling happens in Sound Card mode. QSC states that Microsoft Teams–certified Q-SYS hardware automatically turns off the AEC inside Microsoft Teams Rooms. Validator: if the far-end PC is on a Sound Card bridge and Q-SYS AEC is also in the path, FLAG possible double AEC. (That consequence is inferred from the KB, not stated by QSC.) [KB] "FAQ | What is the difference between USB Soundcard and USB Speakerphone?" (date not captured); [KB 2023-05-12] "FAQ | Will the Microsoft Teams certified Q-SYS hardware automatically disable the AEC within Microsoft Teams Rooms?"; [H 10.5.2] Schematic_Library/usb_transmitter.htm

**AEC-21 · SET** — Microsoft Teams Rooms (Windows) compute in a design (Designer 10.3+):
  - Add Inventory > Control > Other > Q-SYS Connect. Set Name to the network name entered in the Q-SYS Connect taskbar app on the MTR compute, and set Room Type = Microsoft Teams Rooms.
  - The older MTR component has been Discontinued since 10.2, with deprecation planned. Don't generate it for new designs, except where QSC says the legacy component is still needed: the compute must reach the Core on LAN B (Q-SYS Connect supports LAN A only), or QDP is blocked on the customer network. FLAG either case.
  - The far-end audio path is the USB Speakerphone bridge plus Q-SYS AEC (AEC-12/20). The Connect KB doesn't cover USB bridging; that part comes from AEC-20.
  - Crestron context: with Q-SYS Connect, the Teams console hosts the Q-SYS UCI for room control. If the drawing shows Crestron as the room controller and no Q-SYS UCI, FLAG whether Q-SYS Connect is wanted at all.
  [KB 2026-08-03] "Quick Start | Q-SYS Connect for Microsoft Teams Rooms" (support.qsys.com)

---

## 8. Feedback control

**FB-01 · SET** — Notch Feedback Controller, if used: just before each amplifier channel input (on the mono signal before any split), one per amplifier channel in the room. [H 10.5.2] Schematic_Library/feedback_canceler_notch.htm; [TR 576]
  - *QSC sources differ:* gain-structure training and KB treat the NFC as an analysis tool to be removed after its frequencies are moved into a parametric EQ. [TR 1524]; [KB 2024-04-30] section 3

---

## 9. Network audio (Dante / AES67 / Q-LAN blocks)

**NA-01 · CHECK** — Channel and stream limits are one pool across Q-LAN, AES67, Software Dante, ST-2110 and System Link; streams are usually half of channels; Check Design is authoritative. [H 10.5.2] Networking/Clocking_Audio_Video_Control.htm; core_status.htm

**NA-02 · CHECK** — Software Dante: RX channel count 8 (default), 16 or 32; each component uses ≥1 flow; multiple components allowed up to the Core max; fixed 48 kHz. Core max / included: 110f 32x32 / 8x8; Nano & 8 Flex 32x32 / 8x8; 24f 64x64 / 8x8. [H 10.5.2] Schematic_Library/soft_dante_input.htm

**NA-03 · CHECK** — Peripheral network channel capacities (in × out): I/O-8 Flex 8x8; I/O-USB Bridge 4x5; Page Station 2x1; NV-32-H Encoder 14x7, Decoder 22x7, HDMI Source 8x0, HDMI Display 0x8. [H 10.5.2] Clocking_Audio_Video_Control.htm

**NA-04 · SET** — AES67 Receiver channel count exactly equal to the transmitter's. [KB 2025-10-31] "Tip | Avoid error when receiving AES67 streams from Crestron NVX"

**NA-05 · SET** — AES67 blocks: choose the interface manually (best practice over Auto). [TR 1597]


**NA-06 · CHECK** — USB audio bridges per device (max bridges / speakerphone I/O / sound-card I/O): Core Nano, Core 8 Flex, Core 110f/110c, Core 24f — 4 any combination / 1 / 8; NV-21-HU, NV-32-H, I/O-USB Bridge, TSC-70-G3, TSC-101-G3 — 2 (one speakerphone + one sound card) / 1 / 2. Core 110f total 16×16 across ≤4 devices of 8×8. Sound card Input Mode Line (default): Windows uses only the first two channels. Speakerphone → include AEC (AEC-12). [H 10.5.2] Schematic_Library/USB_Audio_Bridge.htm
  - *QSC sources differ (same page):* Core 24f table says 4 bridges; footnote says 3 devices of 8×8 (16×16 total).


**NA-07 · CHECK** — Attero Tech extensions control the device only; settings and parameter lock live in unIFY ("To use the extension, disable the parameter lock in unIFY"). Each extension needs NIC and device IP set and retries every 5 s. Extensions with QoS Mode (e.g. unAX2IO+) default to AES67 DSCP — set Dante when the design uses the Audinate preset (DP-01). AES67 Tx Stream IP (usually 239.69.x.x) must not duplicate another AES67 stream. A4FLEX Flex I/O 3/4 default Input and must match the device's unIFY config ("Fault – Invalid I/O cfg"). Keep extension metering off in normal operation (bandwidth). Discontinued: unAX2IO+, A4FLEX (use QIO-FLEX4A), DTH1620, unA6IO-BT. [H 10.5.2] Schematic_Library/Attero_Tech_extension_unD6IO.htm; Attero_Tech_extension_unAX2IOplus.htm; Attero_Tech_extension_AxonA4Flex.htm; Attero_Tech_extension_DTH1620.htm; [H 10.5.0] Attero_Tech_extension_AxonD2I.htm

**NA-08 · SET** — CDN64 Dante card (Core 510i / I/O Frame): Input/Output Count 2×2…64×64; sample rate options depend on count; Receive Latency 0.15/0.25/0.5/1/5 ms. External Configuration: Yes = configured in Dante Controller (some Designer controls read-only); No = Designer config and Dante Controller changes are ignored — pick one owner. Unicast flows carry ≤4 channels; multicast flows use 8. Flow names ≤31 characters, no '.', '=' or '@'. [H 10.5.2] Schematic_Library/io_dante_output_card.htm


**NA-09 · CHECK** — HID Conferencing needs USB Audio Bridging enabled with the Speakerphone or Sound Card In/Out components placed in the schematic. Use one or the other: if both exist, HID follows the Sound Card. AEC required when routing speakerphone audio. Enable Zoom Compatibility when the PC runs Zoom. Supported: Core Nano/8 Flex/24f/110f/110c, NV-21-HU, NV-32-H, NVM-302E/D, I/O-USB Bridge, TSC-70/101-G3. [H 10.5.2] Schematic_Library/usb_telephony.htm
  - Attero unD6IO-BT (discontinued): Connect Mode Manual/Reconnect/Exclusive; Audio Mode Media/Call/Media and Call Bridging; unIFY parameter lock must be off. [H 10.5.2] Schematic_Library/Attero_Tech_extension_unD6IOBT.htm


**NA-10 · CHECK** — Legacy I/O cards (Core 510i / I/O Frame).
  - CODP4 DataPort: all DataPorts of one amp go to the same Core or I/O Frame; redundant Core/Frame needs DAB-801 and redundant amps; never parallel the outputs; full-scale audio only with a valid amp attached. Supported amps: CX, PowerLight 3, DCA, legacy V1. [H 10.5.0] Hardware/IO_Expanders/CODP4.htm
  - CCN32 CobraNet: 4×4 / 8×8 / 16×16 in an I/O Frame; 32×32 only in a Core; bundle packing 0–8 channels; 16 transmitters / 16 receivers; latency 1.479 / 2.813 / 5.479 ms (more with SRC). [H 10.5.2] Hardware/IO_Expanders/CCN32.htm
  - CAN32 AVB: 2×2…16×16, 32×0, 0×32. Channels per stream 2–32; 32 channels at 2 per stream caps at 24; 16×16 at 1 channel per stream caps that direction at 14. [H 10.5.0] Schematic_Library/io_avb_output_card.htm

**NA-11 · CHECK** — Attero Tech unDX4I extension (Designer 8.4+, firmware 4.5.0+): the page describes it as a tool to "connect to and control" the wall plate. It handles gain (Line −15 dB pad / Line / Low Mic +25 / High Mic +40), phantom power, Dante Rx names, metering and status, and it's addressed by Unit/IP + NIC. The page shows no audio pins, so the extension alone doesn't bring the wall plate's audio into the design. Generate a Dante receive path (CDN64 / Software Dante, NA-08) for its inputs as well. The 10.5.2 page doesn't spell out "control only" — that reading comes from the absence of audio pins (FLAG). [H 10.5.2] Schematic_Library/Attero_Tech_extension_unDX4I.htm

**NA-12 · CHECK** — Axiom (Attero Tech) analog extenders: AXPio is point-to-point analog over non-networked CAT-5, with two Flex I/O channels paired with up to two Axiom wall plates, plus RS-232. There's no Q-SYS component for the AXPio itself, so its audio enters through analog I/O on the Core or a peripheral — model it as analog channels, not a network device. The Axiom USB1 extension is marked deprecated (discontinued) in 10.5.2 — FLAG it if drawn. [SPEC] q_dn_axiom_axpio_specs.pdf; [H 10.5.2] Schematic_Library/Attero_Tech_extension_AxiomUSB1.htm (footer not checked)

**NA-13 · SET** — Core-to-Core audio (Q-LAN Transmitter → Q-LAN Receiver): unicast only, one transmitter to one receiver; use System Link for multicast (VID-20). Channel Count is 1–16 (default 8) and must match on both ends. Stream Names must match; set Dynamic Stream Name = Yes on at least one end. Every Core in the system needs the same PTPv2 Domain in Design Properties, or the design shows a clock error. Network Rx Buffer: Default (1 ms max) or Extra 1/2/5 ms — use extra for Layer-3 routing, long distances or poor QoS. On redundant Cores the TX/RX can be redundant. Each stream counts against both Cores' stream budgets (CAP-06; PA-07 for the 110f/110c doubling). [H 10.5.2] Schematic_Library/input_box.htm; output_box.htm (footer of output_box not checked)

---

## 10. Video and cameras

**VID-01 · SET** — Camera IP Streaming = Compiler Choice (default, recommended). Unicast Only only if each camera output feeds ≤2 bridging peripherals. [H 10.5.2] Schematic_Library/onvif_camera.htm

**VID-02 · CHECK** — Auto-Privacy covers only cameras wired directly to the Mediacast Router feeding the USB Video Bridge (not cascaded routers). [H 10.5.2] onvif_camera.htm

**VID-03 · CHECK** — NV-32-H: HDMI 1 + HDMI 2 output mode caps source EDID at 1080p60; changing Device Type between some modes reboots the device. [H 10.5.2] Schematic_Library/vstreamer_status.htm


**VID-04 · SET** — NV-21-HU Device Type: Shift Encoder, Decoder or Mediacast Encoder (10.4+). Decoder AV Input Count 0–480 (default 3). Shift Encoder AV IP Streaming = Compiler Choice (default, recommended). HDMI Output Mode default None (HDMI video and audio off) — CHECK it's not None where the drawing puts a display on that output. HDMI 1 Audio Pins Count 0–8 (default 2). [H 10.5.2] Schematic_Library/vstreamer_nv1smb_status.htm; av_io.htm

**VID-05 · CHECK** — NV-21-HU Mediacast Encoder: always multicast, Shift streaming disabled, limited to 1080p30 4:2:0; the receiving NVM-302D needs Mediacast Input Count ≥ 1. Shift bitrate: ≥650 Mbps for 4K60, ≥250 Mbps per 1080p stream. [H 10.5.2] av_io.htm

**VID-06 · CHECK** — NV-1-H-WE is Encoder only (needs a separate NV decoder). NV-32-H ships in Peripheral Mode; only the NV-32-H supports Core Mode. Minimum Designer: NV-1-H-WE 9.13.0, NV-21-HU 9.8.2, NV-32-H 8.1. [H 10.5.2] Application_Integration/NV_Series_Endpoint_Application/NV_Series_Endpoint_Encoder.htm

**VID-07 · SET** — NVM-302D: Mediacast Input Count default 0 (range 0–100) — sources then come only from its Routing Group. Add inputs only for sources outside the group (camera, Mediacast Router, another group's output). A decoder belongs to one Routing Group only. QSC: use Routing Groups even in single-room designs; essential for multi-room. [H 10.5.2] Schematic_Library/vstreamer_mediacast_namer.htm; NVM_Series_Overview.htm

**VID-08 · CHECK** — NVM multicast budget: each Mediacast output uses 2 multicast addresses (NVM-E1 = 2, NVM-E2 = 4); the default range supports about 256 streams per Core — larger systems need a wider Manual range in Core Manager (FLAG). [H 10.5.2] NVM_Series_Overview.htm

**VID-09 · CHECK** — VSA-100: Video category in Inventory; only LAN A supported. With VisionSuite, set camera IP Streaming = Multicast Only; each camera wired to the VisionSuite component needs a unique Input number. [H 10.5.2] Hardware/Video/VSA_100.htm; [KB 2026-07-31] "Tech Note | VisionSuite Commissioning Guide"
  - *QSC sources differ:* VID-01 (camera Help page) recommends Compiler Choice; the VisionSuite guide requires Multicast Only for VisionSuite systems.


### 10a. NV Series (Shift) — NV-32-H, NV-21-HU, NV-1-H-WE

**VID-10 · SET** — NV-32-H Device Type: Core Mode, Shift Encoder, Decoder or Mediacast Encoder; some mode changes reboot the device on deploy. QSC training: NV-32-Hs are encoders by default, so set every decoder's Device Type to Decoder. [H 10.5.2] Schematic_Library/streamer_hdmi_switcher.htm; [TR 1413 @ 2:07–2:20]

**VID-11 · CHECK** — 4K topology. Each NV encoder or decoder handles one 4K stream at a time. An encoder sending two or more different streams drops them to 1080p (Hot Plug Event). A decoder in HDMI 1 + HDMI 2 mode limits every source wired to it to 1080p60 through EDID. Multiple simultaneous 4K sources need one encoder per source. Don't send 4K to displays that aren't 4K (wasted bandwidth). [TR 1428 @ 00:47–01:34, 04:32–04:44]; [TR 1414 @ 1:14–2:22, 3:27–3:41]; [H 10.5.2] streamer_hdmi_switcher.htm

**VID-12 · SET** — NV-32-H Encoder Mode: "4K60 max with hot plug events" (default) or "1080p60 max, no hot plug events". Wiring an encoder to a dual-output NV-32-H forces 1080p60 mode. QSC training recommends 1080p60 Max for meeting content to avoid interruptions; in that mode all three inputs can stream at once. [H 10.5.2] streamer_hdmi_switcher.htm; [TR 1414 @ 3:04–3:11]; [TR 1549 @ 06:11]

**VID-13 · SET** — Shift bitrate: 50–800 Mbps (default 750), shared across all AV streams of the encoder. At least 650 Mbps for 4K60; allow ≥250 Mbps per 1080p stream. Lower Ref Frame Interval = more I-frames = more bandwidth but better error recovery. [H 10.5.2] streamer_hdmi_switcher.htm; av_io.htm; [TR 1549 @ 03:53–05:27]
  - *QSC sources differ:* RFI default 90 (Help text range 90–255, Help pin table 5–255) vs training default 30, range 5–255.

**VID-14 · CHECK** — Wiring rules. Generic AV Source → NV HDMI input (or NV-21-HU USB-C input); never directly to a Generic HDMI Display. Generic HDMI Display must be wired to an NV HDMI AV Output (NV-32-H HDMI I/O or NV-21-HU AV I/O). Controls appear only once wired. Encoder HDMI inputs map 1:1 to AV outputs. An NV unit is encoder or decoder, not both — an encoder's HDMI output is only a courtesy monitor of its local inputs. [H 10.5.2] Schematic_Library/vst_hdmi_source.htm; vst_hdmi_display.htm; [TR 1413 @ 4:41]; [TR 1414 @ 4:20–4:26]

**VID-15 · SET** — HDMI audio.
  - Generic AV Source Audio Channels 0 or 2–8 (default 2; 1 not allowed). It overwrites the EDID audio count and forces LPCM 32–48 kHz; compressed audio (Dolby/DTS bitstream) not supported. Breakaway Audio default Disabled. [H 10.5.2] vst_hdmi_source.htm; [TR 1547 @ 05:04–05:18]
  - Generic HDMI Display Audio Source: Selected Source (default; no network channels), None, Audio Input Pins (replaces HDMI audio; uses Core DSP and network channels). Audio Channels must match the display's EDID or status goes Compromised. [H 10.5.2] vst_hdmi_display.htm
  - QSC training: set display Audio Source = None when the room has its own speakers. Wiring decoder audio pins makes the Core process that audio and use network streams/channels — don't wire them unless needed. Decoder audio pins follow the selected video; encoder Breakaway Audio is independent of selection. [TR 1415 @ 1:05–1:53, 2:54–3:23]

**VID-16 · SET** — HDCP Mode Auto (default) on Generic AV Source and Generic HDMI Display; Off blocks protected content (HDCP error screen). NV-32-H Mediacast Encoder mode does not support HDCP. QSC training: HDCP 2.2 isn't backward compatible with 1.4; 1.4 allows 7 repeater levels vs 4 for 2.2; turn HDCP off on an NV input when the content doesn't need it. [H 10.5.2] vst_hdmi_display.htm; streamer_hdmi_switcher.htm; [H 10.5.2] vst_hdmi_source.htm; [TR 1547 @ 06:53–08:34]

**VID-17 · SET** — Display Video Format Auto (default) uses the highest-priority EDID format (640x480p60 if EDID can't be read); sources scale to the display, so EDID files aren't needed on sources. Forcing a format reduces problems from corrupt source EDIDs. [H 10.5.2] vst_hdmi_display.htm

**VID-30 · SET** — Video Freeze (Designer 9.7+): a Video Freeze / Unfreeze button sits on the Generic HDMI Display component. It freezes the Q-SYS HDMI output that component represents, so any HDMI switcher downstream of that output freezes too. For a Q-SYS panel, copy the button onto the UCI. Under Crestron control (the default), set Script Access External/All on each Generic HDMI Display whose freeze the drawing calls for (EXT-02). The Crestron part applies EXT-02 and isn't stated in the training. [TR 1925 @ 00:06, 00:37, 00:44] "Video Freeze for NV Endpoints"

**VID-18 · CHECK** — NV-21-HU input limits: USB-C 4K60 needs DSC or reduced blanking; progressive formats only; 4:2:0 and HDR not supported. NV-32-H Mediacast to HDMI: a camera stream can be shown on HDMI Output 1 only; HDMI Output 2 doesn't support Mediacast. [H 10.5.2] Hardware/Video/NV-21-HU.htm; streamer_hdmi_switcher.htm

**VID-19 · CHECK** — NV-32-H in Core Mode: Core Model must be "NV-32-H (Core Mode)"; 64×32 network I/O, 32 peripherals; no Core redundancy; 16 audio tracks max, no MTP license; no Dante included (license up to 32×32). Counted toward the 32 peripherals: cameras, I/O (incl. NL), NV, TSCs, paging stations, managed plugins/extensions. Not counted: streaming I/O, loudspeakers, scripts, unmanaged plugins. [H 10.5.2] Schematic_Library/core_status.htm; [H 10.5.2] Hardware/Video/NV-32-H_Core_Capable.htm; [H 10.5.2] Reflect/Core_Management/Licensing.htm

**VID-20 · CHECK** — System Link (Core-to-Core AV): carries Shift AV streams and multicast audio only — no control, paging, Mediacast or unicast audio. Both systems: matching PTP settings (Design Properties), same Designer version. Transmitter/Receiver Stream Names must match (Dynamic Stream Name default Yes). Max 8 audio channels (default 2) and 32 AV streams (default 1) per component. Don't wire one AV stream to multiple Transmitter inputs. [H 10.5.2] Schematic_Library/system_link.htm

### 10b. Cameras, routers and USB video bridging

**VID-21 · SET** — Camera Router vs Mediacast Router (10.4+; pre-10.4 "Mediacast Router" opens as Camera Router).
  - Camera Router: inputs 1–255 (default 2), outputs 1–50 (default 1). Sources: NC cameras, NV-32 Mediacast out. Destinations: USB Video Bridges, NV-32 Mediacast in. Cannot feed NVM displays, cascade or connect to System Link. Only it proxies NC-Gen1 camera controls through the USB Video Bridge. [H 10.5.2] Schematic_Library/video_router.htm
  - Mediacast Router: inputs 1–255 (default 2), outputs 1–50 (default 2); can feed NVM decoders, cascade, has Output Enable (disabled output = unwired source, starts Idle timers). One input per output. [H 10.5.2] Schematic_Library/mc_router_class.htm
  - *QSC sources differ:* Mediacast Router page lists System Link Tx/Rx "No"; the Camera Router comparison table says "Yes"; the System Link page says Mediacast streams aren't supported.

**VID-22 · CHECK** — USB Video Bridge.
  - Supported: Core 8 Flex, Core 24f, Core Nano, Core 110f (110c not after 9.5), NV-21-HU, NV-32-H, NVM-302E/D, I/O-USB Bridge, TSC-70-G3, TSC-101-G3.
  - Formats by connection: NVM USB 3.0 only (USB-C), up to 1080p30. TSC-G3 and NV-21-HU on USB 2.0: 640×360 YUY2 only. Core 110f on USB 2.0: up to 960×540p15. USB 2.0 Support default: Enabled on Core 110f, Disabled on TSC-G3.
  - Auto Privacy: AP Delay 1–600 s (default 60); triggers globally only when all AP delays expire; cascaded routers aren't automated. With a Camera Router the bridge switches the router to Camera 1 input. UCI controls dragged from the bridge control only the active camera. [H 10.5.2] Schematic_Library/usb_uvc.htm; streamer_hdmi_switcher.htm

**VID-23 · CHECK** — Camera streams.
  - Mediacast goes camera → bridge directly (not through the Core). A bridge only sees cameras on its own subnet or via a gateway — check camera and bridge VLANs. Q-SYS picks the max format from all bridges in the design. Mediacast uses DSCP 26. One camera can multicast to several bridges, each at its own resolution. [H 10.5.2] Application_Integration/NC_Series_App_Guide/NC_Series_Conference_Integration.htm
  - Multicast needs IGMPv2 on the switches (FLAG). Preview streams always multicast; TSC UCIs get sluggish beyond 2–3 previews. Max ePTZ Zoom: NC-110 3–8, NC-90-G2 3–5 (default 4). [H 10.5.2] Schematic_Library/onvif_camera.htm
  - *QSC sources differ:* NC max Mediacast bitrate 25 Mbps (conference page; camera page text 1–25) vs 1–30 (camera page pin table).

### 10c. NVM Series (Mediacast) — NVM-302E / NVM-302D

**VID-24 · SET** — NVM-302E: Application NVM-E1 (default, no license) or NVM-E2 (license; two outputs at 4K30). HDMI Input Config 1×1 4K60 (default) or 2×1 4K30 (E1 only). HDMI AV Source Audio Channels 0 or 2–8 (default 2; 0 = video-only, disables Breakaway); Breakaway Audio default Disabled, not on USB-C. Encoder Is Required default Yes; AV Source Is Required default No. Preview streams up to 360p30. Names: letters, digits, hyphen only. [H 10.5.2] Schematic_Library/encoder.htm; hdmi_av_source.htm

**VID-25 · SET** — NVM-302D HDMI AV Display: Audio Source Selected Source (default), None or Audio Input Pins (HDMI only, not USB-C). Two separate Is Required properties (device and AV Display; display default No). Defaults: Source Select Count 4, Source/Display Control Count 5, Video Format Auto, HDCP Auto, HDR Auto, Idle 30 s, Sleep 10 min (Disable HDMI). Custom CEC not yet available. [H 10.5.2] Schematic_Library/hdmi_av_display.htm

**VID-26 · SET** — NVM Routing Groups.
  - Encoders can be in several groups; decoders in only one. Mediacast Output Count up to 20; Mediacast Outputs feed only AV Displays (no loops).
  - Audio Output Channels up to 8, default 1 (multichannel sources downmix to mono) — set 2+ for stereo program.
  - The group doesn't mix audio: wire its audio outputs to a Room Combiner for combining. Room Combiner Room Number must be unique (duplicates block deployment). When combined, only one AES67 receiver is active.
  - Name: letters, digits, hyphen; not starting/ending with a hyphen. [H 10.5.2] Schematic_Library/nvm_zone.htm; vstreamer_mediacast_namer.htm
  - NVM Designer (Tools > NVM > NVM Designer) is QSC's recommended starting point; manual Inventory + property assignment gives the same functional result (what the pipeline generator does). [H 10.5.2] NVM_Series_Overview.htm; [H 10.5.2] Schematic_Library/NVM_Designer.htm


**VID-29 · SET** — NVM Proxy (UCI control of NVM): a Video Component, not Inventory, with no pins.
  - Defaults: Routing Group Select 4 (1–25), Device Select 4 (1–50), Source Select 4 (1–50), control rows 5.
  - Omit the Routing Group selector to target one group; omit both group and device selectors to target one device. Changing the proxied device at runtime lets one UCI control many displays.
  - Divisible spaces: enable Link to Room Combiner so group gain/mute follow the Room Combiner room.
  - Proxy rows beyond the device's are blanked. [H 10.5.2] Schematic_Library/nvm_proxy_controller.htm

### 10d. Camera automation — ACPR and VisionSuite

**VID-27 · SET** — ACPR (Automatic Camera Preset Recall) plugin.
  - Cameras, the Mediacast Router and NM-T1 Mic In blocks need Code Names and Script Access "Script" or "All", or the plugin's dropdowns stay empty.
  - A Mediacast Router is required even with one camera; one router per plugin instance; ACPR drives one router output.
  - QSC NC cameras only. Cameras 1–8 (property up to 16). Primary camera n goes to router input n; its secondary to input n+8 (e.g. secondary 4 = input 12; with 16 primaries, secondaries on 17–32).
  - Mic limits: TCC2/TCCM, MXA920, ATND1061, Yamaha RM-CG up to 10 each; NM-T1 up to 16 (wire all four channel pins per unit, in order); discrete mics up to 90.
  - No gate or automixer ahead of the plugin's mic input.
  - Far-end input taken just before the speakers — QSC KB prefers the AEC reference. No local mics mixed in.
  - Seervision integration: Designer 9.10+, matching plugin versions, Seervision plugin Code Name entered and Script Access enabled.
  - [H 10.5.2] VisionSuite/VisionSuite_ACPR.htm; [KB 2024-09-13] "Tip | ACPR Best Practices and Considerations"
  - *QSC sources differ:* mic tap is pre-mixer and before AEC (Help) vs pre-mixer and post-AEC (KB; required for NM-T1/discrete crosstalk detection).

**VID-28 · CHECK** — VisionSuite.
  - Native (VisionSuite Designer) doesn't support divisible rooms or mics other than MXA920/TCC2 — use Legacy plugins for those.
  - SVS4 and VSA-100 can't be mixed in one plugin. Don't commission VisionSuite Designer alongside legacy plugins.
  - VSA-100 plugins need VSA Model = VSA-100 (it won't connect set to SVS1/4).
  - Licensing per LIC-06; camera streaming per VID-09.
  - [H 10.5.2] VisionSuite/VisionSuite_Overview.htm; [H 10.5.2] VisionSuite/seervision_control.htm; [H] VisionSuite/VS_Release_Notes/VS_Legacy_Release_Notes.htm (footer not checked)

---

## 11. Paging

**PA-01 · CHECK** — Exactly one PA Router (more won't compile) and at least one page station; ≤256 stations, ≤512 zones. [H 10.5.2] Schematic_Library/page_system.htm

**PA-02 · SET** — Priority 1 = highest; higher priority interrupts lower only on shared zones; Split mode for low-priority background messages; retry never applies to live pages. [H 10.5.2] Administrator/PA_Global_Settings.htm

**PA-03 · CHECK** — Attero Zip4: one extension per Zip4; one PA Router station per Zip4; Station ID unique and equal to the PA Router station input it feeds. [H 10.5.2] Schematic_Library/Attero_Tech_extension_Zip4.htm


**PA-04 · CHECK** — Page Station: one Inventory Page Station per physical station, and a PA Router must be in the design. Enable Expander (PS-X) makes the Aux Mic and GPIO components unavailable — don't generate them. [H 10.5.2] Schematic_Library/page_station_hardware.htm

**PA-05 · SET** — PA Router sizing: set Station Count = number of page stations in the drawing (default 8) and Zone Count = number of paging zones (default 8); Zone Audio gives one output pin per zone, so wire each zone output to its amp/zone channel. If every zone gets its own background music source, set BGM Input Per Zone = Yes; otherwise set it to No and set BGM Input Count. BGM Ducker Depth range is 0–60 dB (60 dB effectively mutes). **QSC sources differ:** the property table allows 512 zones, but the zone list says "up to 256" — keep generated designs ≤256 zones, or FLAG anything larger. [H 10.5.2] Schematic_Library/page_system.htm

**PA-06 · CHECK** — Core-to-Core paging: if pages cross Cores, set Remote Sources Count / Remote Destination Count to non-zero (destinations up to 32 zones). Remote Destination Tag names must match across Cores. Destination Count must be set before Remote Zone Group buttons appear on page stations. Tags are configured in Administrator, not in the design — FLAG this for commissioning. [H 10.5.2] Schematic_Library/page_system.htm

**PA-07 · CHECK** — On Core 110f/110c, a Q-LAN Redundant receiver consumes two streams. Count it that way in the stream budget (CAP-06) and confirm with Check Design (CAP-09). [H 10.5.2] Schematic_Library/page_system.htm

---

## 12. Capacity checks (per Core)

**CAP-01 · CHECK** — Softphones per design: NV-32-H (Core Mode) 1, Core Nano 2, Core 8 Flex 2, Core 110f 4, Core 110c 1, Core 510c 4, Core 510i/610/5200/6000 CXR 64. VoIP instances per the Core table: Core 24f 8, Server Core X10 32, X20r 64, X50r 96. Teams and Webex don't natively accept third-party SIP devices (Teams needs an SBC) — QSC recommends USB bridging instead. [H 10.5.2] Schematic_Library/Softphone.htm; Schematic_Library/core_status.htm
  - *QSC sources differ:* the Core Manager Softphones page says "Core 110f max 4; all other Cores 64" [H 10.5.2] Core_Manager/System_Management/Softphones.htm; the component page and Core table give lower limits for Nano/8 Flex/NV-32-H/110c/510c/24f. Use the lower figures.

**CAP-02 · CHECK** — Audio Player: Track Count must match multi-track files; 16 tracks standard (more needs MTP license); NV-32-H (Core Capable) max 16 tracks, no MTP. [H 10.5.2] Schematic_Library/audio_file_player.htm; Reflect/Core_Management/Licensing.htm

**CAP-03 · CHECK** — Snapshots: global bank 1–24 (default 4); user banks 1–24 (default 8). [H 10.5.2] Schematic_Library/snapshot_controller.htm


**CAP-04 · CHECK** — Server Core capacity (network I/O channels / streams / Dante incl.→max / AEC @200 ms / peripherals):
  - X10: 256×256 / 128×128 / 8×8→128×128 / 64 / 256+; MTP 4 rec, 16 play (→128); 32 softphones. [H 10.5.2] Hardware/Processing/Server_Core_X10.htm
  - X20r: 384×384 / 192×192 / 8×8→256×256 / 128 / 256+; media/WAN 96×96. [H 10.5.2] Server_Core_X20r.htm
  - X50r: 4096×4096 @10 Gbps but **512×512 @1 Gbps**; streams 1024×1024 @10 Gbps, 256×256 @1 Gbps; Dante 8×8→512×512; AEC 256; 512+ peripherals; 96 softphones. Use the 1 Gbps figures unless the drawing shows 10 Gbps SFP+ links on LAN A/B. [H 10.5.2] Server_Core_X50r.htm

**CAP-05 · CHECK** — Core 610 (discontinued; Discontinued list in Core Model): 256×256 network I/O; Dante 8×8→256×256 with license; 64 AEC; 64 VoIP; recommended ≤128 NL/NM/QIO peripherals combined. [H 10.5.2] Hardware/Processing/Core_610.htm


**CAP-06 · CHECK** — Network audio has two separate limits per Core: channels and streams, shared across Q-LAN, AES67, Software Dante, ST 2110 and System Link. On most Cores streams = half the channels, and the stream limit is often hit first. Check both. Check Design shows the authoritative maximum. Examples (channels / streams): Core Nano and 8 Flex 64×64 / 32×32 (128/64 with license); Core 24f 160×160 / 80×80; NV-32-H 64×64 / 32×32; Core 610 256×256 (384 licensed) / 256×256 fixed; Core 5200 512×512 / 256×256. Mediacast camera video doesn't count — it bypasses the Core. Wired HDMI breakaway/decoder audio does count. [H 10.5.2] Schematic_Library/core_status.htm; NC_Series_Conference_Integration.htm; [TR 1415 @ 1:05–1:28]


**CAP-07 · CHECK** — NM-T1 and third-party mic AEC share processing (sliding scale). Limits depend on the Mic In Bandwidth property. Max NM-T1 at Wideband / Fullband, with third-party AEC channels left at that max:
  - NV-32-H: 3/0, 2/0. Core Nano / 8 Flex: 3/0, 2/0 (with Collaboration Bundle: 6/4, 3/8).
  - Core 24f: 10/8, 6/0. Core 110f: 4/8, 2/8.
  - Server Core X10: 16/40, 16/16. X20r: 24/128, 24/96. X50r: 112/0, 64/0 (depends on Network Speed; confirm with Check Design).
  - Core 510i / 610 / 6000 CXR: 14/64, 14/40. Core 5200: 28/96, 28/48.
  - These are planning guidelines; Check Design is authoritative. [H 10.5.2] Hardware/Audio_IO/NM-T1.htm

**CAP-08 · SET** — Room Combiner: Rooms 2–256, Walls 1–256, Mono or Stereo, BGM inputs 0–32. Each wall's Rooms box must list the rooms it joins (the most common failure is leaving it empty). For rooms in a row, one wall per adjacent pair (e.g. "1 2", "2 3"). Syntax: space/+/, separate; -/> ranges; * all; ! or ~ not. Re-linking moves differing gains to the lowest and differing mutes to muted. [H 10.5.2] Schematic_Library/room_combiner.htm; [KB 2023-05-11] "How To | Use the Room Combiner" (support.qsys.com)


**CAP-09 · CHECK** — Use Check Design (Shift+F6) figures as the pass/fail source.
  - What it reports: Cat 1 DSP (standard) and Cat 2 DSP (AEC incl. NM-T1, NFC, VAD speech detection — these share one pool), Audio Player channels, peripheral count, network audio in/out channels, bandwidth, Core feature licenses, Reflect licenses.
  - Counting: card I/O counts only when the card is in the design and wired, and only wired connectors count. I/O cards inside the Core don't count as network audio. Loudspeaker Monitoring adds one network input channel per DataPort card.
  - It can't predict non-real-time load (Lua, plugins, file playback, Softphone, Media/WAN streaming, firmware management) — leave headroom when the design is script- or stream-heavy (FLAG).
  - Licensed features always run in Emulate. [H 10.5.2] Q-Sys_Designer/016_Check_Design.htm

---

## 13. Licenses the design will need (report)

**LIC-01 · FLAG** — Scripting Engine license for Block Controller, Text Controller, Control Script, Scriptable Controls and plugins. [H 10.5.2] Reflect/Core_Management/Licensing.htm

**LIC-02 · FLAG** — Software Dante license by total channel count — not additive (16x16 needs a 16x16 license, not two 8x8). [H 10.5.2] Licensing.htm

**LIC-03 · FLAG** — MTP license when Audio Players total more than 16 tracks; AV Bridging license per TSC-70-G3/TSC-101-G3 using sound card, speakerphone, USB video bridge or HID conferencing. UCI Deployment license not required from v10.0. [H 10.5.2] Licensing.htm

**LIC-04 · FLAG** — Licensed features run in Emulate without a license; licenses are needed only when deployed to a Core. [H 10.5.2] Licensing.htm; [KB] "Are feature licenses required to test scripting or UCIs?"


**LIC-05 · FLAG** — Report these when present: NVM-E2 dual-output mode needs one SLNVM-E2 license per encoder (otherwise NVM-E1); VSA-100 needs a VisionSuite license; vCore needs a license (30-day online check); Dante beyond 8×8 on Server Cores / Core 610 needs a feature license. [H 10.5.2] NVM_Series_Overview.htm; Hardware/Video/VSA_100.htm; vCore/vCore_Requirements.htm; Core_610.htm; Server_Core_X10.htm


**LIC-06 · FLAG** — Video licenses: AV Bridging (SLQBR-P) per TSC-70-G3/TSC-101-G3 when it uses sound card, speakerphone, USB Video Bridge or HID Conferencing; NV-32-H (Core Mode) Video Streaming license for any Shift streaming where the Core is an NV-32-H; VisionSuite = two licenses (perpetual feature + term update). [H 10.5.2] Reflect/Core_Management/Licensing.htm
  - NV-21-HU: no AV Bridging license since 9.12. [KB 2024-11-18] "FAQ | Which Q-SYS Devices support the AV Bridging Feature License (Part #: SLQBR-P)?"; current Licensing page lists only TSC-G3.

---

## 14. Snapshots

**SNAP-01 · SET** — With a non-zero Ramp Time some components aren't recalled (Crossover, Text Controller, custom Integer/Hex knobs). [H 10.5.2] snapshot_controller.htm

**SNAP-02 · SET** — Saving a whole Text/Block Controller in a snapshot stores its code; loading it overwrites current code. Avoid the "Is JSON" snapshot property. [H 10.5.2] snapshot_controller.htm

---

## 15. Lua / generated scripts

**LUA-01 · SET** — Q-SYS Lua is sandboxed: no shared globals between scripting components. Local = ephemeral (garbage-collected); global = persistent. [H 10.5.1] Control_Scripting/Q-SYS_Lua_Scoping.htm; [DEV] Recommended_Practices/LuaScoping.htm

**LUA-02 · SET** — Use local only for temporaries inside functions; never at the top level of a script (including plugin runtime code). [DEV] LuaScoping.htm

**LUA-03 · SET** — Never declare these local: Timers, TcpSockets, UDP/SSH sockets, WebSockets, serial ports, serial server ports. Store objects handed over by TcpSocketServer/UsbMonitor/MidiMonitor handlers in globals. [DEV] LuaScoping.htm; [H 10.5.2] Using_Lua_in_Q-Sys/Timer.htm; TcpSocket.htm

**LUA-04 · SET** — Stop timers and clear their EventHandlers before setting them to nil. [DEV] LuaScoping.htm

**LUA-05 · SET** — Use the Timer object (Timer.CallAfter for one-shots), not native Lua delay/time functions. Timer.Now differs between Emulate and Run. [H 10.5.2] Using_Lua_in_Q-Sys/Timer.htm

**LUA-06 · SET** — TcpSocket: Connect() only starts the process — don't Write until the Connected event; ReconnectTimeout default 5 s (0 disables); use NewTls() for TLS. [H 10.5.2] Using_Lua_in_Q-Sys/TcpSocket.htm

**LUA-07 · CHECK** — Main-body code runs at deploy and on every script update; avoid long loops ("Max execution limits exceeded" = one call used too many CPU cycles, usually an infinite loop). Lua arrays are 1-based. [H 10.5.1] Using_Lua_in_Q-Sys/01_Using_Lua_in_Q-Sys_Overview.htm

**LUA-08 · SET** — UCI Script tab scripts are per-UCI and don't support all Lua methods. Text Controller replaces Scriptable Controls in new designs. [H 10.5.1] 01_Using_Lua_in_Q-Sys_Overview.htm; [H] Schematic_Library/scriptable_controls.htm

---

## 16. External control (for the pipeline's live checks)

**EXT-01 · CHECK** — QRC: TCP 1710, JSON-RPC 2.0, null-terminated; the client must talk to the Core at least every 60 s or it's disconnected (Change Group poll or NoOp); max four change groups; ChangeGroup.AutoPoll available. Only components with Script Access External/All are reachable. [H 10.5.2] External_Control_APIs/QRC/QRC_Overview.htm; Code_Name_Script_Access.htm


> **Pipeline context (from Matt, not QSC):** if the drawing shows no Q-SYS touch panel, assume a Crestron processor controls the system (about 99% of jobs). Apply EXT-02…08; UCI-01/02, DEV-23 (TSC) and the TSC parts of DEV-22 apply only when a Q-SYS panel is drawn.

**EXT-02 · SET** — Every component Crestron must control or read needs Script Access = External (QRC only) or All (QRC + scripts/plugins). The default None blocks QRC. Typically: gains/mutes, routers/source selects, Room Combiner, snapshot controllers, Softphone/POTS, cameras/Mediacast Router, NVM Proxy. Code Names are auto-assigned and kept unique by Designer; set meaningful ones, since the Crestron program references them. [H 10.5.2] Control_Scripting/Code_Name_Script_Access.htm; External_Control_APIs/QRC/QRC_Overview.htm

**EXT-03 · SET** — QRC (TCP 1710) controls components directly — no Named Controls needed. If a Crestron module uses the older ECP Named Controls instead: one Named Control per control, names case-sensitive, names with spaces must be quoted in ECP. [H 10.5.2] QRC_Overview.htm; Schematic_Library/external_control.htm

**EXT-04 · CHECK** — Change Group budget (512 per Core total): each external control system uses 0–4 (QRC max four per connection); each Lua script component with a component-control EventHandler uses 1; each running UCI (TSC, UCI Viewer, iOS) 1; each Designer instance 1; redundant Core 1–2. Groups are deleted when the connection drops, and the controller must re-create them. [H 10.5.2] External_Control_APIs/external_controls_change_groups.htm; QRC_Overview.htm

**EXT-05 · FLAG** — Crestron Q-SYS Module Set (report to the Crestron programmer):
  - Delay the Core module's Initialize 10–15 s or more after program start (a pulse is preferred).
  - Drive the other modules from the Core module's Initialized output, and hold each module's Initialize high so it registers into a Change Group.
  - Hold Poll_Enable high wherever feedback is needed.
  - QSC states these modules are made and supported by Crestron, not Q-SYS support.
  - [KB 2023-05-22] "Tip | Best practices in using Crestron's Q-SYS Module Set"; [KB 2025-06-18] "Troubleshooting | Crestron Q-SYS Module Feedback Issues"

**EXT-06 · FLAG** — If Core security is on, the Crestron connection needs its own user: External Control Protocol = Yes, numeric PIN; Guest ECP = No. This is set in Administrator / Core Manager, not the design — report it. [KB 2026-09-09] "How To | Adding a PIN for use with external control"; [H 10.5.2] Security/Configure_Security.htm

**EXT-07 · FLAG** — Redundant Cores: the controller keeps connections to both Cores, sends commands only to the one reporting active (State), checks IsRedundant/DesignCode match, and polls to confirm commands after failover. [H 10.5.2] QRC_Overview.htm

**EXT-08 · SET** — Room combining under Crestron control: Crestron (or a GPIO partition sensor, RC-04) drives the Room Combiner wall Open controls and the matching ACPR/NVM state. So the Room Combiner, ACPR instances and NVM Proxy/Routing Groups need Script Access External/All (EXT-02, VID-27).

**EXT-09 · FLAG** — Security hardening is almost entirely commissioning work, not part of the design file. Of QSC's 17 hardening steps, only the UCI Private = Yes property lives in Designer, and Core Manager and Reflect ignore it. So the generator should set Private = Yes on any UCI that needs PIN protection and hand the rest to commissioning as a checklist. Points for the Crestron programmer and IT: external control other than the HTTPS Management APIs is unencrypted, so QRC on TCP 1710 is plaintext; give Crestron a dedicated user with a PIN (EXT-06); and decide with the designer which unused network services to turn off. Core Manager secure communication (certificates) is not recommended above 64 peripherals — FLAG it on large designs. [H 10.5.2] Security/Configure_Security.htm

---

## 17. UCI and paging access (design-file settings)

**UCI-01 · SET** — Mark sensitive UCIs Private on touch screens (Core Manager and Reflect ignore Private); UCIs are open by default, so plan UCI PINs. [H 10.5.2] Security/Configure_Security.htm; Core_Manager/System_Management/User_Control_Interfaces.htm

**UCI-02 · SET** — Paging stations in public spaces: require user logon/PINs; restrict Virtual Page Stations with UCI PINs. [H 10.5.2] Security/Configure_Security.htm; [TR 2786]

---

## 19. Room combining (divisible spaces) — consolidated

Everything the pipeline needs when a drawing shows a movable wall or partition. Rules already elsewhere are cross-referenced, not repeated.

**RC-01 · CHECK** — Platform: RoomSuite Modular System does not support divisible or combinable rooms — QSC says to use a Core-based system. VisionSuite Native also doesn't support divisible rooms (as of 10.4.1) — use the Legacy ACPR/Seervision plugins. [KB 2026-02-18] "FAQ | Does Q-SYS RoomSuite Modular System support divisible or combinable rooms?"; [KB 2026-07-30] "FAQ | Does VisionSuite Native support divisible rooms or multiple rooms in a single design?"; [PDF p.11, p.44] "Designing for VisionSuite" — https://www.qsys.com/resource-files/productresources/dn/visionsuite/q_dn_designingforvisionsuite.pdf

**RC-02 · SET** — Room Combiner component: one Room per subdivided space, one Wall per movable partition (CAP-08 has ranges and syntax).
  - Each wall's Rooms field must list the rooms it joins. QSC's most common failure is leaving it empty. For rooms in a row, one wall per adjacent pair. Add one or two spare unconfigured walls for unusual cases.
  - The wall Rooms entries and Open buttons are controls, not properties. QSC training notes the Room Combiner can only be configured while running on a Core or in Emulate. So the generator must write them as saved control values (or a snapshot), and the validator should check them in Emulate. [H 10.5.2] Schematic_Library/room_combiner.htm; [KB 2023-05-11] "How To | Use the Room Combiner"; [TR 571] "Room Combining Part A" lesson tips

**RC-03 · SET** — Room Combiner signal behavior the generator relies on.
  - Combined rooms carry identical signals at every combined room's output.
  - Room Input Mute removes that room's input from all rooms it's combined with. Output Mute and Gain act on the whole combined group.
  - BGM: 0–32 inputs, per-room select/gain/mute.
  - Link buttons (Input Mute/Gain, BGM Mute/Select/Gain, Output Mute/Gain) only act on combined rooms. When a link is enabled with differing settings, gains go to the lowest, mutes to muted, and BGM Select to the lowest-numbered input.
  - Stereo mode = L/R per room with one control set; Mono default. [H 10.5.2] Schematic_Library/room_combiner.htm

**RC-04 · SET** — Partition sensing: drive each wall's Open control from a partition sensor on a GPIO input (QSC tech note: nSYA IR sensor, needs a 12 VDC GPIO supply, inputs set to Digital Input; example on QIO-FLEX4A). The QSC ACPR guide also recommends a ceiling partition sensor to decide which instances run. [KB 2026-09-01] "Tech Note | Integrate nSYA IR Partition Sensor with Q-SYS for Automated Room Combining"; [PDF p.13] "Designing with ACPR" — https://www.qsys.com/resource-files/applicationguides/q_designingwithacpr_application_guide.pdf
  - Check the GPIO type holds state across boot/redeploy (DEV-18).

**RC-05 · CHECK** — AEC when rooms combine (application of AEC-01/02/18 — QSC pages state the rules, not a combine-specific procedure):
  - Each AEC's reference must equal what is actually played in the room its mics hear, in every wall state. When rooms combine and loudspeakers in both rooms play the same far-end/program audio, the reference must follow that combined feed (AEC-01).
  - A mic must never reach its own reference or the reference of a mic hearing the same talkers, including through the combined mix (AEC-02).
  - QSC white paper: one AEC per mic; room-to-room full duplex uses each room's AEC output as the other room's reference; mix-minus suits extended rooms with separate loudspeaker zones [PDF p.14–16, p.19].
  - Mic processing after the AEC (AEC-04) — so the Room Combiner sits after each room's AEC/mic processing.
  - The last bullet is an implication of AEC-04, not a QSC sentence.

**RC-06 · FLAG** — Automixers across combined rooms: the QSC Room Combiner page doesn't describe linking automixer NOM or thresholds across rooms, and no QSC document found specifies it. Report it as a designer decision (e.g. a separate combined-state automixer path). Don't auto-generate linked automixers as if QSC defined them.

**RC-07 · SET** — Cameras (ACPR) in divisible rooms: one ACPR instance per room section with its own cameras, plus one more for the combined configuration (three for two sections). All can run in one design on one Core. Enable/disable instances by wall state (Tracking Bypass / plugin enable), driven by the partition sensor. Each instance needs its own Mediacast Router (VID-27); ACPR requires the Scripting Engine license (p.4). [PDF p.4, p.13] "Designing with ACPR"
  - VisionSuite: voice lift is generally not recommended with VisionSuite (shot accuracy degrades) [PDF p.11] "Designing for VisionSuite"; VisionSuite needs Core 24f or better [PDF p.11].

**RC-08 · SET** — Video in divisible rooms (NVM): assign each room's Routing Group to the Room Combiner (unique Room Number per group, or deployment fails). When combined, SSLs and audio merge, and only one AES67 receiver stays active. When separated, displays with an invalid source fall back to the first valid one. The Routing Group doesn't mix audio — wire its outputs into the Room Combiner (VID-26). NVM Proxy: enable Link to Room Combiner (VID-29). [H 10.5.2] Schematic_Library/nvm_zone.htm; nvm_proxy_controller.htm

**RC-09 · SET** — Conferencing compute / controllers (Q-SYS Connect for Zoom Rooms, divisible example):
  - Divided: one Q-SYS Connect instance per room compute, each TSC-101-G3 mapped 1:1.
  - Combined: one primary compute runs the meeting, and a Mediacast Router switches controller UI and touch between computes.
  - Design: one Virtual UC Controller per compute; each TSC set to Mediacast Display = Yes; router (e.g. 4×4) between UC controller outputs and TSC inputs; Designer 10.2.1+.
  - [KB] "Quick Start | Q-SYS Connect for Zoom Rooms" (date not shown)

**RC-10 · CHECK** — Axon C1 wall controller with a Room Combiner (Designer 8.4+, C1 firmware 1.2.0+): give the Room Combiner a unique custom name (the block text turns italic) and set the C1 extension's Plugin Mode = Room Combiner. Then select that combiner by name and assign one room number per C1. For C1 source select, set Room Combiner BGM inputs = number of sources, wire each source to its own BGM input, and set each C1 selection's "Input #" to match. Multi-room control uses the Room Combiner plus snapshots. In a Crestron-controlled room (EXT-02), a drawn C1 is unusual — FLAG it to confirm before generating. [KB 2025-06-30] "How To | Use the Attero Tech Axon C1 with the Room Combiner component" (support.qsys.com)

**RC-11 · CHECK** — Validator checklist for each drawing wall: a Room Combiner wall exists with the correct Rooms list; a partition input (or UCI button) drives Open; every AEC reference matches each wall state; ACPR has room + combined instances; NVM groups assigned to the combiner with unique room numbers; the controller (Crestron by default, or Q-SYS UCIs if a Q-SYS panel is drawn) can reach every combine-related component (Script Access External/All). The last two items are suggested checks, not QSC sentences.

---

## 18. Product coverage log (what was checked for this file)

Checked on 10.5.2 Help (component and hardware pages) plus manuals where cited. "Common only" = nothing beyond the shared inventory rules (DEV-01…14).

- **Rules added:** Core Nano, Core 8 Flex, Core 24f, Core 110f/110c, Core 610, Server Core X10/X20r/X50r, vCore, RoomSuite RMP-100/QIO-VEN4, MPA-Q, SPA-Qf, CX-Q/CX-Qn (and CXD-Qn/DPA-Qn Standalone note), NL Series, NM-T1, QIO-24f, QIO-FLEX4A, QIO-WP-BT, QIO-TEL2, TSC-G3, PS-TSCG3, PS-X expander, NC cameras, NV-32-H, NV-21-HU, NV-1-H-WE, NVM-302D/302E, VSA-100, I/O-USB Bridge, Attero Zip4.
- **Also added this pass:** QIO-GP8x8, QIO-IR1x4, QIO-S4, QIO-LVR4, QIO-AES8x8, Attero extensions (unD6IO, unDX2IO+, unAX2IO+, Axon D2i, A4FLEX, DTH1620), CDN64 card, NV/NVM video chain (sources, displays, routers, Routing Groups, System Link, USB video bridging, licenses).
- **Common only (no product-specific design rule found):** QIO-ML24i, QIO-L24o, QIO-ML4i/ML2x2/L4o (hardware pages list connectors only; mic/line rules in DEV-14/15 and section 6 apply), CIML4 (Mic/Line In card has no adjustable properties), NL-SB42 (beyond NL rules), Axon C1 (menu built in unIFY, not in the design).
- **Also added (pass 3):** MPA-Q manual (PDF pages), NM-T1 capacity, Room Combiner, Call Sync, HID Conferencing, TSC Status/Control, DCIO, unD6IO-BT.
- **Also added (pass 4):** AEC section rebuilt from the AEC Signal Flow and Troubleshooting pages plus the white paper (AEC-14…19); ACPR, VisionSuite and NVM Proxy (VID-27…29); CX-Q/CXD-Q/DPA-Q Amp Output; current Gating Automixer and Priority Ducker; Core clock source; legacy CODP4/CCN32/CAN32 cards.
- **Also added (pass 5):** room combining consolidated (section 19, RC-01…10) and Crestron/external control (EXT-02…08).
- **Also added (pass 6):** PA-05…07 (PA Router sizing, Core-to-Core, redundant receivers), AUTO-06 (gain-sharing automixer), NA-11 (unDX4I), NA-12 (Axiom AXPio/USB1), DEV-25 (CTEL4/POTS), RC-10 (Axon C1 + Room Combiner; checklist renumbered to RC-11), AEC-20 (USB speakerphone vs sound card for UC PCs), NA-13 (Q-LAN Core-to-Core TX/RX), VID-30 (Video Freeze), EXT-09 (security hardening), AEC-21 (MTR / Q-SYS Connect).
- **Not yet covered:** unDNEMO (Help page unreachable); COL4 card (hardware page only: four balanced line outputs, configured by the Line Out component, which has no adjustable properties per the 8.1 Help — no rule needed beyond the generic output-gain rules); TSC Gen2 (covered by the generic touch-screen rule DEV-23).

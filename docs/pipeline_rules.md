# CADtoQsys: the rules behind every decision

Every choice the pipeline makes is logged in the job's **Decisions** document with the rule ID below. This document says what each rule does and why. The pipeline reads the drawing, lists what is wrong with it, and resolves every question by these rules: no engineer signs off, and a drawing error never stops the run.

Sources: rules marked **Matt** are project policy; rules marked **QSC** come from Q-SYS documentation (Q-SYS Help 10.5.2, QSC support articles, training and manuals; each QSC rule with its exact source is in **QSC Best Practice Reference.pdf** in this folder).

## 1. Reading the drawing

- **R1 Direction comes from the device.** A mic, computer, receiver or decoder output is a source (Core input). A speaker, amplifier, recorder or encoder input is fed by the Core (Core output). A FLEX port takes the direction of what is on it: mic or computer = input, speaker or amp = output. Labels starting TO / FROM also give direction.
- **R2 Core model.** The rack elevation and port labels outrank the title box (title boxes are often a reused symbol). When the same Core is drawn more
  than once (wired on the signal-flow sheet and again on a rack elevation), the design is built from the one with the audio wires.
- **R3 Port mapping.** FLEX n becomes dedicated input n or dedicated output n on the real Core; Flex channels are used only when dedicated channels run out. Ports drawn plainly (IN 3, INPUT 3, MIC 3 / OUT 3, OUTPUT 3) are the same dedicated rows when the Core has them; on a Core with only Flex channels (Core 8 Flex) they are Flex channels. Every Flex channel used is set to its direction in the design (Designer's default is all inputs, which would leave a Flex output silent).
- **R3 Cores with no local audio (QSC Help).** Core X10 / X20r / X50r / 610 / Nano have no analog inputs or outputs, and Core 510i / 510c have audio only on I/O cards. An audio connection drawn on such a Core's own ports cannot be built: it is left unconnected and flagged HIGH.
- **R3 I/O cards.** Cards drawn in a card-frame Core (CIML4, CIML4-HP, COL4, CDN64, CAES4) go in the slot letters printed on the drawing; with no letters, in slots A, B, C... in the order drawn. Every channel wired on a CIML4 or COL4 card is connected on that card's own block ('Slot A Mic/Line In' 1-4, 'Slot F Line Out' 1-4).
- **R3 FLEX beside dedicated rows.** When the Core is drawn with its own MIC/LINE or OUT rows as well as FLEX, FLEX n is flex channel n. Rows numbered past the dedicated ones are the flex channels too: MIC/LINE 11 on a 110f is flex channel 3.
- **R9 Drawing errors never stop the run.** Each one is handled by a rule and listed in the Issues document.
- **R9 Any drafting style.** A drawing made with a device block library is read block by block. Any other drawing, CAD or PDF, is read by its geometry: device names, port labels and the lines between them. A Core table that reaches no device is not trusted; the drawing is then read by geometry instead.
- **R9 Two readings of a PDF.** A Core I/O table is used when it names real devices. A short table is compared with the sheet's own lines and the fuller reading is kept; a table that only lists connectors (RJ45, CS3) is not a Core I/O table.
- **R9 Wires that continue on another sheet.** A bubble that names a letter and a sheet (AA / AV-5.02) is followed: that sheet is read too and the two halves are joined. A bubble that names the wrong sheet is joined when only one match exists, and reported as a drawing error.
- **R9 Terminal strips** are passed straight through: row n in is row n out.
- **R9 Pictures without a device box.** A wire that ends at a connector flag takes the tag or make and model beside the picture (cameras, ceiling mics). A wall plate in a dashed box is named by its tag, its ports by the words over each wire. A mic picture with no name at all is called by its wire number (MIC-7).
- **R9 Destination flags.** A tag alone in a small cell, with the same tag drawn elsewhere as the device, is a destination and not a second device. A wall symbol whose wire ends at a flag (AV-ECS-1) is joined to that device's port carrying the symbol's own flag (BT1): first flag to first symbol, down the sheet. Symbols with the same tag are numbered TP1, TP1 #2, TP1 #3.
- **R9 Quantity notes.** 'SHURE SLX4 QTY 6' over a row of six like tags gives all six their make and model.
- **R9 Equipment schedule.** When a drawing names a device only by item number (4-11, 4-61...), make and model come from the equipment schedule in the same document set, page cited. Each one is listed in the Decisions document as a warning.
- **R9 Schedule by tag.** Make and model also come from a schedule that lists devices by tag (AV-DSP-1 = QSC Core 110F), including the Core itself. A row for a type (AV-SP5-C) covers the drawn ones numbered from it (SP5-1, SP5-2). The first maker listed is used, not the accepted equals. Two different models for one tag are reported and neither is used.
- **R9 Rack and wall versions.** When the schedule lists AV-TP1-R and AV-TP1-W and the drawing says only TP1, the model is used when both rows agree on it.
  The same applies when a drawing names a device only by its tag (SP-1, SUB-2) and a schedule in the document set lists that tag: a table with LABEL / TAG + MAKE + MODEL columns, or an equipment list whose rows end in the tags they cover (`[SP-1 thru SP-4]`; `[for SP-1 ...]` is an accessory and is not used). Used only when every listing of that tag agrees: when one bid set reuses a tag in several rooms with different equipment, nothing is filled in and the conflict is listed instead.
- **R11 Existing gear.** A Core marked NEW gets a new design. A Core marked EXISTING, or unmarked on an upgrade drawing, gets no new design: it gets a change list for its existing design file.
- **Built from the drawing only (Matt).** Devices, ports and wiring come only from the drawing / master list. Nothing is invented; anything missing is reported.

## 2. Audio and network

- **R4 Network audio = Dante (Matt)** unless the drawing lists AES67 for that device. All Dante devices share one Software Dante receive block and one transmit block. Channel counts per device come from the device catalog.
- **R4 AES67-only amplifiers.** An amplifier that takes AES67 but not Dante (Powersoft Quattrocanali DSP+) is fed over AES67. Outputs that share one speaker are one zone: the amplifier's own DSP splits the signal.
- **R7 CX-Q channel count.** K8 models (2K8, 4K8, 8K8) have 8 amplifier outputs, K4 models have 4 (counted in Designer 10.5.2). A drawn output past the amplifier's last channel is reported HIGH and not wired.
- **R7 CX-Q inputs.** A mic or source wired to the amplifier's own Mic/Line input becomes that input channel, carried to the Core over Q-LAN. The CX-QN has no analog inputs: such a wire is reported HIGH.
- **R4 Switch by description.** A device the schedule describes as a network switch counts as the switch, whatever its model number.
- **R4 Media wall plates.** A Dante wall plate (Attero unD6IO-BT) brings 4 channels into the Core: 1-2 Bluetooth, 3-4 RCA / 3.5 mm. A discontinued model is built as drawn and reported HIGH.
- **R9 Several systems in one drawing set.** Each Core with its own wired audio gets its own design and its own reports. Two Cores are two systems when no wire joins them on a sheet, or when the same port of a Core with the same tag goes to different things on two sheets. A rack elevation or other page that nothing ties to one of the systems is named in the report and not used.
- **R4 Patch panels.** A network patch panel with wires on to the switch counts as the switch: a device wired to one of its jacks is on the network.
- **R4 Network audio devices the tool does not know.** A device with a drawn Dante port (DANTE, PRI, SEC) that is not in the equipment list, such as a mixing console, is reported HIGH with what to add. It is never left out without a word.
- **R4 Network mic/line wall plates (Symetrix xIO / xIn XLR, xIO Bluetooth).** Added as Dante sources with the channels of the manufacturer's table, sized to the inputs drawn in use. A plate input fed by a mixing console or player is line audio: no echo canceller and no mic mixer.
- **R7 Amplifier with speakers but no feed.** An amplifier that drives speakers on the drawing and that nothing in the design feeds is reported HIGH with its speaker circuits. No zones are invented for it.
- **R7 One speaker output, several inputs.** When the drawing shows one unnumbered speaker output (70V) on an amplifier the Core feeds on several inputs, each input keeps its zone and the report asks how the amplifier combines them.
- **R15 Wall plate mic jacks.** An XLR jack marked M-1, M-2 ... on a tagged wall plate (WP-1) is a mic input, named after the plate and the jack.
- **R4 Q-SYS table mics (NM-T1).** Added from Designer's inventory with its four beams wired as mic channels. Its Mic In component has its own echo canceller, so no AEC block is added for it; its Reference pin gets the same mic-free reference mix as the other echo cancellers.
- **NA-02 Dante block size (QSC).** Software Dante blocks are 8, 16 or 32 channels (the sizes the Q-SYS Help documents); the smallest is 8.
- **DP-01 QoS (QSC).** When the design has Dante, Design Properties QoS Preset = Audinate (PTP 56 / audio 46 / video 26). Set it back to Q-LAN only if the site uses a Q-SYS NS Series switch.
- **R15 Mics (Matt).** A mic on the network switch (RJ45 / PoE) is Dante. A mic drawn into a Core input is analog and uses the Core's mic preamp, after checking that input has a preamp and phantom power; if the Core can't take it, it is not wired and flagged.
- **R15 Dynamic mics.** SM58, SM57, Beta 58 and mics the drawing calls dynamic get no phantom power. The preamp starts at 0 dB like the others, and the report says it needs more gain than a condenser.
- **R15a Preamp start (Matt).** Analog mic preamps start at 0 dB. The report gives the gain the mic is expected to need (from its sensitivity) for setting on site.
- **R10 Phantom power.** Condenser mics on Core inputs get phantom power.
- **R16 AV endpoints.** A Q-SYS NV-32-H carrying HDMI sources feeds its audio into the program path.
- **Q-SYS I/O expanders (QIO).** QIO-L4o, ML4i, ML2x2, L24o, ML24i and AES8x8 are added from Designer's own inventory list and each channel with a wire is connected. The control expanders QIO-GP8x8, S4, IR1x4 and LVR4 are added with their blocks on a Control page; what is wired to each contact is listed, and their pins are left for the programmer. Rename the device in Q-SYS Configurator to match the design. Not built yet, listed HIGH: QIO-TEL2, 24f, FLEX4A and the CDN64 Dante bridge.
- **R15 input sensitivity per input type.** 0 dB preamp gain is the highest sensitivity of that input, read from Designer: Core 110f +21 dBu, Core 8 Flex / 24f and QIO +24 dBu, CIML4 card +27 dBu.
- **Mic wired through another box.** A microphone that reaches the Core through a processor drawn in between is still a microphone, named after the mic. Phantom stays OFF with one HIGH item, because the box may already power it.

## 3. Echo cancelling and far end

- **R5 AEC (QSC AEC-01/03/12/20).** When the room has a far end (a PC softphone on the Core USB bridge, or a codec) or the drawing says AEC, every mic gets a Q-SYS echo canceller: one channel per mic, grouped by mic type, nothing in front of it. Mic processing (automixer) comes after the AEC. With no far end there is nothing to cancel, so no AEC is added.
- **USB bridge mode.** With an AEC in the design, the Core USB bridge is an Echo-Canceling (EC) speakerphone, which tells the PC to turn its own echo canceller off. A USB far end with no mics in the design uses Non-Echo-Canceling (NEC), so the PC keeps its own.
- **R6 Far end never invented.** No far end drawn = none in the design, and it is reported.
- **R12 Mix-minus.** A codec's own audio is never sent back to a codec.
- **Mics with nowhere to go (Matt).** Mics with no far end, send, recorder or USB path on the drawing are added to the design (their receive channels / inputs exist) but NOT wired, and flagged.

## 4. Mixing and levels

- **R7 Zones.** One output and one gain per amplifier input / zone. A Dante-fed amplifier gets one Dante transmit channel per zone. A Q-SYS network amplifier (CX-Q) is added to the design and each zone feeds its Amp Output channel over Q-LAN (no Dante, no analog wiring). When amplifiers and speakers are drawn but no source reaches the Core, the speaker side is still built (zone gain, limiter, amplifiers) and the missing sources are flagged HIGH.
- **R8 Program.** Program sources go through the PROGRAM gain into the speaker mix and the send mix.
- **Unity (Matt).** Every input and gain starts at 0 dB, unmuted.
- **Mics into the room speakers** start OFF, to be brought up on site mic by mic (feedback).
- **GAIN-02 Input levels (QSC).** A line input's maximum level is set to the source's published nominal level + 17 dB headroom. Sources with no published level keep the Core default (+21 dBu, cannot clip) and are flagged.
- **GAIN-04 Zone limiter (QSC).** One peak limiter at -3 dBFS is the last block before the speaker outputs. Sends are not limited.
- **MIC-04 Reference mixer (QSC).** When there is an AEC, its reference comes from a separate mixer carrying program and far-end audio only, never mics.
- **AUTO-01..04 Automixer (QSC + Matt).** Only in conferencing rooms (USB far end or codec) with 2+ mics: one gating automixer, Max NOM 3, Last Mic On, placed after the AEC.
- **GAIN-05 (QSC).** QSC prefers user level controls per source; the zone gain is kept as the room level and noted for the control programmer.
- **No per-channel processing (Matt).** This is a general conversion pipeline: no EQ, compressor or filter chains are added to channels.

## 5. Control, divisible rooms

- **R13 Control.** Script Access = All on every block and a control map (CSV) for the control programmer. The map lists every control with its type (Float, Integer, Boolean, String, Trigger), so the programmer knows to send a level, an index, a state, text or a pulse. No Q-SYS touch panel on the drawing = Crestron is assumed (notes for the Crestron programmer are in the report).
- **P47 Q-SYS touch screens.** A TSC screen on the drawing or in its schedule is added with a blank UCI 'ROOM CONTROL' of the right screen size, so it does not report a missing UCI. The pages are for the programmer: a drawing does not show them.
- **P46 Q-SYS cameras.** NC cameras are added to the inventory with their status on the Status page. The video route is not built.
- **Written requirements.** Programming notes on the sheet (mix-minus, high-pass filters, default mutes) are quoted word for word as a HIGH item, not interpreted.
- **Fire alarm mute.** A fire alarm connection is reported HIGH and not wired: the drawing does not say whether the contact opens or closes on alarm.
- **R14 Divisible rooms.** Partition / airwall text on the drawing adds a room combiner and a snapshot bank; wiring the partition sensors and saving the snapshots is left as an action. The bank is in Write Protect mode (Write Protect starts ON: turn it off to save each combine state, then back on) with a 1 s ramp time (our default; QSC gives no figure). Combine states are recalled with the Load pins, never Match.
- **R18 Status, monitoring and meters (QSC training; QSC's Conferencing Default Design).** Every design gets two extra pages; the main page is not changed and the extra pages connect by signal name only:
  - **Status page:** the status block of every device in the design (Core, Dante/AES67 blocks, NV, amps) into one Status Combiner, SYSTEM-STATUS, each input labelled with its device. SYSTEM-STATUS gives one OK / Compromised / Fault control, with the failing device's name, for a UCI, Crestron or QRC. The Core Status block is set to Verbose Mode (QSC support asks for its overrun and timeout counts).
  - **Dante subscriptions:** every Dante input channel the design uses is watched by a second combiner, DANTE-SUBSCRIPTIONS, which names the device that is not subscribed (the Dante block itself says OK when nothing is subscribed). It does not feed SYSTEM-STATUS: a combiner shows only its highest status number, so one unsubscribed input (Not Present = 3) hid a dead device (Fault = 2) on a Core Nano (2026-12-11). A UCI, Crestron or QRC reads both. Read `status`, not only `ok`: `ok` stays on for an unsubscribed input. Until every Ping has its IP address, Initializing (5) hides a Fault in SYSTEM-STATUS the same way. Subscribe the Core's inputs in the DANTE-RX block in Designer, not in Dante Controller: External Config/Control = No ignores changes made there.
  - **Third-party networked devices on the drawing** (displays, projectors, switchers, video endpoints, control processors; not computers, not Q-SYS devices, not Dante/AES67 audio devices, which their own blocks already report): a Ping block and a Monitoring Proxy each (name, manufacturer, model, type from the drawing), so their health shows in Core Manager, Q-SYS Reflect and SYSTEM-STATUS. The IP address is an action (drawings do not give it). Monitoring proxies count as Core peripherals.
  - **Meters page:** an RMS meter for every input and output channel, one meter block per device. Meters only read; they show signal on a running Core (Emulate passes no audio) and let the troubleshooter read levels over QRC.
  - E-mail on fault is not built (drawings never give the mail server); it is listed as an action.

## 5a. Teaching it a company's drawings

- **R17 Drawing styles (Matt).** Every firm draws its own way (ANSI/AVIXA D401.01:2023 sets which documents a project needs, not a drawing format or naming scheme), so a firm's own rules can be kept in a *drawing style* and applied to the reading before step 2. A style learns from:
  - **past jobs** (a drawing + the finished .qsys built from it): the name the firm gives its Core and other Q-SYS devices (used after 1 job); which Core channel each drawn Core port really used (used once 2 past jobs agree, because a channel move can belong to one job only);
  - **the fix sheet** the user fills in from the *What I Read* report: a device's make and model, devices to ignore, a Core port's real channel (company rules, used on every later drawing, at once), and what an open wire end really connects to (kept for that one drawing, used whenever it is run again).
  Every change a style makes is listed in the Decisions report. A style never invents a device or a wire that is not on the drawing or in the user's fixes.

## 6. Checks run on every design

0. **Design not empty** - a design with no blocks or no drawn wires fails (a drawing read wrongly can otherwise pass every other check).
1. **Designer load** - the file is opened with Q-SYS Designer's own code.
2. **Structural rules** learned from Designer-saved files.
3. **Duplicate IDs.**
4. **Wiring audit** - every connection, direction and domain.
5. **AEC rules** - nothing before the AEC (QSC's own Conferencing Default Design puts the HPF/PEQ after the AEC), reference and conference paths, and (R16) no processing on the far-end-to-speaker path after the point where the reference is taken (the reference must carry what the speakers play). Tested against QSC's Level One Telephony sample design: it flags exactly the examples QSC marks WRONG and none marked CORRECT. Older designs (acoustic_echo_canceler_1, Designer 5-9) and processing inside containers are checked too.
6. **QSC checks** - Core and Dante names (Core <= 31 characters with Dante, hostname characters), Dante sizes and totals vs the Core, license tier needed, QoS preset, AEC channels, USB bridges, peripherals (monitoring proxies included), network audio channels AND streams per direction vs the Core model (Help Core Specifications table), audio-player tracks vs the Core (more needs an MTP license), and control wires (an on/off control wired into a gain/level gives 0/1 dB, not mute).
7. **Live** - the design is run in Designer Emulate and read back (names, gains, crosspoints, phantom, preamp, limiter, automixer, input levels, flex channel direction, the system status inputs, the meters, divisible-room write protect and ramp).

Report-only items (QSC): run Check Design before deploying (it is the final capacity check); Designer and Core firmware must be the same release; Software Dante license by total channel count (tiers do not stack); Crestron module timing, Crestron user / PIN, QRC is unencrypted.

Report-only items from the QSC training (every design, or when the item is in it):
- **Names:** the Core name and model, and every peripheral name, must match the real hardware (a wrong Core name hangs Deploy on "Discovering Core"; a wrong peripheral shows "Missing").
- **QoS table** for the network admin: Q-LAN preset PTP 46 / audio 34 / video 26, Audinate preset PTP 56 / audio 46 / video 26.
- **Third-party Dante/AES67 devices:** keep the Core as PTP grandmaster (Design Properties PTP Priority 1 <= 127, Preferred Master off in Dante Controller).
- **Licenses to buy:** how to install them (one EID per purchase, each license on one Core; online with the EID, or offline with the Core Locking ID and the lservrc file).
- **Audio players:** the audio files live on the Core, not in the design; upload them in Core Manager.
- **IGMP:** with 100 Mb/s devices (TSC-7), NV video, or more than 5 AES67 streams, the network needs IGMP snooping and exactly one IGMP querier (NV-32-H multicast also needs fast-leave).
- **Core LAN B** (read from the drawing): a Q-SYS peripheral on LAN B = invalid topology (HIGH); LAN A and LAN B to the same switch = not redundancy; LAN B to the building/corporate network = turn off PTP (Q-SYS Audio Enabled Peripherals) on LAN B.
- **Codec REINF output** drawn into a Q-SYS input = HIGH (echo); Q-SYS takes the codec's far-end (receive) output only.
- **Cinema drawings** (DCIO, DataPort DCA, LFE/surrounds, Atmos processors): not supported yet. The cinema part is reported HIGH with QSC's cinema rules, never guessed.
- **Network bandwidth:** audio bandwidth at the Core port per direction = 1.77 x streams + 1.54 x channels Mb/s (Help), doubled with LAN A + B redundancy; NV video is extra.
- **Network checklist** for the IT team (QSC Network QuickStarts): gigabit non-blocking switches, QoS strict priority, IGMP snooping with one querier, LLDP on, no jumbo frames / spanning tree on device ports / traffic shaping / Energy Efficient Ethernet / media converters, at most 3 hops to the Core, one gateway, no overlapping subnets, LAN A = Q-LAN, PoE++ for NV.
- **Q-SYS softphones:** turn off "Q-SYS Audio Enabled Peripherals" (PTP) on LAN B when LAN B is the phone network; Cisco CUCM device type (1 = Basic, several = Advanced, more than 8 = SIP trunk).

## 7. Device-specific QSC rules

Rules for amplifiers (MPA-Q, CX-Q, SPA-Qf), video (NV / NVM), paging, redundant Cores and older I/O cards are added when that device first appears on a drawing.

**QSC training rules adopted 2026-12-09 (Group D), built:**
- **P42 QSC loudspeakers.** A speaker zone whose speaker (from the drawing or its equipment schedule) is a QSC model Designer knows gets QSC's loudspeaker block with the factory voicing, limiter and protection filters. On a CX-Q / Q-SYS network amp the block sits on the amp output (the amp runs the voicing). On a Core output it uses Inline Processing (the Core runs the voicing). Speaker Mode (Low-Z / 70 V / 100 V) is an action. QSC line arrays are listed, not built (the box count and splay are not on drawings). Non-QSC speakers get no invented voicing (action).
- **P27 Limiting.** (a) Zones protected by a QSC loudspeaker block on a network amp are left out of LIM-ZONES (no double limiting). (b) A Core line output drawn into a MIC input (not MIC/LINE) is flagged HIGH.
- **P37 Video program audio.** With an NV carrying program audio to the room speakers: the display's own speakers must be off, and an NV used as an encoder should be "1080p60 max - No Hot Plug Events" unless 4K is called for. Neither control exists in the generated design today (NV built as a local switcher, no display block), so both are actions.
- **P57 / P16 PC soft codec.** A USB far end gets the Core's HID Conferencing block (call ring / mute / accept for the UCI). When the drawing names Zoom, the USB bridge's Zoom Compatibility is turned on (Help: required for HID control of Zoom / Google Meet).
- **P43 More than one Core.** A label sending audio to or from another Core (another model, or another number) is a HIGH report: inter-Core audio is not built.
- **P23 / P53 RoomSuite.** A RoomSuite Modular room (RMP-100 / QIO-VEN4, no Core) stops with "No Q-SYS Core": RoomSuite is set up in RoomSuite Manager / Reflect, not Designer. The stop message checks the drawn counts against RoomSuite's limits.
- **P25 Paging.** A page station on the drawing adds a PA Router (stations x zones) and a Priority Ducker last in each zone path (pages duck program); PS-TSCG3 page stations are built and wired, and get a UCI 'PAGE STATION' (one empty 'Paging' page) so they do not report 'Fault - No UCI assigned'; building the paging screen on it is an action. Page and message gains start at 0 dB (Designer's default is -12 dB). Each page ducker holds 1 s and releases over 3 s (QSC trainer values; Designer's default 100 ms / 100 ms), so program does not pump between words. Pages feed the AEC reference mix. Zone names, priorities and station access are actions.
- **P56a Room combiner walls.** Each wall's config lists the two rooms it separates. Drawings do not give room adjacency, so rooms are assumed in a row (wall k = rooms k and k+1); the report says to fix it if not.
- **P26 Sennheiser TCC2 / TeamConnect Ceiling.** A Dante mic with Q-SYS AEC like every other mic (the mic's own echo cancel is turned off on site). Which TCC output to subscribe is unverified.
- **Report only:** Attero Axon C1 (P24), NVM-30x (P38), Seervision (P45), automatic camera switching / ACPR (P46), VisionSuite VSA-100 (P48), Dolby Atmos / cinema (Level Two note).

## 8. The job folder

Each run makes a folder named after the job: **Source Drawings** (copies of the drawings used), **Q-SYS Design** (the design file(s) and control map, or change lists for existing Cores), **Reports** (Issues = drawing errors, conflicts, action items, failed checks; Decisions = every decision and its rule; What I Read = the drawing marked up, green = read, orange = read but not recognised, red = not read, numbered; Fix Sheet = the same numbers, for the user's fixes (R17); this Rules document; QSC Best Practice Reference = the QSC rules with sources).

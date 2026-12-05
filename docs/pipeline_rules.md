# CADtoQsys: the rules behind every decision

Every choice the pipeline makes is logged in the job's **Decisions** document with the rule ID below. This document says what each rule does and why. The pipeline reads the drawing, lists what is wrong with it, and resolves every question by these rules: no engineer signs off, and a drawing error never stops the run.

Sources: rules marked **Matt** are project policy; rules marked **QSC** come from Q-SYS documentation (Q-SYS Help 10.5.2, QSC support articles, training and manuals; each QSC rule with its exact source is in **QSC Best Practice Reference.pdf** in this folder).

## 1. Reading the drawing

- **R1 Direction comes from the device.** A mic, computer, receiver or decoder output is a source (Core input). A speaker, amplifier, recorder or encoder input is fed by the Core (Core output). A FLEX port takes the direction of what is on it: mic or computer = input, speaker or amp = output. Labels starting TO / FROM also give direction.
- **R2 Core model.** The rack elevation and port labels outrank the title box (title boxes are often a reused symbol).
- **R3 Port mapping.** FLEX n becomes dedicated input n or dedicated output n on the real Core; Flex channels are used only when dedicated channels run out. Ports drawn plainly (IN 3, INPUT 3, MIC 3 / OUT 3, OUTPUT 3) are the same dedicated rows when the Core has them; on a Core with only Flex channels (Core 8 Flex) they are Flex channels.
- **R3 Cores with no local audio (QSC Help).** Core X10 / X20r / X50r / 610 / Nano have no analog inputs or outputs, and Core 510i / 510c have audio only on I/O cards. An audio connection drawn on such a Core's own ports cannot be built: it is left unconnected and flagged HIGH.
- **R3 I/O cards.** Cards drawn in a card-frame Core (CIML4, CIML4-HP, COL4, CDN64, CAES4) are put in slots A, B, C... in the order drawn, top to bottom, because drawings list the cards but not their slot letters. The card channels are not wired: a drawing's card rows do not trace reliably to single channels, so wiring them is an action item.
- **R9 Drawing errors never stop the run.** Each one is handled by a rule and listed in the Issues document.
- **R9 Any drafting style.** A drawing made with a device block library is read block by block. Any other drawing, CAD or PDF, is read by its geometry: device names, port labels and the lines between them. A Core table that reaches no device is not trusted; the drawing is then read by geometry instead.
- **R9 Equipment schedule.** When a drawing names a device only by item number (4-11, 4-61...), make and model come from the equipment schedule in the same document set, page cited. Each one is listed in the Decisions document as a warning.
- **R11 Existing gear.** A Core marked NEW gets a new design. A Core marked EXISTING, or unmarked on an upgrade drawing, gets no new design: it gets a change list for its existing design file.
- **Built from the drawing only (Matt).** Devices, ports and wiring come only from the drawing / master list. Nothing is invented; anything missing is reported.

## 2. Audio and network

- **R4 Network audio = Dante (Matt)** unless the drawing lists AES67 for that device. All Dante devices share one Software Dante receive block and one transmit block. Channel counts per device come from the device catalog.
- **NA-02 Dante block size (QSC).** Software Dante blocks are 8, 16 or 32 channels (the sizes the Q-SYS Help documents); the smallest is 8.
- **DP-01 QoS (QSC).** When the design has Dante, Design Properties QoS Preset = Audinate (PTP 56 / audio 46 / video 26). Set it back to Q-LAN only if the site uses a Q-SYS NS Series switch.
- **R15 Mics (Matt).** A mic on the network switch (RJ45 / PoE) is Dante. A mic drawn into a Core input is analog and uses the Core's mic preamp, after checking that input has a preamp and phantom power; if the Core can't take it, it is not wired and flagged.
- **R15a Preamp start (Matt).** Analog mic preamps start at 0 dB. The report gives the gain the mic is expected to need (from its sensitivity) for setting on site.
- **R10 Phantom power.** Condenser mics on Core inputs get phantom power.
- **R16 AV endpoints.** A Q-SYS NV-32-H carrying HDMI sources feeds its audio into the program path.
- **Q-SYS peripherals not built yet.** QIO expanders (QIO-ML4i, L4o, S4, LVR4, GP8x8...) and the CDN64 Dante bridge are listed HIGH, to be added in Designer: this tool cannot yet create their audio blocks.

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

- **R13 Control.** Script Access = All on every block and a control map (CSV) for the control programmer. No Q-SYS touch panel on the drawing = Crestron is assumed (notes for the Crestron programmer are in the report).
- **R14 Divisible rooms.** Partition / airwall text on the drawing adds a room combiner and a snapshot bank; wiring the partition sensors and saving the snapshots is left as an action.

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
5. **AEC rules** - nothing before the AEC, reference and conference paths.
6. **QSC checks** - Core and Dante names (Core <= 31 characters with Dante, hostname characters), Dante sizes and totals vs the Core, license tier needed, QoS preset, AEC channels, USB bridges, peripherals and network channels vs the Core model.
7. **Live** - the design is run in Designer Emulate and read back (names, gains, crosspoints, phantom, preamp, limiter, automixer, input levels).

Report-only items (QSC): run Check Design before deploying (it is the final capacity check); Designer and Core firmware must be the same release; Software Dante license by total channel count (tiers do not stack); Crestron module timing, Crestron user / PIN, QRC is unencrypted.

## 7. Device-specific QSC rules

Rules for amplifiers (MPA-Q, CX-Q, SPA-Qf), video (NV / NVM), paging, NM-T1 mics, redundant Cores and older I/O cards are added when that device first appears on a drawing.

## 8. The job folder

Each run makes a folder named after the job: **Source Drawings** (copies of the drawings used), **Q-SYS Design** (the design file(s) and control map, or change lists for existing Cores), **Reports** (Issues = drawing errors, conflicts, action items, failed checks; Decisions = every decision and its rule; What I Read = the drawing marked up, green = read, orange = read but not recognised, red = not read, numbered; Fix Sheet = the same numbers, for the user's fixes (R17); this Rules document; QSC Best Practice Reference = the QSC rules with sources).

# How CADtoQsys works

Technical reference for anyone who reads, maintains or extends the code. For running the program, see the
[User Guide](USER_GUIDE.md). Every rule the program follows is in [pipeline_rules.md](pipeline_rules.md), and the QSC rules it
checks, with their sources, are in [qsys_best_practice_rules.md](qsys_best_practice_rules.md).

The source code is not published on GitHub. The `tools/` file names and `python tools/...` commands on this page refer to
the source and are here to explain how the program works inside.

**Contents**

1. [Design principles](#1-design-principles)
2. [The pipeline, step by step](#2-the-pipeline-step-by-step)
3. [The three drawing readers](#3-the-three-drawing-readers)
4. [The working files](#4-the-working-files)
5. [The device catalog](#5-the-device-catalog)
6. [Building the .qsys](#6-building-the-qsys)
7. [The checks](#7-the-checks)
8. [Reports](#8-reports)
9. [Drawing styles (rule R17)](#9-drawing-styles-rule-r17)
10. [The window and the exe](#10-the-window-and-the-exe)
11. [Every file in tools/](#11-every-file-in-tools)
12. [Extending it](#12-extending-it)
13. [Testing a change](#13-testing-a-change)

---

## 1. Design principles

- **Nothing is invented.** A device or a wire is in the design only if it is on the drawing or in the user's fixes. What the
  drawing leaves open is reported, not guessed. ([pipeline_rules.md](pipeline_rules.md) section 1.)
- **Rules, not sign-off.** Each ambiguity is settled by a numbered rule (R1, R2...), and every decision is written to the
  Decisions report with its rule. The pipeline never stops to ask.
- **Designer's own code builds the file.** The `.qsys` is made by loading Q-SYS Designer 10.5's .NET assemblies (pythonnet)
  and calling its own inventory and schematic code. The file format is never written by hand.
- **Prove it, then ship it.** Every design goes through eight checks, the last of which runs it in Designer Emulate and reads
  it back over QRC.
- **Every step is its own process.** `pipeline.py` runs each step as a subprocess. A crash in one step is reported and does not
  take the others down, and each step can be run on its own for debugging.

## 2. The pipeline, step by step

`tools/pipeline.py <drawing> <work_dir> [options]`

| Step | Tool | In -> out |
|---|---|---|
| preflight | `pipeline.py` | ODA File Converter (for `.dwg`) and Designer found, or a clear error before anything runs |
| 1 review | `dwg_review.py` (DWG/DXF), `pdf_trace.py` (PDF) | drawing -> `review.json` (findings) + `trace.json` (devices, wires) |
| 1 fallback | `geo_trace.py` | used when the reader above finds no device blocks / Core tables |
| 1b style | `style_profile.py apply` | only with `--style`: the company's rules applied to `trace.json` |
| 2 resolve | `resolve.py` | `trace.json` + `review.json` -> `plan.json` + `decisions.json` |
| 3 generate | `generate_native.py` | `plan.json` -> `<job>_generated.qsys` + `.controls.csv` |
| 4 checks | see section 7 | 8 checks -> `validation.json` |
| 5 report | `decision_report.py` | Decisions PDF |
| 6 deliver | `pipeline.py deliver()` | job folder: Source Drawings / Q-SYS Design / Reports, Issues PDF (`issues_report.py`), What I Read PDF + Fix Sheet (`read_report.py`), rules PDFs (`rules_doc.py`) |

A PDF with several Cores is split into one pipeline per Core (`pipeline/core1`, `core2`...). Each runs steps 2 to 5, and the
job folder collects them all.

All paths are made absolute right after the arguments are parsed. The exe extracts to a temp folder, so a relative path would
otherwise land there.

## 3. The three drawing readers

| Reader | Reads | How |
|---|---|---|
| `dwg_trace.py` | DWG/DXF drawn with the block library | block names: `Device_TitleBox`, `Device_Connector`, `AV WIRE_TAG`. Exact, but only for that library |
| `pdf_trace.py` | PDF sets whose Core I/O is drawn as tables | table rows -> Core port + far end |
| `geo_trace.py` | any drawing style (PDF or DWG/DXF) | **geometry**: wire segments, the text each wire end points at, the box around each device |

`geo_trace.py` is the general reader. In outline:

1. **Geometry in.** A PDF page (`pdfdoc.py`: pdfminer.six lines + text, PDFium words), or CAD entities (ezdxf), is turned into one *reading frame*:
   segments plus text boxes, rotated so the text runs left to right. `geo.inv` maps the frame back to the page or model space.
2. **Wires.** Segments are joined into nets. Dashed wires, jumps, bridges, crossings and patch-panel tick columns are handled
   by dedicated tests. Revision clouds and dashed outlines are recognised and dropped.
3. **Ends.** Each free wire end on a horizontal run looks for the text it points at (`label_at`). That text is a *port* if it
   sits in a device's box, a *label* (off-sheet note, destination) if not, or a *callout* bubble.
4. **Devices.** Names (`is_name`: tags, makers, Core models, device words) own the boxes around them. A device is kept if it
   owns a wired port, or is a Core or a known make.
5. **Out.** `connections` (nets with 2+ ends), `open_ends` (a port whose wire reaches nothing), and `positions` (where every
   device and end sits, in page/model coordinates) for the What I Read report.

Equipment schedules (a table of tag / make / model on the sheet) are read too, so a drawing that names devices only by tag still
gets makes and models.

## 4. The working files

In `<work_dir>/pipeline/`:

| File | Written by | Holds |
|---|---|---|
| `review.json` | step 1 | `drawing`, `region`, `findings[]` (id, severity high/medium/low, check, what, evidence) |
| `trace.json` | step 1 (+1b) | `devices[]` (key, make, model, ports), `connections[]` (`ends`: `['port', device, port]` or `['label', text, '']`), `open_ends[]`, `positions` (geo reader only), `renamed_core_ports` (style) |
| `trace.raw.json` | step 1b | the trace before the style changed it |
| `plan.json` | step 2 | `core`, `inputs`, `outputs`, `mics`, `aec`, `aec_groups`, `zones`, `program`, `far_end`, `network_rx/tx`, `av_sources`, `qlan_amps`... everything generate needs |
| `decisions.json/.md/.html` | step 2/5 | every decision: id, severity, rule, what the drawing said, what was done |
| `generate.json` | step 3 | what was built (blocks, wires) |
| `validation.json` | step 4 | each check, PASS/FAIL, detail |
| `qsc_checks.json` | step 4 | the QSC rules results |

`<work_dir>/output/` holds the `.qsys`, its control map and the Decisions PDF before they are copied to the job folder.

## 5. The device catalog

`data/device_catalog.json` is the program's knowledge of equipment:

- `cores`: every Core model, with its onboard inputs / outputs / flex channels, USB bridge, card slots, Dante capacity and the
  source in the Q-SYS Help (`basis`).
- `devices`: one entry per device family. `match` is a regex on "MAKE MODEL". Fields: `kind`, `role` (source / sink /
  both / network_only), `network`, `transport` (Dante, AES67, Q-LAN), `channels_in`, and for Q-SYS devices `qsys_device`
  (the Designer inventory type) plus `qsys_models` (catalog model -> Designer enum).
- `line_levels`: nominal levels used for gain notes.

A device the catalog does not match is still read and drawn in the report (orange), but is not built.

## 6. Building the .qsys

`generate_native.py` boots Designer's assemblies (`qsysnative._boot`), opens `data/templates/Design template 10.5.1.qsys`, and:

1. sets the Core model (and card slots on 510i / 510c),
2. adds inventory devices (Software Dante, AES67 receivers, CX-Q amplifiers, NV-32-H),
3. adds schematic blocks: Core I/O, AEC, mixers, automixer, zone gains, amplifier outputs,
4. wires them and sets names, Script Access and starting values (unity gain, unmuted; preamps 0 dB),
5. saves through Designer's own serializer.

`nrbf.py`, `qsysmodel.py` and `qsyscheck.py` read `.qsys` files (MS-NRBF) without Designer, for the checks and for training.

## 7. The checks

| # | Check | Tool |
|---|---|---|
| 0 | Design not empty | `pipeline.py` (blocks and drawn wires exist) |
| 1 | Designer load | `bfload.py`: deserialize with the real BinaryFormatter + Designer's types |
| 2 | Structural invariants | `invariants.py` against `data/invariant-rules.json` (learned from Designer-saved files) |
| 3 | Duplicate ids | `dupids.py` |
| 4 | Wiring audit | `netcheck.py`: every wire and tag net, direction, domain |
| 5 | AEC rules | `qsysgen.py check` / `qsyscheck.py` |
| 6 | QSC rules | `qsc_checks.py` |
| 7 | Live Emulate | `designer_live.py` opens Designer, starts Emulate with UI Automation (no focus stealing), then `emulate_check.py` reads it back over QRC |

## 8. Reports

| Report | Tool | For |
|---|---|---|
| What I Read + Fix Sheet | `read_report.py` | what was read (green), not recognised (orange), not read (red), numbered |
| Issues | `issues_report.py` | everything someone has to deal with |
| Decisions | `decision_report.py` | every decision and its rule |
| Pipeline Rules / QSC reference | `rules_doc.py` | the rules, as PDFs |

`brand.py` puts the banner and footer on every PDF. The HTML reports are printed to PDF with Microsoft Edge (headless); the What
I Read report is drawn directly onto the source PDF pages (or onto a render of the DWG model space via
matplotlib + ezdxf).

**What I Read** marks come from `trace.json` `positions`: each item's rectangle (the text it read) and point (the wire end).
Items are numbered in the order: devices, Core ports, open wire ends, unread names, per pipeline dir. The fix sheet is written
from the same list, so the numbers always match.

## 9. Drawing styles (rule R17)

`tools/style_profile.py`. A style is a JSON file in `%LOCALAPPDATA%\CADtoQsys\styles\<name>.json`:

```json
{
  "name": "Smith Engineering",
  "devices":    [{"match": "^DSP$", "make": "Q-SYS", "model": "CORE 110F", "why": "...", "evidence": 1, "sources": ["..."]}],
  "ports":      [{"match": "^FLEX 3$", "scope": "core", "port": "MIC/LINE 7", "evidence": 2, "...": "..."}],
  "ignore":     [{"match": "^BT-2\\b", "evidence": 1000}],
  "wire_fixes": {"<drawing id>": [{"from": ["DSP-1", "FLEX-4"], "to": "MIC-4 / OUT", "ignore": false}]}
}
```

- `evidence` counts the past jobs that agree. A user correction counts 1000 (`CONFIRMED`). Device names are used at 1, channel
  moves at 2 (`NAMES_AFTER`, `CHANNELS_AFTER`).
- **train** (`train <style> --pair drawing finished.qsys [pages=] [region=]`): runs the pipeline without live/deliver into a
  training folder, reads the finished design (`finished()`: Core model, wired channels, CX-Q amplifiers), and compares.
- **learn-corrections** (`learn-corrections <style> <fix_sheet.csv> [job_dir]`): reads the fix sheet columns. `job_dir`
  identifies the drawing for its wire fixes (`drawing_id`: the source file name, normalised).
- **apply** (`apply <style> <pipeline_dir>`, run by `pipeline.py --style`): backs up `trace.raw.json`, then applies ignores,
  device renames, wire fixes and Core port moves, and adds a `style-profile` finding that becomes an R9 decision listing every
  change.

## 10. The window and the exe

- `CADtoQsys.py` is the launcher. With no arguments it opens the window (`gui.py`). Given `tools\x.py args` it runs that tool.
  Anything else runs `pipeline.py`. In the exe every step's subprocess is the exe itself running a tool script.
- `gui.py` (tkinter) starts the pipeline as a subprocess and follows its `== n step` and `.. ` progress lines. Step times are
  learned in `%LOCALAPPDATA%\CADtoQsys\timings.json` for the estimate. **Teach from past jobs** (`teach.py PastJobsWindow`, pairs
  found by `find_pairs`) runs `style_profile.py train`; **Review & fix** (`teach.py ReviewWindow`) gets its items from
  `read_report.py --items-json` (audio items ranked first), writes the answers as a fix sheet CSV in the work folder, runs
  `learn-corrections` and then the job again with `--style`. The default style is `My company`; `--style` is passed only
  once its file exists.
- `CADtoQsys-onefile.spec` builds `dist\CADtoQsys.exe` with PyInstaller, and `build.bat` builds the console version.

## 11. Every file in tools/

| File | Purpose |
|---|---|
| `pipeline.py` | the one command: all steps, checks, job folder |
| `dwg_review.py` | step 1 for DWG/DXF: findings + trace (reader, geo fallback) |
| `dwg_trace.py` | block-library reader (spatial grid for speed) |
| `dxf_extract.py` | per-room device schedule from a DXF (older stage) |
| `pdf_trace.py` | PDF Core-table reader |
| `geo_trace.py` | style-independent geometry reader |
| `oda.py` | finds the ODA File Converter in Program Files |
| `style_profile.py` | drawing styles: train / corrections / learn-corrections / apply / show |
| `resolve.py` | step 2: rules -> plan + decisions |
| `generate_native.py` | step 3: build the `.qsys` with Designer's code |
| `qsysnative.py` | Designer assembly boot + add any inventory device |
| `qsysedit.py`, `qsysgen.py`, `qplug_gen.py` | older generators / CLI (template patching, plugin generation) |
| `nrbf.py`, `qsysmodel.py`, `qsyscheck.py` | read `.qsys` files without Designer |
| `bfload.py`, `invariants.py`, `dupids.py`, `netcheck.py`, `tagnets.py`, `qsc_checks.py` | checks |
| `designer_live.py`, `designer_emulate.ps1`, `emulate_check.py` | live Emulate check |
| `qrc_read.py`, `qrc_controls.py`, `qrc_wait.py` | read-only QRC tools for running designs |
| `decision_report.py`, `issues_report.py`, `read_report.py`, `rules_doc.py`, `brand.py` | reports |

## 12. Extending it

**A new device family.** Add an entry to `data/device_catalog.json` `devices`: `match` regex, `kind`, `role`, transport,
channels, and a `basis` naming the QSC document it came from. If it is a Q-SYS device to be built, add `qsys_device` and
`qsys_models`. Get the Designer enum by reflection (boot `qsysnative`, then `Enum.GetNames` on the inventory model type). Then
handle it in `resolve.py` (plan) and `generate_native.py` (blocks + wires).

**A new rule.** Write it in `docs/pipeline_rules.md` first, with the next free R number. Implement it in `resolve.py`, where
every decision it makes goes through the decisions list with that rule id.

**A new drawing style that geo_trace misreads.** Run `python tools/geo_trace.py <drawing> <out> --png` to get overlay PNGs
(wires coloured by net, device names blue, used labels green), find which test is wrong, fix it, then run the regression set
(section 13). Prefer teaching a company style (section 9) when the difference is naming, not geometry.

**Another DSP platform.** Steps 1 and 1b (reading) and the What I Read / fix-sheet flow do not depend on Q-SYS. The Q-SYS parts
are `resolve.py` (Core channel model), `generate_native.py` / `qsysnative.py` (file writing), the catalog `cores`, and checks
1 to 7.

## 13. Testing a change

- Run every drawing in the regression set. The connection list must be unchanged unless the change meant to change it, and all
  eight checks must pass, including live.
- Rebuild the exe and run one job through the exe itself. The exe has its own path behaviour (temp extraction folder).
- `tools/make_public.py` regenerates the public repo from the master copy and refuses to write if any client name or private
  detail would leak.

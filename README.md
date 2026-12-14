# CADtoQsys

**Turns an AV system drawing into a working Q-SYS Designer design.** Give it the signal-flow drawing for a job (`.dwg`,
`.dxf`, or a PDF bid set) and it builds the `.qsys` design file, checks it eight ways (including running it in Designer's
Emulate mode), and makes a job folder with the design and reports on what it read, what it decided, and what is left for
you to do.

Windows 11. Runs on your PC: nothing is uploaded, and nothing is ever sent to a real Core.

## [⬇ Download the Windows 11 app: CADtoQsys.exe](https://github.com/MatthewRyanWeber/CADtoQsys/raw/main/Windows11/CADtoQsys.exe)

## Quick start (first time)

1. **Install Q-SYS Designer 10.5** from QSC (qsys.com), if it is not on your PC yet. CADtoQsys uses Designer's own code to
   build and check the design.
2. **Install ODA File Converter** (free, **[download](https://www.opendesign.com/guestfiles/oda_file_converter)**) to its
   default folder. Only `.dwg` drawings need it.
3. **Download `CADtoQsys.exe`** (link above) and double-click it. There is nothing to install or unzip. If Windows says
   *"Windows protected your PC"*, click **More info**, then **Run anyway** (the exe is not code-signed).
4. **Source drawing**: press **Browse...** and pick your drawing. **Destination folder**: where the job folder should go.
   Leave everything else as it is.
5. Press **Run**. A job usually takes 45 seconds to 2 minutes. A very large set takes longer (the 212-page set in the
   video below took about 8 minutes).
6. When it says **Done**, press **Open job folder**, open **Reports**, and read **Summary.pdf** first.

To see every screen first, look through **[Every screen, step by step](docs/SCREENSHOTS.md)**. Then read the **[User Guide](docs/USER_GUIDE.md)**: it explains every box in the window, every report and every check, and
what to do when something goes wrong. New to some of the words? See [Words used in the guide](docs/USER_GUIDE.md#12-words-used-in-this-guide).

### Which drawings work

- A **signal-flow (line) diagram**: boxes for the devices, lines for the wires, labels on the ports. A floor plan or rack
  elevation on its own is not enough.
- The system on the drawing has a **Q-SYS Core**. If it cannot find one, it stops and says where to look.
- Any drafting style (see *Drawing styles it can read* below). On drawings from a company it has not seen before, expect to
  answer some items in **Review & fix** the first time; it remembers the answers for the next drawing.

### What is left for you

CADtoQsys builds only what is on the drawing, and it never adds a device or a wire that is not there. You still:

- set the gains on site (every input and gain starts at 0 dB);
- fill in the touch-screen pages (each TSC gets a blank UCI) and wire the pins of QIO control expanders;
- add a CDN64 in Designer, if the drawing has one;
- deal with every item in the **Issues** report (wire ends it could not follow, licenses, Core names);
- run **Check Design** in Q-SYS Designer before loading the design onto a real Core.

## Videos

- **[15-second sizzle](docs/videos/CADtoQsys-Sizzle-15s.mp4)**: the app in 15 seconds.
- **[Overview (2:46)](docs/videos/CADtoQsys-Overview.mp4)**: what the app does, from the drawing to the finished design: a run on a PDF bid set, the reports, and the design open in Q-SYS Designer.
- **[Training (3:31)](docs/videos/CADtoQsys-Training.mp4)**: from the drawing to the finished design: a run on a PDF bid set, Review & fix (naming a device, connecting a wire), Save & run again, What Changed, Teach from past jobs, and the design open in Q-SYS Designer.
- **[Start to finish, largest drawing (9:00)](docs/videos/CADtoQsys-Start-to-finish.mp4)**: one run, in real time, on a 212-page courthouse bid set with 6 Q-SYS Cores: no pages picked, every Core passes all 8 checks including the live Emulate check, then the reports and the design open in Q-SYS Designer.

## How it works

1. **Review**: reads the drawing (device title boxes, ports, every wire followed end to end) and lists what is wrong with it.
2. **Resolve**: turns the drawing into a plan by written rules (Core, I/O, Dante, mics, zones, far end, echo cancelling). Every choice is logged with its rule.
3. **Generate**: builds the `.qsys` with Q-SYS Designer's own program code (not a template).
4. **Check**: eight checks, including a check that the design is not empty, loading the file with Designer's loader and a live run in Designer's Emulate mode, read back to confirm it works as planned.
5. **Report**: Summary, What I Read, Issues and Decisions PDFs (and What Changed when a job runs again).
6. **Deliver**: a job folder (default: Desktop) with `Source Drawings`, `Q-SYS Design` and `Reports`. Reports includes the Pipeline Rules and the QSC Best Practice Reference.

The rules are in [`docs/pipeline_rules.md`](docs/pipeline_rules.md); the QSC rules they draw on, each with its source, are in
[`docs/qsys_best_practice_rules.md`](docs/qsys_best_practice_rules.md).

## Drawing styles it can read

- **Drawings made with the device block library** (title-box blocks, connector blocks, wire tags): read block by block,
  the most exact route.
- **Any other drafting style** (DWG, DXF or vector PDF): read by its geometry. The reader follows each wire to its ends and
  takes the port label each end points at. It assigns that port to the device whose box it is in, using the device tag
  inside, under or above the box. Devices drawn without a box are matched to the device name above them in the same column.
  It handles:
  - sheets plotted rotated 90 or 270 degrees
  - wires drawn as separate dashes and rounded bends
  - ports written in small cells, notched device outlines and inline marks such as PoE bubbles
  - sheet callout bubbles (for example N3 over TA702) that link wires between sheets
  - cables drawn on top of each other along one path (Vectorworks ConnectCAD), and drawings stored twice in one place
  - cable-tray, riser and patch columns that wires cross, dashed room outlines, and revision clouds (none of them are wires)
  - device titles written above the box (SPEAKERS, AUDIO AMP) with only a detail number inside
  - device outlines drawn with dash-dot lines, and wire stubs cut by them
  - ports in a cell beside a tall device box (the device is the box the cell touches), and the same port name in two
    columns of one device (kept apart as left / right)
  - devices named only by an item number (4-11): make and model are taken from the equipment schedule in the same
    PDF set, with the page cited

  All distances are measured against the drawing's own text height, so units and plot scale don't matter.
  On a PDF it picks the signal-flow sheets itself; `--pages` sets them by hand.
  This route is newer and less exact than the block route: check the Issues report, which lists every port whose wire
  could not be followed.

## Q-SYS equipment it builds

Cores 110f, 24f, 110c, 8 Flex, Nano, X10, X20r, X50r, 610, 510i and 510c; Software Dante and AES67 streams; CX-Q network
amplifiers (fed over Q-LAN, one zone per amplifier channel, 4 or 8 channels by model, and their own Mic/Line inputs); NV-32-H
program audio; I/O cards in 510i / 510c slots, each wired card channel connected; QIO audio expanders (L4o, ML4i, ML2x2, L24o,
ML24i, AES8x8, 24f, FLEX4A), each wired channel connected; QIO control expanders (GP8x8, S4, IR1x4, LVR4, TEL2) added with their
blocks on a Control page, pins left for you to wire; NC cameras; TSC touch screens, each with a blank UCI to fill in; NM-T1
table mics with their four beams. The CDN64 is listed in the Issues report for you to add in Designer. When a drawing set shows
several systems, each with its own Core, each Core gets its own design.

## A note on drawing styles

Every firm draws AV systems its own way: how devices and ports are labelled, how wires, connectors and off-sheet links are
drawn, and which program draws them (AutoCAD, Revit, Vectorworks ConnectCAD, D-Tools, Visio...). There is no single correct
style. The AVIXA documentation standard, ANSI/AVIXA D401.01:2023 *Documentation Requirements for Audiovisual Systems*, sets out
a framework for deciding which documents an AV project needs, who makes them and how their delivery is tracked. It does not
set a drawing format or naming scheme. So every firm's way of drawing is equally valid.

CADtoQsys does not learn from drawings by itself. Its reading rules were developed and tested on the drawings listed under
*Testing status*. On a style it has not seen it can miss part of the wiring. When that happens the **What I Read** report
shows it in red on the drawing, the **Issues** report lists every wire end it could not follow, and the **Design not empty**
check fails a design that came out empty. Check them before you use a design. To make it read your company's drawings
better, teach it (next section).

## Teaching it your company's drawings

Every job folder now has two extra files in **Reports**:

- **What I Read.pdf**: your drawing, marked up. **Green** = it read it. **Orange** = it read it but does not know what the
  device is. **Red** = it did not read it. Every orange and red item has a number.
- **Fix Sheet.csv**: the same numbered items, for Excel if you prefer it.

Press **Review & fix** after a run. It shows each item with a picture of that spot on the drawing; pick the right make and
model, Core channel or wire end from the lists, and answer only what is wrong. Answering one speaker can answer all of them
(SP-1 to SP-12). Press **Save & run again**: CADtoQsys remembers your answers and runs the drawing again by itself. Later
drawings get the same fixes automatically. One drawing style, **My company**, is ready to use; add another only for a second
drafting company.

Have old jobs? Press **Teach from past jobs**, pick the folder that holds them, and it pairs each drawing with its finished
`.qsys` by itself. It compares them and learns what your company calls its Core and other Q-SYS devices, and (after two jobs
agree) which Core channel each drawn port really used.

It only learns what you teach it, only into the drawing style you pick, and it never adds a device or wire that is not on the
drawing or in your fixes. Every change a style makes is listed in the Decisions report. Styles are kept in
`%LOCALAPPDATA%\CADtoQsys\styles\`, one file per company, so you can copy them to a colleague's PC.

Step by step, column by column: **[User Guide](docs/USER_GUIDE.md)**, section 6 and 7.

## Testing status

Tested on twelve real AV jobs: five private ones and seven public bid sets (18 test runs in all). Each job builds its
design, and all but one pass all eight checks, the last one running it in Designer's Emulate mode. The exception is a set with
three systems: the third has no audio feed drawn to its Core, so its design comes out empty and the check says so. On the ten sheets where every Core channel was also read
by eye, the channels match. That is still a small sample: drafting styles, symbols and equipment vary from company to company,
and more audio-related drawings are needed for testing (conferencing, divisible rooms, paging, larger multi-Core systems). **If you have AV drawings that could be used for testing, or questions,
please contact Matthew Weber through www.The-Projects.org or on LinkedIn.**

## Requirements (Windows)

| Needed for | Install |
|---|---|
| Building and loading the `.qsys` (steps 3-4) | **Q-SYS Designer 10.5** (its own code builds and checks the file). Found by itself; another folder can be picked in the window (**Q-SYS Designer folder**) or given with `--designer "<folder>"` |
| Reading `.dwg` files | **ODA File Converter** (free, [download](https://www.opendesign.com/guestfiles/oda_file_converter)). Install it to its default folder; CADtoQsys finds it there (no PATH change needed). `.dxf` and `.pdf` need nothing extra |
| PDF reports | **Microsoft Edge** (comes with Windows) |
| The live Emulate check | Q-SYS Designer (it is started automatically). To skip it, untick **Live Emulate check** in the window, or use `--no-live` |

Generated files are never sent to a real Core.

## Download and use (Windows 11 app)

Download **`CADtoQsys.exe`** from the [Windows11 folder](Windows11) or the [latest release](https://github.com/MatthewRyanWeber/CADtoQsys/releases/latest). It is one file:
nothing to install, nothing to unzip. Double-click it:

1. **Source drawing**: the `.dwg`, `.dxf` or `.pdf` drawing.
2. **Destination folder**: where the job folder is made.
3. **Job title** (optional). For a PDF bid set, **PDF pages** (optional) are the pages with the Core or the signal flow, e.g. `5,6`; leave it empty and it looks for them.
4. **Run**. The progress bar follows the pipeline steps and the status line shows what the current step is doing; a missing ODA File Converter or Designer is reported before anything runs; **Open job folder** opens the result.

**If it stops**, it says how to fix it: for example which pages of the PDF name a Q-SYS Core (and it fills in PDF pages for you), or that the equipment list gives a drawn tag such as AV-DSP-1 as a Core 110F, with the answer to give in **Review & fix**.

**Cancel, a crash or a closed window loses nothing.** Press Run again with the same drawing: each step it already finished is kept (the log says *kept from the last run*), as long as the drawing, the pages, the drawing style and the program are the same. A step whose input changed runs again, and so does every step after it. On the command line, `--fresh` runs everything again.

**Run a folder...** runs every drawing in a folder, unattended, each with its own job folder in the destination. `CADtoQsys batch.csv` in the destination lists each drawing with its result and, for one that stopped, how to fix it. Run the same folder again to redo only the drawings that did not finish.

When you press Run the window shows **Starting...** with an **estimated time**, then which of the 13 steps is running (12 without the live check), the elapsed time and about how long is left. Step 1 (reading the drawing) is estimated from the drawing's file size. The estimate improves with every finished run on your PC. If a step runs well past its estimate, the window says it is still working. In testing a job took 45 seconds to 2 minutes with the live Emulate check.

**[Every screen, step by step: 54 screenshots](docs/SCREENSHOTS.md)**: the window at each stage of a run, the job folder,
every report, the fix sheet in Excel, the design in Q-SYS Designer, Review & fix, Teach from past jobs, what it says when it
stops, Run a folder, and a 212-page set with six Cores.

![CADtoQsys window, filled in](docs/screenshots/app-02-filled-in.png)

![Finished run: every check PASS](docs/screenshots/app-08-done-all-pass.png)

The job folder it makes, with the design, the documents and the rules:

| Job folder | Q-SYS Design | Reports |
|---|---|---|
| ![](docs/screenshots/folder-1-job-folder.png) | ![](docs/screenshots/folder-2-qsys-design.png) | ![](docs/screenshots/folder-3-reports.png) |

| Summary | What I Read | Issues | Decisions |
|---|---|---|---|
| ![](docs/screenshots/report-1-summary.png) | ![](docs/screenshots/report-3-what-i-read-drawing.png) | ![](docs/screenshots/report-4-issues.png) | ![](docs/screenshots/report-5-decisions.png) |

Two more reports start with what needs action:
- **Summary** (one page): whether the design was built and passed its checks, the first ten things to deal with (failed checks, then the most urgent action items, then conflicts), and what each other report holds.
- **What Changed**: made when the same job runs again, for example after Review & fix or a new drawing revision. It lists only the devices, wires, Core channels and decisions that differ from the last run, and the answers that were applied.

The generated `.qsys` opened in Q-SYS Designer 10.5.2:

![Generated design in Q-SYS Designer](docs/screenshots/designer-1-page1.png)

Review & fix, the window for correcting what it read:

![Review & fix: a device answered](docs/screenshots/review-03-device-answered.png)

Screenshots are from CADtoQsys v1.2 on Windows 11 (2026-12-14), on public bid sets renamed by what they are.

## Command line (advanced)

You do not need this to use CADtoQsys: the window does everything. The same exe also runs from the command line (it then
shows no window and prints nothing; the results are in the job folder).

```
CADtoQsys.exe "C:\Drawings\Room 101.dwg" "C:\Work\Room101" --title "Room 101"
```

| Option | |
|---|---|
| `--title` | job name (job folder and report titles) |
| `--deliver-root` | where the job folder is made (default: Desktop) |
| `--core-name` | the real Core's name, if known |
| `--no-live` | skip the live Emulate check |
| `--region x0,y0,x1,y1` | only read this part of the drawing |
| `--pages 5,6` | PDF drawings: pages holding the Core tables, or the signal-flow sheets to read by geometry |
| `--extra file` | more files to copy into Source Drawings (equipment list, elevations) |
| `--style name` | read with a drawing style (a company's learned rules; see *Teaching it your company's drawings*) |
| `--fresh` | run every step again (by default the steps a cancelled or crashed run already finished are kept) |
| `--help` | all options |

`<work_dir>` keeps the working files (`pipeline\*.json`, `output\`, and `previous\`, the last run, for What Changed); the job folder holds the finished material.

A folder of drawings, unattended (run it again to pick up where it stopped):

```
CADtoQsys.exe tools\batch.py "C:\Drawings\Bid set" "C:\Jobs" --no-live [--style "My company"] [--pages 5,6]
```

## Documentation

- **[Every screen, step by step](docs/SCREENSHOTS.md)**: 54 screenshots of the app, the reports, Excel and Designer.
- **[User Guide](docs/USER_GUIDE.md)**: start here. Install, first run, the job folder, the What I Read report, the fix
  sheet, teaching it your drawings, what each check means, troubleshooting, and the words used.
- **[Training CADtoQsys on your drawings](docs/TRAINING.md)**: why it has to be trained, how training works, examples with
  pictures of the app and the fix sheet in Excel.
- **[How CADtoQsys works](docs/HOW_IT_WORKS.md)** (technical): the pipeline step by step, the drawing readers, the working files, the
  device catalog, how the `.qsys` is built, drawing styles, every file in `tools/`, and how to extend it.
- **[Pipeline rules](docs/pipeline_rules.md)**: every rule behind every decision (also in each job folder as a PDF).
- **[QSC best practice rules](docs/qsys_best_practice_rules.md)**: the QSC rules it checks, with sources.
- **[Guide and Validation (PDF)](docs/CADtoQsys%20Guide%20and%20Validation.pdf)**: the first write-up (v1.0, 2 December 2026),
  with the four drawings it was first validated on. Kept for the record; the User Guide above is current.

Style learning from the command line (training and teaching):

```
CADtoQsys.exe tools\style_profile.py train "Smith Engineering" --pair "old job.dwg" "old job.qsys"
CADtoQsys.exe tools\style_profile.py learn-corrections "Smith Engineering" "Job - Fix Sheet.csv" C:\Work\Job
CADtoQsys.exe tools\style_profile.py show "Smith Engineering"
```

## Other tools (advanced)

- `tools\qrc_read.py <core-ip>`: read status and every gain, mute and meter of a running design (read only).
- `tools\emulate_check.py <work_dir>\pipeline [host] [user] [password]`: check a running design against its plan (read only).
- `tools\read_report.py <out.pdf> <fix_sheet.csv> <work_dir>\pipeline`: make the What I Read report and fix sheet again.

Contact: Matthew Weber, www.The-Projects.org

# CADtoQsys

## [⬇ Download the Windows 11 app: CADtoQsys.exe](https://github.com/MatthewRyanWeber/CADtoQsys/raw/main/Windows11/CADtoQsys.exe)

It is in the **[Windows11](Windows11)** folder. One file: double-click it, pick the drawing and the destination folder, press Run.

## Before you run it: install these first

CADtoQsys will not run until these two programs are installed. It checks for both when you press **Run** and tells you which one is missing.

1. **Q-SYS Designer 10.5** (from QSC, qsys.com): install it to its default folder, `C:\Program Files\QSC\Q-SYS Designer 10.5`. CADtoQsys uses Designer's own code to build and check the `.qsys`.
2. **ODA File Converter** (free from the Open Design Alliance): **[download](https://www.opendesign.com/guestfiles/oda_file_converter)** and install it to its default folder (for example `C:\Program Files\ODA\ODAFileConverter 27.10.0`). It converts `.dwg` drawings so they can be read. You don't need to add it to PATH: CADtoQsys finds it in that folder. Only `.dwg` drawings need it; `.dxf` and `.pdf` drawings don't.

Turns an AV system drawing (DWG / DXF, or a PDF drawing set) into a finished **Q-SYS Designer** design file (`.qsys`),
checks it, and writes a job folder with the design and documents explaining every decision and every problem found.

1. **Review**: reads the drawing (device title boxes, ports, every wire followed end to end) and lists what is wrong with it.
2. **Resolve**: turns the drawing into a plan by written rules (Core, I/O, Dante, mics, zones, far end, echo cancelling). Every choice is logged with its rule.
3. **Generate**: builds the `.qsys` with Q-SYS Designer's own program code (not a template).
4. **Check**: eight checks, including a check that the design is not empty, loading the file with Designer's loader and a live run in Designer Emulate read back over QRC.
5. **Report**: Decisions and Issues PDFs.
6. **Deliver**: a job folder (default: Desktop) with `Source Drawings`, `Q-SYS Design` and `Reports`. Reports includes the Pipeline Rules and the QSC Best Practice Reference.

**Start here: [CADtoQsys Guide and Validation (PDF)](docs/CADtoQsys%20Guide%20and%20Validation.pdf)**: how the program and its
rules work, what goes in the job folder, and the four drawings it has been validated on, with pictures.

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
amplifiers (fed over Q-LAN, one zone per amplifier channel); NV-32-H program audio; I/O cards in 510i / 510c slots (slots set,
card channels left for you to wire). QIO expanders and the CDN64 are listed in the Issues report for you to add in Designer.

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

Tested against four real AV system drawings and one PDF drawing set. That is a small sample: drafting styles, symbols and
equipment vary from company to company, and more audio-related drawings are needed for testing (conferencing, divisible rooms,
paging, QSC amplifiers, larger multi-Core systems). **If you have AV drawings that could be used for testing, or questions,
please contact Matthew Weber through www.The-Projects.org or on LinkedIn.**

## Requirements (Windows)

| Needed for | Install |
|---|---|
| Building and loading the `.qsys` (steps 3-4) | **Q-SYS Designer 10.5** in `C:\Program Files\QSC\Q-SYS Designer 10.5` (its own code builds and checks the file) |
| Reading `.dwg` files | **ODA File Converter** (free, [download](https://www.opendesign.com/guestfiles/oda_file_converter)). Install it to its default folder; CADtoQsys finds it there (no PATH change needed). `.dxf` and `.pdf` need nothing extra |
| PDF reports | **Microsoft Edge** (comes with Windows) |
| The live Emulate check | Q-SYS Designer (it is started automatically). To skip it, untick **Live Emulate check** in the window, or use `--no-live` |

Generated files are never sent to a real Core.

## Download and use (Windows 11 app)

Download **`CADtoQsys.exe`** from the [Windows11 folder](Windows11) or the [latest release](https://github.com/MatthewRyanWeber/CADtoQsys/releases/latest). It is one file:
nothing to install, nothing to unzip. Double-click it:

1. **Source drawing**: the `.dwg`, `.dxf` or `.pdf` drawing.
2. **Destination folder**: where the job folder is made.
3. **Job title** (optional), then **Run**. The progress bar follows the pipeline steps and the status line shows what the current step is doing; a missing ODA File Converter or Designer is reported before anything runs; **Open job folder** opens the result.

When you press Run the window shows **Starting...** with an **estimated time**, then which of the 12 steps is running, the elapsed time and about how long is left. Step 1 (reading the drawing) is estimated from the drawing's file size. The estimate improves with every finished run on your PC. If a step runs well past its estimate, the window says it is still working. In testing a job took 45 seconds to 2 minutes with the live Emulate check.

![CADtoQsys window, filled in](docs/screenshots/1-app-filled-in.png)

![Finished run: all 7 checks PASS](docs/screenshots/2-app-done-7-of-7-pass.png)

The job folder it makes, with the design, the documents and the rules:

| Job folder | Q-SYS Design | Reports |
|---|---|---|
| ![](docs/screenshots/3-job-folder.png) | ![](docs/screenshots/4-qsys-design-folder.png) | ![](docs/screenshots/5-reports-folder.png) |

| Decisions report | Issues report |
|---|---|
| ![](docs/screenshots/6-decisions-pdf.png) | ![](docs/screenshots/7-issues-pdf.png) |

The generated `.qsys` opened in Q-SYS Designer 10.5.2:

![Generated design in Q-SYS Designer](docs/screenshots/8-qsys-in-designer.png)

Screenshots are from a test run of `CADtoQsys.exe` v1.1 on Windows 11 (2026-12-02) on a real AV drawing, renamed Job 1.

## Command line

The same exe also runs from the command line (it then shows no window and prints nothing; the results are in the job folder).
For console output use the one-folder build (`build.bat`) or run from source.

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
| `--help` | all options |

`<work_dir>` keeps the working files (`pipeline\*.json`, `output\`); the job folder holds the finished material.

## Documentation

- **[Training CADtoQsys on your drawings](docs/TRAINING.md)**: why it has to be trained, how training works, examples with
  pictures of the app and the fix sheet in Excel.
- **[User Guide](docs/USER_GUIDE.md)**: install, first run, the job folder, the What I Read report, the fix sheet, teaching it
  your drawings, what each check means, troubleshooting.
- **[How CADtoQsys works](docs/HOW_IT_WORKS.md)**: the pipeline step by step, the drawing readers, the working files, the
  device catalog, how the `.qsys` is built, drawing styles, every file in `tools/`, and how to extend it.
- **[Pipeline rules](docs/pipeline_rules.md)**: every rule behind every decision (also in each job folder as a PDF).
- **[QSC best practice rules](docs/qsys_best_practice_rules.md)**: the QSC rules it checks, with sources.

Style learning from the command line (training and teaching):

```
CADtoQsys.exe tools\style_profile.py train "Smith Engineering" --pair "old job.dwg" "old job.qsys"
CADtoQsys.exe tools\style_profile.py learn-corrections "Smith Engineering" "Job - Fix Sheet.csv" C:\Work\Job
CADtoQsys.exe tools\style_profile.py show "Smith Engineering"
```

## Other tools

- `tools\qrc_read.py <core-ip>`: read status and every gain, mute and meter of a running design (read only).
- `tools\emulate_check.py <work_dir>\pipeline [host] [user] [password]`: check a running design against its plan (read only).
- `tools\read_report.py <out.pdf> <fix_sheet.csv> <work_dir>\pipeline`: make the What I Read report and fix sheet again.

Contact: Matthew Weber, www.The-Projects.org

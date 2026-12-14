# CADtoQsys User Guide

This guide is for the person who runs CADtoQsys: an AV integrator, designer or programmer. You do not need to know Python
or anything about how the program works inside. For that, see [How CADtoQsys works](HOW_IT_WORKS.md).

**Contents**

1. [What CADtoQsys does](#1-what-cadtoqsys-does)
2. [Install](#2-install)
3. [Your first run](#3-your-first-run)
4. [The job folder](#4-the-job-folder)
5. [Reading the What I Read report](#5-reading-the-what-i-read-report)
6. [Fixing what it got wrong: Review & fix](#6-fixing-what-it-got-wrong-review--fix)
7. [Teaching it your company's drawings](#7-teaching-it-your-companys-drawings)
8. [The checks, and what a FAIL means](#8-the-checks-and-what-a-fail-means)
9. [Before you use a design on a real system](#9-before-you-use-a-design-on-a-real-system)
10. [Troubleshooting](#10-troubleshooting)
11. [Questions people ask](#11-questions-people-ask)
12. [Words used in this guide](#12-words-used-in-this-guide)

---

## 1. What CADtoQsys does

You give it an AV system drawing: a `.dwg`, `.dxf` or `.pdf` signal-flow (line) diagram. It:

1. **reads the drawing**: the devices, their ports and the wires between them;
2. **decides the design by fixed rules**: which Core, which inputs and outputs, mics, AEC, mixers, amplifiers, Dante
   streams. Every decision is written down with the rule behind it;
3. **builds a Q-SYS Designer `.qsys` file** with Q-SYS Designer's own code, so Designer opens it like any other design;
4. **checks the design** in eight ways, including running it in Designer's Emulate mode;
5. **makes a job folder** with the design, the drawing, and reports on what it read, what it decided and what is left for you.

It does not send anything to a real Core. Nothing leaves your PC.

**What drawing it needs:** a signal-flow (line) diagram, meaning boxes for the devices, lines for the wires and labels on
the ports, for a system with a **Q-SYS Core**. A floor plan or rack elevation on its own is not enough. For a PDF bid set you
can give it the whole set: it finds the signal-flow pages itself.

## 2. Install

| You need | Why | Where |
|---|---|---|
| **Q-SYS Designer 10.5** | it builds and checks the `.qsys` | QSC website. CADtoQsys finds it; any folder works (see step 6 below) |
| **ODA File Converter** (free) | reading `.dwg` files | [opendesign.com](https://www.opendesign.com/guestfiles/oda_file_converter). Default folder; no PATH change |
| **Microsoft Edge** | the PDF reports | comes with Windows |

Then download `CADtoQsys.exe` (one file, nothing to unzip) and double-click it. If ODA or Designer is missing, the window
tells you before anything runs.

The first time, Windows may say *"Windows protected your PC"*, because the exe is not code-signed. Click **More info**, then
**Run anyway**.

## 3. Your first run

1. **Source drawing**: Browse to the drawing.
   - A `.pdf` set: the whole set is fine. It looks for the audio schematic pages itself. If it picks the wrong pages, type
     the right ones in **PDF pages**, for example `5,6`.
2. **Destination folder**: where the job folder goes (the Desktop by default).
3. **Job title** (optional): the job folder and the reports are named after it.
4. **Drawing style**: leave it on **My company**. It starts empty and learns from your fixes. See [section 7](#7-teaching-it-your-companys-drawings).
5. **Live Emulate check**: leave it ticked if Q-SYS Designer is installed. It starts Designer by itself, runs the design and
   reads it back. Untick it to save about a minute.
6. **Q-SYS Designer folder**: filled in by itself with the Designer it found on this PC, with the version under it. If it is
   empty or red, press **Browse...** and pick the folder Designer is installed in (the one with `Q-Sys Designer.exe`).
   It is remembered for the next time.
7. Press **Run**. The window shows which step is running and about how long is left. A job takes about 45 seconds to
   2 minutes.
8. When it says **Done**, press **Open job folder**.

![The window, filled in](screenshots/app-02-filled-in.png)

![A run: the step it is on and the time left](screenshots/app-07-live-emulate-check.png)

![Done: every check PASS](screenshots/app-08-done-all-pass.png)

**If it stops**, a window says how to fix it: for example which pages of the PDF name a Q-SYS Core (PDF pages is filled
in for you: press Run again), or that the equipment list gives a drawn tag such as `AV-DSP-1` as a Core 110F. Then press
**Review & fix** and give that device the make `Q-SYS` and its model.

![When it stops, it says how to fix it](screenshots/stop-02-how-to-fix.png)

**Cancel or a crash loses nothing.** Press Run again: the steps it already finished are kept (the log says *kept from the
last run*). A step runs again only when something it reads has changed: the drawing, PDF pages, the drawing style or the
program itself.

![Cancelled: press Run to pick up where it stopped](screenshots/big-04-cancelled.png)

**A whole folder of drawings:** press **Run a folder...** and pick the folder. Each drawing gets its own job folder in the
destination, and `CADtoQsys batch.csv` there lists each one with its result. Run the same folder again to redo only the
drawings that did not finish.

![Run a folder: one job folder per drawing, and the batch list](screenshots/batch-03-folder.png)

## 4. The job folder

```
<Job title>\
  Source Drawings\     the drawing(s) used
  Q-SYS Design\        <job>.qsys   +  <job>.qsys.controls.csv (control map for the control programmer)
  Reports\
    <job> - Summary.pdf          one page: built or not, checks, the first things to deal with   <- start here
    <job> - What I Read.pdf      the drawing, marked up: what it read and what it did not
    <job> - What Changed.pdf     after a re-run: only what differs from the last run, and the answers applied
    <job> - Fix Sheet.csv        your fixes, numbered to match What I Read (opens in Excel)
    <job> - Issues.pdf           problems on the drawing, open items, failed checks
    <job> - Decisions.pdf        every decision and the rule behind it
    Pipeline Rules.pdf           all the rules it follows
    QSC Best Practice Reference.pdf
```

**Read in this order:** Summary, then What I Read, then Issues, then Decisions.

![The job folder](screenshots/folder-1-job-folder.png)

![The Reports folder](screenshots/folder-3-reports.png)

![The Summary report: start here](screenshots/report-1-summary.png)

## 5. Reading the What I Read report

Page 1 lists the totals and every numbered item. The pages after it are **your drawing, marked up**:

| Mark | Means |
|---|---|
| **Green box** | Read: a device it recognised, or a port whose wire it followed to the other end |
| **Orange box + number** | Read, but it does not know what the device is (not in its equipment list) |
| **Red box / dot + number** | Not read: a wire end that reaches nothing it could find, or a name that looks like a device but was not linked to anything |

![What I Read: the drawing marked up](screenshots/report-3-what-i-read-drawing.png)

![What I Read: the numbered list](screenshots/report-2-what-i-read-list.png)

Not everything red matters. A Bluetooth adapter, a TV or a network switch that is not part of the audio design shows up too.
What matters is **audio devices and Core ports**. If a mic, speaker, amplifier or Core port is red, the design is missing it.

For drawings read by the block reader, the report has the numbered list only and no marks on the drawing. That reader
does not record where things sit on the sheet.

## 6. Fixing what it got wrong: Review & fix

After a run, press **Review & fix...**. A window lists every numbered item from the What I Read report. Audio items come first
(the Core's ports, amplifiers, speakers, mics and their wires). Tick **Show all** to see video, network and loose labels too.

Click an item. On the right you see **that spot on the drawing**, circled in red, what CADtoQsys read there, and the question
to answer. **Answer only the items that are wrong**; leave the rest.

| Item | What you answer | Example |
|---|---|---|
| **Device** | pick the make and model from the lists (or type them), or tick *ignore* | `Shure` / `MXA920`, or ignore a TV |
| **Core port** | the real Core channel, from the list | `Mic/Line In 7`, `Line Out 2`, `none` |
| **Open wire end** | where the wire really goes: start typing a device name to narrow the list | `SP-3 / IN` |
| **Not read** | nothing: if it belongs to a device, fix that device instead | |

**Same for every SP-...**: when you answer one speaker (or mic, or amp), this box is ticked for you, so the same make and model
goes to every device with the same tag on the drawing (SP-1 to SP-12 in one go). Untick it to answer only that one.

![Review & fix: a device it did not recognise](screenshots/review-02-device.png)

![The device answered](screenshots/review-03-device-answered.png)

![An open wire end answered](screenshots/review-06-wire-answered.png)

Press **Save & run again**. It learns your answers and **runs the drawing again by itself**. The new What I Read report should
have fewer red items. Press Review & fix again for anything left.

![What Changed after Save & run again](screenshots/report-9-what-changed.png)

What happens to each answer:

- **Devices, ignores and Core channels** become rules for your company's drawings. Every later drawing run with the same
  Drawing style gets them automatically.
- **Wire answers** apply to that one drawing only, because a wire belongs to one drawing. They are used every time that drawing
  is run again.

Every change your answers make is listed in the Decisions report (rule R17), marked *set by you*.

**Prefer Excel?** `Reports\<job> - Fix Sheet.csv` has the same items with the same numbers. Fill in the wrong rows, then in
Review & fix press **Use a fix sheet from Excel instead...** and pick the file.

![The fix sheet in Excel](screenshots/excel-1-fix-sheet.png)

## 7. Teaching it your company's drawings

Every drafting company draws its own way: device names, port labels, how wires and off-sheet links are drawn. The AVIXA
documentation standard (ANSI/AVIXA D401.01:2023) is a framework for which documents a project needs, not a drawing format,
so no style is "the right one". CADtoQsys
handles this with **drawing styles**. A drawing style is what it has learned about one company's drawings.

Most people only need the one style that is already there, **My company**. Add another (type a new name in **Drawing
style**) only if you get drawings from a second drafting company that draws differently.

There are two ways to teach a style:

**A. Your answers in Review & fix** (section 6). Each time you save, the style learns.

**B. Past jobs** (fastest when you have finished designs). Old drawings *and* the finished `.qsys` someone built from each:

1. Press **Teach from past jobs...**.
2. Press **Add a folder of jobs...** and pick the folder that holds your old jobs. Each job folder that has a drawing and a
   `.qsys` becomes one row: it pairs them by itself (a `.dwg` is preferred over a PDF; the newest `.qsys` is used).
   **Add one job...** picks a drawing and a `.qsys` by hand.

   ![Teach from past jobs: three jobs found in a folder](screenshots/past-02-three-jobs.png)

3. Check the list. Double-click a row to change its drawing or `.qsys`, or for a PDF the pages with the audio schematic.
4. Press **Teach from N job(s)**. Each job is read like a new drawing (about a minute each) and compared with its finished
   design. It learns:
   - what the company calls its Core and other Q-SYS devices (for example `DSP` = Core 110f, `AUDIO AMP #2` = CX-Q 4K4).
     Used after **one** past job.
   - which Core channel each drawn port really went to. Used once **two** past jobs agree, because one job can be an
     exception.

![Teaching done: what it learned](screenshots/past-04-taught.png)

The style is selected for you when it finishes: press **Run** on a new drawing.

Styles are kept on your PC in `%LOCALAPPDATA%\CADtoQsys\styles\` (one `.json` file per style). To share one with a colleague,
copy that file to the same folder on their PC.

## 8. The checks, and what a FAIL means

| Check | What it proves | If it FAILs |
|---|---|---|
| Design not empty | the design has blocks and wires | the drawing was not read. Look at What I Read; teach the style |
| Designer load | Designer's own code opens the file | report it (a program fault, not your drawing) |
| Structural invariants | the file matches the structure of Designer-saved files | report it |
| Duplicate ids | no object is stored twice | report it |
| Wiring audit | every wire joins compatible pins in the right direction | see the Issues report |
| AEC rules | nothing before the AEC, correct reference path | see the Issues report |
| QSC rules | names, Dante sizes, license, AEC channels vs the Core model | see the Issues report: usually a choice to make |
| Live Emulate | the design runs in Designer and reads back as planned | see the Issues report |

![The checks in the log](screenshots/app-06-checks.png)

![The finished design in Q-SYS Designer](screenshots/designer-1-page1.png)

A design that passes every check is a correct Q-SYS file that matches **what it read**. Whether it read everything is what the
What I Read report is for.

## 9. Before you use a design on a real system

- Open it in Q-SYS Designer and run **Check Design** (QSC's final capacity check).
- Work through every item in the Issues report: open wire ends, devices not built (CDN64), control pins to wire, licenses, Core
  hostnames.
- Set gains on site. Preamps start at 0 dB; the report gives the gain each mic is expected to need.
- Designer and Core firmware must be the same release.

## 10. Troubleshooting

| What you see | What to do |
|---|---|
| "ODA File Converter not found" | install it to its default folder, then Run again |
| "Q-SYS Designer not found" | install Designer 10.5, or press Browse... next to **Q-SYS Designer folder** and pick the folder it is in (Designer is needed to build the design, not only for the live check) |
| Design not empty FAILs | the drawing style is new to it: press Review & fix and answer the audio items |
| Most of the drawing is red | the PDF pages may be wrong (type them in PDF pages), or the drawing is a floor plan, not a signal-flow diagram |
| "No Q-SYS Core found" | read the *how to fix* window: it names the pages that mention a Core, or the device to answer in Review & fix |
| "NOT UPDATED (open in another program)" | close the PDF or the design in the other program, then Run again |
| Wrong Core model | Review & fix: pick the Core's Device item, make `Q-SYS`, model for example `Core 110f` |
| A step says it is taking longer than usual | large drawings take longer. It is still working |

More pictures of every screen: [Every screen, step by step](SCREENSHOTS.md).

## 11. Questions people ask

**Does it learn by itself?** No. It only learns what you teach it in Review & fix and from past jobs, and only into the drawing style
you pick. Without a style it reads every drawing the same way.

**Can it get a design wrong without telling me?** It can only build what it read, and the What I Read report shows what it read.
A wire end it could not follow is red and listed in the Issues report. It never invents a device or a wire that is not on the
drawing or in your fixes.

**Does it change my drawing?** No. It reads a copy.

**Does anything go on the internet?** No.

**Which equipment can it build?** See *Q-SYS equipment it builds* in the README.

## 12. Words used in this guide

| Word | Means |
|---|---|
| **Signal-flow drawing** (line diagram) | the drawing that shows every device as a box and every cable as a line between ports. This is what CADtoQsys reads |
| **Q-SYS Core** | the QSC processor that runs the audio design (for example Core 110f, Core Nano, Core 8 Flex) |
| **Q-SYS Designer** | QSC's free program for making and loading Q-SYS designs |
| **`.qsys` file** | a Q-SYS Designer design. CADtoQsys makes one per Core |
| **Emulate** | a Designer mode that runs a design on your PC with no Core connected. The live check uses it |
| **AEC** | acoustic echo cancelling: stops people on a call (Teams, Zoom, a codec) from hearing themselves |
| **Far end** | the other side of a call |
| **Dante / AES67** | ways of sending audio over the network between devices from different makers |
| **Q-LAN** | QSC's own network audio between Q-SYS devices (for example a Core and a CX-Q amplifier) |
| **UCI** | a touch-screen control page in Q-SYS |
| **Job folder** | the folder a run makes: Source Drawings, Q-SYS Design and Reports |
| **Open wire end** | a wire end on the drawing that it could not follow to a port. Red in What I Read, listed in Issues |
| **Drawing style** | what CADtoQsys has learned about one company's drawings. Most people need only **My company** |
| **Rule R17** | the rule in the Decisions report that lists every change made by your answers and past jobs |

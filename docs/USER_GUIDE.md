# CADtoQsys User Guide

This guide is for the person who runs CADtoQsys: an AV integrator, designer or programmer. You do not need to know Python
or anything about how the program works inside. For that, see [How CADtoQsys works](HOW_IT_WORKS.md).

**Contents**

1. [What CADtoQsys does](#1-what-cadtoqsys-does)
2. [Install](#2-install)
3. [Your first run](#3-your-first-run)
4. [The job folder](#4-the-job-folder)
5. [Reading the What I Read report](#5-reading-the-what-i-read-report)
6. [Fixing what it got wrong: the fix sheet](#6-fixing-what-it-got-wrong-the-fix-sheet)
7. [Teaching it your company's drawings](#7-teaching-it-your-companys-drawings)
8. [The checks, and what a FAIL means](#8-the-checks-and-what-a-fail-means)
9. [Before you use a design on a real system](#9-before-you-use-a-design-on-a-real-system)
10. [Troubleshooting](#10-troubleshooting)
11. [Questions people ask](#11-questions-people-ask)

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

## 2. Install

| You need | Why | Where |
|---|---|---|
| **Q-SYS Designer 10.5** | it builds and checks the `.qsys` | QSC website. Install to the default folder |
| **ODA File Converter** (free) | reading `.dwg` files | [opendesign.com](https://www.opendesign.com/guestfiles/oda_file_converter). Default folder; no PATH change |
| **Microsoft Edge** | the PDF reports | comes with Windows |

Then download `CADtoQsys.exe` (one file, nothing to unzip) and double-click it. If ODA or Designer is missing, the window
tells you before anything runs.

## 3. Your first run

1. **Source drawing**: Browse to the drawing.
   - A `.pdf` set: the whole set is fine. It looks for the audio schematic pages itself. If it picks the wrong pages, use the
     command line option `--pages 5,6`.
2. **Destination folder**: where the job folder goes (the Desktop by default).
3. **Job title** (optional): the job folder and the reports are named after it.
4. **Drawing style**: leave it on *(none)* the first time. See [section 7](#7-teaching-it-your-companys-drawings).
5. **Live Emulate check**: leave it ticked if Q-SYS Designer is installed. It starts Designer by itself, runs the design and
   reads it back. Untick it to save about a minute.
6. Press **Run**. The window shows which step is running and about how long is left. A job takes about 45 seconds to
   2 minutes.
7. When it says **Done**, press **Open job folder**.

## 4. The job folder

```
<Job title>\
  Source Drawings\     the drawing(s) used
  Q-SYS Design\        <job>.qsys   +  <job>.qsys.controls.csv (control map for the control programmer)
  Reports\
    <job> - What I Read.pdf      the drawing, marked up: what it read and what it did not   <- start here
    <job> - Fix Sheet.csv        your fixes, numbered to match What I Read (opens in Excel)
    <job> - Issues.pdf           problems on the drawing, open items, failed checks
    <job> - Decisions.pdf        every decision and the rule behind it
    Pipeline Rules.pdf           all the rules it follows
    QSC Best Practice Reference.pdf
```

**Read in this order:** What I Read, then Issues, then Decisions.

## 5. Reading the What I Read report

Page 1 lists the totals and every numbered item. The pages after it are **your drawing, marked up**:

| Mark | Means |
|---|---|
| **Green box** | Read: a device it recognised, or a port whose wire it followed to the other end |
| **Orange box + number** | Read, but it does not know what the device is (not in its equipment list) |
| **Red box / dot + number** | Not read: a wire end that reaches nothing it could find, or a name that looks like a device but was not linked to anything |

Not everything red matters. A Bluetooth adapter, a TV or a network switch that is not part of the audio design shows up too.
What matters is **audio devices and Core ports**. If a mic, speaker, amplifier or Core port is red, the design is missing it.

For drawings read by the block reader, the report has the numbered list only and no marks on the drawing. That reader
does not record where things sit on the sheet.

## 6. Fixing what it got wrong: the fix sheet

Open `<job> - Fix Sheet.csv` in Excel. There is one row per numbered item, with the same numbers as the report. **Fill in only
the rows that are wrong**, and only the columns that apply:

| Row kind | Fill in | Example |
|---|---|---|
| **Device** | `Correct make` + `Correct model`, or `yes` in `Ignore (yes)` | `Shure` / `MXA920`, or `yes` for a TV |
| **Core port** | `Correct Core channel` | `Mic/Line In 7`, `Line Out 2`, `Flex 3`, `none` |
| **Open wire end** | `Connects to (device / port)`, or `yes` in `Ignore (yes)` | `AMP-1 / IN 1` |
| **Not read** | normally leave it. If it belongs to a device, fix that device's row |  |

Save the file (keep it as CSV), then in CADtoQsys:

1. In **Drawing style**, type the name of the company that drew the drawing (for example `Smith Engineering`), or pick it if
   it is already there.
2. Press **Learn my fixes...** and choose the fix sheet. It learns your fixes and **runs the drawing again by itself**. The
   new What I Read report should have fewer red items.

What happens to each fix:

- **Devices, ignores and Core channels** become rules for that company's drawings. Every later drawing from the same company,
  run with the same Drawing style, gets them automatically.
- **Open wire end fixes** apply to that one drawing only, because a wire belongs to one drawing. They are kept and used every
  time that drawing is run again with that style.

Every change your fixes make is listed in the Decisions report (rule R17), so you can always see why a design looks the way it
does.

## 7. Teaching it your company's drawings

Every drafting company draws its own way: device names, port labels, how wires and off-sheet links are drawn. The AVIXA
documentation standard (ANSI/AVIXA D401.01:2023) accepts any naming convention, so no style is "the right one". CADtoQsys
handles this with **drawing styles**. A drawing style is what it has learned about one company's drawings.

There are two ways to teach a style:

**A. Your fixes** (section 6). Each fix sheet you fill in teaches the style.

**B. Past jobs** (fastest when you have finished designs). If you have old drawings *and* the finished `.qsys` someone built
from each of them:

1. Type the company's name in **Drawing style**.
2. Press **Add past job...**, pick the drawing, then the finished `.qsys`. For a PDF, give the pages with the audio schematic.
3. It reads the drawing, compares it with the finished design and learns:
   - what the company calls its Core and other Q-SYS devices (for example `DSP` = Core 110f, `AUDIO AMP #2` = CX-Q 4K4).
     Used after **one** past job.
   - which Core channel each drawn port really went to. Used once **two** past jobs agree, because one job can be an
     exception.
4. Repeat for more past jobs. The more you add, the more it knows.

Then pick that style in **Drawing style** before you press **Run** on a new drawing from the same company.

Styles are kept on your PC in `%LOCALAPPDATA%\CADtoQsys\styles\` (one `.json` file per company). To share a style with a
colleague, copy that file to the same folder on their PC.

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

A design that passes every check is a correct Q-SYS file that matches **what it read**. Whether it read everything is what the
What I Read report is for.

## 9. Before you use a design on a real system

- Open it in Q-SYS Designer and run **Check Design** (QSC's final capacity check).
- Work through every item in the Issues report: open wire ends, devices not built (QIO expanders, CDN64), licenses, Core
  hostnames.
- Set gains on site. Preamps start at 0 dB; the report gives the gain each mic is expected to need.
- Designer and Core firmware must be the same release.

## 10. Troubleshooting

| What you see | What to do |
|---|---|
| "ODA File Converter not found" | install it to its default folder, then Run again |
| "Q-SYS Designer not found" | install Designer 10.5 to its default folder, or untick Live Emulate |
| Design not empty FAILs | the drawing style is new to it: open What I Read, fill in the fix sheet, Learn my fixes |
| Most of the drawing is red | the PDF pages may be wrong (`--pages`), or the drawing is a floor plan, not a signal-flow diagram |
| "NOT UPDATED (open in another program)" | close the PDF or the design in the other program, then Run again |
| Wrong Core model | fix the Core's Device row in the fix sheet (make `Q-SYS`, model for example `Core 110f`) |
| A step says it is taking longer than usual | large drawings take longer. It is still working |

## 11. Questions people ask

**Does it learn by itself?** No. It only learns what you teach it with fix sheets and past jobs, and only into the drawing style
you pick. Without a style it reads every drawing the same way.

**Can it get a design wrong without telling me?** It can only build what it read, and the What I Read report shows what it read.
A wire end it could not follow is red and listed in the Issues report. It never invents a device or a wire that is not on the
drawing or in your fixes.

**Does it change my drawing?** No. It reads a copy.

**Does anything go on the internet?** No.

**Which equipment can it build?** See *Q-SYS equipment it builds* in the README.

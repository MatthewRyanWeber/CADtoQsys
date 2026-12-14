# Every screen, step by step

Screenshots of CADtoQsys v1.2 on Windows 11, taken on 14 December 2026 on public bid sets, with each drawing renamed by what
it is (Council room AV, Auditorium AV, Courthouse AV). Click any picture to see it full size. For what to do on each screen,
see the [User Guide](USER_GUIDE.md).

**Contents**

1. [The window](#1-the-window)
2. [A run, from start to finish](#2-a-run-from-start-to-finish)
3. [The job folder](#3-the-job-folder)
4. [The reports](#4-the-reports)
5. [The fix sheet and control map in Excel](#5-the-fix-sheet-and-control-map-in-excel)
6. [The design in Q-SYS Designer](#6-the-design-in-q-sys-designer)
7. [Review & fix](#7-review--fix)
8. [Save & run again, and What Changed](#8-save--run-again-and-what-changed)
9. [Teach from past jobs](#9-teach-from-past-jobs)
10. [When it stops: how to fix it](#10-when-it-stops-how-to-fix-it)
11. [Run a folder of drawings](#11-run-a-folder-of-drawings)
12. [A 212-page set with six Cores, and Cancel](#12-a-212-page-set-with-six-cores-and-cancel)

---

## 1. The window

When it opens. It has already found Q-SYS Designer on this PC (the line under **Q-SYS Designer folder**).

![The window when it opens](screenshots/app-01-start.png)

Filled in: the drawing, where the job folder goes, and a job title. Everything else is left as it is.

![The window filled in](screenshots/app-02-filled-in.png)

The **Drawing style** list. **My company** is the one most people use; another name appears for each drafting company you
have taught it.

![The Drawing style list](screenshots/app-03-drawing-style-list.png)

## 2. A run, from start to finish

Just after **Run**: the first step, the size of the drawing and an estimated time.

![Starting](screenshots/app-04-starting.png)

The drawing has been read (23 devices, 32 connections on this sheet) and it is building the `.qsys` with Designer's own code.

![Building the design](screenshots/app-05-reading-done.png)

The checks, one by one.

![The checks](screenshots/app-06-checks.png)

The live check: the design is running in Q-SYS Designer's Emulate mode and being read back.

![The live Emulate check](screenshots/app-07-live-emulate-check.png)

Done in 1:27. Every check passed, and the job folder is ready: **Open job folder** and **Review & fix...** are now
available.

![Done, every check PASS](screenshots/app-08-done-all-pass.png)

## 3. The job folder

Three folders, the same for every job.

![The job folder](screenshots/folder-1-job-folder.png)

**Q-SYS Design**: the `.qsys` and its control map (`.qsys.controls.csv`) for the control programmer.

![Q-SYS Design folder](screenshots/folder-2-qsys-design.png)

**Reports**: start with the Summary.

![Reports folder](screenshots/folder-3-reports.png)

**Source Drawings**: a copy of the drawing it read. Your own file is never changed.

![Source Drawings folder](screenshots/folder-4-source-drawings.png)

## 4. The reports

**Summary** (one page): built or not, the checks, and the first things to deal with.

![Summary report](screenshots/report-1-summary.png)

**What I Read**, page 1: every numbered item to check. These numbers are the same in Review & fix and in the fix sheet.

![What I Read: the list](screenshots/report-2-what-i-read-list.png)

**What I Read**, the drawing marked up: green = read, orange = read but not sure what the device is, red = not read.

![What I Read: the drawing marked up](screenshots/report-3-what-i-read-drawing.png)

**Issues**: problems on the drawing, conflicts, action items and failed checks.

![Issues report](screenshots/report-4-issues.png)

**Decisions**: every decision, what the drawing said, what was done, and the rule behind it. The ones that need your
attention come first.

![Decisions report, page 1](screenshots/report-5-decisions.png)

![Decisions report, page 2](screenshots/report-6-decisions-page-2.png)

**Pipeline Rules** and the **QSC Best Practice Reference** are in every job folder too.

![Pipeline Rules](screenshots/report-7-pipeline-rules.png)

![QSC Best Practice Reference](screenshots/report-8-qsc-best-practice.png)

## 5. The fix sheet and control map in Excel

The **Fix Sheet** (`Reports\<job> - Fix Sheet.csv`): the same numbered items as What I Read, for people who prefer Excel.

![Fix sheet in Excel](screenshots/excel-1-fix-sheet.png)

The **control map** (`Q-SYS Design\<job>.qsys.controls.csv`): every named control in the design, for the control programmer.

![Control map in Excel](screenshots/excel-2-control-map.png)

## 6. The design in Q-SYS Designer

The finished `.qsys` opened in Q-SYS Designer 10.5.2. **Page 1**: the audio design, wired as drawn.

![Designer: Page 1](screenshots/designer-1-page1.png)

**Control**: the QIO control expander's GPIO blocks, with the pins left for you to wire.

![Designer: Control page](screenshots/designer-2-control.png)

**Status**: every device's status, combined.

![Designer: Status page](screenshots/designer-3-status.png)

**Meters**: meters on the inputs and outputs.

![Designer: Meters page](screenshots/designer-4-meters.png)

## 7. Review & fix

A second drawing (two pages of an auditorium bid set, PDF pages `40,41`) with a new drawing style, **Demo company**.

![Filled in with a new drawing style](screenshots/teach-01-filled-in.png)

![Done](screenshots/teach-02-done.png)

What I Read for it: more orange and red than the first drawing, because this company draws differently.

![What I Read on the auditorium drawing](screenshots/teach-03-what-i-read-drawing.png)

The same items in the fix sheet.

![Fix sheet for the auditorium drawing](screenshots/teach-04-fix-sheet-excel.png)

**Review & fix...** opens with the audio items first. On the right: that spot on the drawing, circled in red, and the
question to answer.

![Review & fix: the list](screenshots/review-01-list.png)

Item 22, a device it did not recognise: an Allen & Heath mixer drawn as `MIX-1`.

![Review & fix: a device](screenshots/review-02-device.png)

Answered: make **Allen & Heath**, model **Avantis**.

![Review & fix: the device answered](screenshots/review-03-device-answered.png)

**Show all** lists every item, not only the audio ones. The answer shows in the list.

![Review & fix: Show all](screenshots/review-04-show-all.png)

An open wire end: the video out of `WRX-1` reaches nothing it could find.

![Review & fix: an open wire end](screenshots/review-05-wire.png)

Answered: the wire really goes to `PRJ-1 / VIDEO IN`.

![Review & fix: the wire answered](screenshots/review-06-wire-answered.png)

## 8. Save & run again, and What Changed

**Save & run again** keeps the answers in the drawing style and runs the drawing again by itself. The log shows the answers
being applied.

![Running again with the answers](screenshots/teach-05-run-again.png)

![Done again](screenshots/teach-06-run-again-done.png)

**What Changed**: only what differs from the last run, and the answers that were applied.

![What Changed report](screenshots/report-9-what-changed.png)

What I Read after the answers.

![What I Read after the answers](screenshots/teach-07-what-i-read-after.png)

## 9. Teach from past jobs

**Teach from past jobs...** opens this window.

![Teach from past jobs](screenshots/past-01-empty.png)

**Add a folder of jobs...** found three past jobs, each a drawing with the finished `.qsys` someone built from it.

![Three past jobs](screenshots/past-02-three-jobs.png)

Teaching: each job is read like a new drawing and compared with its finished design.

![Teaching](screenshots/past-03-teaching.png)

Done: the log lists what it learned (for example which Core channels the drawn ports really used), and the style is selected
for the next run.

![Taught](screenshots/past-04-taught.png)

## 10. When it stops: how to fix it

Here **PDF pages** was set to `1`, the cover sheet. Nothing to build there, so it stops and says what to do.

![How to fix this](screenshots/stop-02-how-to-fix.png)

![Stopped](screenshots/stop-01-stopped.png)

## 11. Run a folder of drawings

**Run a folder...** runs every drawing in a folder, one after another, each with its own job folder.

![Running a folder](screenshots/batch-01-running.png)

![The folder done](screenshots/batch-02-done.png)

The destination: one job folder per drawing, and `CADtoQsys batch.csv` with each drawing's result.

![The destination folder](screenshots/batch-03-folder.png)

![The batch list in Excel](screenshots/batch-04-list-excel.png)

## 12. A 212-page set with six Cores, and Cancel

A whole 212-page bid set, with no pages picked: it looks through every page for the Q-SYS Cores.

![Reading 212 pages](screenshots/big-01-reading-212-pages.png)

The set has six systems, each with its own Core. Each gets its own design, and the window counts them (Core 2 of 6, step 3
of 12).

![Core 2 of 6](screenshots/big-02-core-2-of-6.png)

**Cancel** asks first.

![Cancel this job?](screenshots/big-03-cancel-question.png)

Cancelled. Nothing is delivered, and the steps already finished are kept: press **Run** to pick up where it stopped.

![Cancelled](screenshots/big-04-cancelled.png)

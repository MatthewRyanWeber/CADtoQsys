# Training CADtoQsys on your drawings

CADtoQsys v1.2 can be **trained** on the way your company draws. This guide explains why that is needed, what training
does and does not do, and walks through real examples with pictures of the app and the fix sheet.

Contents

1. [Why it has to be trained](#1-why-it-has-to-be-trained)
2. [What training is (and is not)](#2-what-training-is-and-is-not)
3. [The training loop in four steps](#3-the-training-loop-in-four-steps)
4. [Example 1: speakers it did not recognise](#4-example-1-speakers-it-did-not-recognise)
5. [Example 2: a speaker wire it did not follow](#5-example-2-a-speaker-wire-it-did-not-follow)
6. [Example 3: your company's name for the Core](#6-example-3-your-companys-name-for-the-core)
7. [Example 4: Core channels and things to ignore](#7-example-4-core-channels-and-things-to-ignore)
8. [What is kept for one drawing, and what for every drawing](#8-what-is-kept-for-one-drawing-and-what-for-every-drawing)
9. [The fix sheet in Excel](#9-the-fix-sheet-in-excel)
10. [Teach from past jobs](#10-teach-from-past-jobs)
11. [Drawing styles: keeping, sharing, starting over](#11-drawing-styles-keeping-sharing-starting-over)
12. [Questions](#12-questions)

---

## 1. Why it has to be trained

**There is no single way to draw an AV system.** AVIXA's documentation standard, ANSI/AVIXA D401.01:2023
*Documentation Requirements for Audiovisual Systems*, is a framework for deciding **which documents** a project needs and
who makes them. It does not set a drawing format: it does not say how a signal-flow drawing must look, how wires must be
drawn, or what a device must be called. (AVIXA's separate drawing-symbols standard covers symbols on architectural
drawings, not signal-flow schematics.) So every drafting company draws its own way, and every way is acceptable.

That is why early users had mixed results. CADtoQsys was first built on one company's drawings. On drawings from other
companies it read some things well and missed others. When we went through those drawings one by one, the differences
were all of the same kind:

| On one company's drawings | On another company's |
|---|---|
| Devices are CAD blocks with MAKE / MODEL fields | Devices are plain boxes with text inside |
| The Core is called `CORE-1` | The Core is called `AUDIO DSP` or `DSP-1` |
| Speaker wires are solid lines | Speaker wires are dash-dot lines that hop over other wires |
| A Core 110f is drawn with the Core 8 Flex symbol (`FLEX 1-8`) | Ports are labelled `MIC/LINE IN 3`, `LINE OUT 2` |
| Speakers are named by model | Speakers are tags only (`SP-1` to `SP-12`), the model is in a schedule |

v1.2 does two things about this:

- **It reads the drawing itself**: lines, boxes and text, whoever drew it (dashed and dash-dot wires, wire hops, rotated
  sheets, equipment schedules). That gets most of a drawing right with no training at all.
- **It can be taught the rest.** What it still gets wrong on your drawings, you correct once. It keeps the answer, and
  your next drawing in the same style comes out right without being corrected again.

---

## 2. What training is (and is not)

- **Local.** Everything it learns is kept on your PC, in `%LOCALAPPDATA%\CADtoQsys\styles\`. Nothing is uploaded.
- **Only what you teach.** It learns from your answers in **Review & fix** and from past jobs you give it. It does not
  learn by itself from the drawings you run.
- **Never invents.** Training corrects how a drawing is *read*. It never adds a device or a wire that is not on the
  drawing or in your answers.
- **Always shown.** Every change training makes is listed in the job's Decisions report (rule R17), marked
  *set by you* or *learned from N past jobs*, so you can always see why a design looks the way it does.

  ![Decisions report: what training changed](screenshots/training-9-decisions.png)

- **One style is enough for most people.** The style **My company** is ready to use. Add another only if you get drawings
  from a second drafting company that draws differently.

---

## 3. The training loop in four steps

![The main window](screenshots/training-1-main.png)

1. **Run** the drawing as usual. The progress bar counts down; **Cancel** stops it at any time.
2. Open **Reports\\&lt;job&gt; - What I Read.pdf**. It is your drawing, marked up:
   **green** = read, **orange** = read but not sure what the device is, **red** = not read. Every orange and red item
   has a number.
3. Press **Review & fix**. Answer only what is wrong (examples below).
4. Press **Save & run again**. It learns your answers and runs the drawing again by itself. The new What I Read report
   should have fewer red items. Repeat for anything left.

![What I Read: part of the marked-up drawing](screenshots/training-2-what-i-read.png)

*Part of a What I Read page. The amplifier's OUT-1 and OUT-3 wires were read (green). OUT-2 and OUT-4 (items 176 and 177)
were not: their dash-dot speaker lines were not followed. The speaker tags SP-9 to SP-12 are orange: read, but the
speaker model is not known.*

---

## 4. Example 1: speakers it did not recognise

The drawing names its speakers by tag only (`SP-1` ... `SP-12`), so CADtoQsys does not know what they are.

In **Review & fix**, click **SP-1**. The picture on the right shows that spot on the drawing, circled in red, and what it
read there ("SP-1 (not recognised)").

![Review & fix: a device](screenshots/training-3-review-device.png)

Pick the make and model (type or choose from the list). **Same for every SP-...** is ticked for you, so this one answer
also answers SP-2 to SP-12. Untick it to answer only this one.

The **Fixes** column says how many items one answer fixes, and the list puts the biggest first, so SP-1 (fixes 12) comes
before a single wire end. Once answered, the others in the family show *(answered by SP-1)* and the counter at the bottom
says how many items your answers fixed.

If the document set has a schedule that lists the tags (an *AV LOUDSPEAKER SCHEDULE* with LABEL / MAKE / MODEL columns, or
an equipment list with `[SP-1 thru SP-4]` after each row), CADtoQsys reads the models from it and these speakers are not
asked at all. When one bid set uses the same tag in several rooms with different equipment, it does not pick one: the
Decisions report lists the conflict and the device stays here for you to answer.

---

## 5. Example 2: a speaker wire it did not follow

Item 176 is amplifier **A-05, OUT-2**: the wire leaves the port but CADtoQsys did not find where it goes. The picture
shows the port with a red dot where the wire starts.

![Review & fix: an open wire end](screenshots/training-4-review-wire.png)

Type the start of the device name in **This wire really goes to** (here `SP-10`) and pick the port (`SP-10 / IN`). The
**Answer** column on the left shows every answer so far.

**Suggestions.** When CADtoQsys can see where the wire stops, it may offer a button such as **Use A-01 / OUT-3 (PHX72)**
with the reason ("its wire stops 3.0 text heights from where this one stops"). It suggests only when the two wire ends point
at each other, nothing else stops nearly as close, and the two ports do not face the same way (an input is never wired to
an input). It is only a suggestion: nothing is used until you press the button, so check the picture first.

![Review & fix: answers in the list](screenshots/training-5-review-answered.png)

Press **Save & run again**. The next run has the A-05 OUT-2 to SP-10 connection, and the Decisions report lists it as
*your fix for this drawing*.

---

## 6. Example 3: your company's name for the Core

Say your drafters always call the Core `AUDIO DSP` and draw it with the Core 8 Flex symbol, but the real Core is a 110f.
Answer the **AUDIO DSP** device once: make `Q-SYS`, model `Core 110f`.

Because `AUDIO DSP` is a name your company uses on every job (not a numbered tag), this answer is kept **for every
drawing**: the next drawing that shows `AUDIO DSP` drawn as a Core 8 Flex is read as a Core 110f. If a later drawing shows
something else under that name (say a Core Nano), the answer is not used there, because the drawing itself says otherwise.

---

## 7. Example 4: Core channels and things to ignore

**Core port.** If a drawn Core port went to a different channel in the real design, pick the real channel
(`Mic/Line In 7`, `Line Out 2`, `Flex 3`, or `none`). Core channels are picked per job, so this answer is used **for this
drawing**.

**Ignore.** A TV, a camera or a network switch that is not part of the audio system can be marked **Not part of the audio
system: ignore it**. If it has a company name (for example `DISPLAY`), it is ignored on every drawing; if it is a
numbered tag (`TV-1`), on this drawing.

---

## 8. What is kept for one drawing, and what for every drawing

| You answer | Kept for | Why |
|---|---|---|
| A numbered tag: `SP-1`, `A-05`, `MIX-1`, `DSP-1`, `WM 1-4` | **this drawing** | the next job's SP-1 is a different speaker |
| A name your company reuses: `AUDIO DSP`, `AUDIO AMP #2`, `DISPLAY` | **every drawing** in this style, where the drawing shows the same thing | it is your company's naming |
| A Core channel | **this drawing** | channels are picked per job |
| Where a wire goes | **this drawing** | a wire belongs to one drawing |
| Ignore | same rule as the device name | |

"This drawing" means every time **that drawing** is run again with the same style: you never have to answer it twice.

The Review & fix window tells you which applies under each answer.

---

## 9. The fix sheet in Excel

Every job also gets **Reports\\&lt;job&gt; - Fix Sheet.csv**, with the same numbered items, for people who prefer Excel.
Fill in only the rows that are wrong:

![Fix sheet: a device answered](screenshots/training-6-fix-sheet-excel.png)

| Row kind | Fill in | Example |
|---|---|---|
| **Device** | `Correct make` + `Correct model`, or `yes` in `Ignore (yes)` | `Innovox` / `CLA-20` |
| **Core port** | `Correct Core channel` | `Mic/Line In 7`, `Line Out 2`, `Flex 3`, `none` |
| **Open wire end** | `Connects to (device / port)`, or `yes` in `Ignore (yes)` | `SP-10 / IN` |
| **Not read** | normally nothing: fix the device it belongs to | |

![Fix sheet: a wire answered](screenshots/training-7-fix-sheet-wire.png)

Save it (keep it as CSV). Then in CADtoQsys press **Review & fix**, then **Use a fix sheet from Excel instead...**, and
pick the file. It is learned exactly like answers given in the window.

---

## 10. Teach from past jobs

If you have old drawings **and** the finished `.qsys` someone built from each of them, CADtoQsys can learn from them
directly. Press **Teach from past jobs...**:

![Teach from past jobs](screenshots/training-8-teach-past-jobs.png)

1. **Add a folder of jobs...**: pick the folder that holds your old jobs (here `C:\Jobs\Past jobs`, one folder per job).

   ![Picking the folder of past jobs](screenshots/training-8a-pick-folder.png)

   Each job folder with a drawing and a `.qsys`
   becomes one row; the drawing and the `.qsys` are paired by themselves (a `.dwg` is preferred over a PDF; the newest
   `.qsys` is used). **Add one job...** picks a pair by hand.
2. Check the list. Double-click a row to change its drawing, its `.qsys`, or (for a PDF) the pages with the audio schematic.
3. Press **Teach from N job(s)**. Each job is read like a new drawing (about a minute each) and compared with its finished design.

It learns:

- **What your company calls its Core and other Q-SYS devices** (for example `DSP` = Core 110f, `AUDIO AMP #2` = CX-Q 4K4).
  Used after **one** past job.
- **Which Core channel each drawn port really used.** Used only once **two** past jobs agree, because one job can be an
  exception.

Example from a real job: the drawing used the Core 8 Flex symbol (ports `FLEX 1-8`) for what was really a Core 110f.
Taught with that drawing and its finished design, CADtoQsys reported:

```
finished design: Core 110F; Core channels used: Mic/Line In [1, 7, 8], Line Out [1, 2]
Core read correctly (110F)
learned: Core port 'FLEX 3' = Mic/Line In 7 (seen in 1 job(s), used once 2 jobs agree)
learned: Core port 'FLEX 4' = Mic/Line In 8 (seen in 1 job(s), used once 2 jobs agree)
learned: Core port 'FLEX 5' = Line Out 1 (seen in 1 job(s), used once 2 jobs agree)
learned: Core port 'FLEX 6' = Line Out 2 (seen in 1 job(s), used once 2 jobs agree)
note: the finished design has a USB speakerphone far end (not learned: it comes from the drawing)
```

The Core model was already read correctly, so nothing was learned about it. The drawn `FLEX` ports were wired to other
channels in the real design; those four rules wait until a second past job agrees before they are used.

---

## 11. Drawing styles: keeping, sharing, starting over

- Styles are files: `%LOCALAPPDATA%\CADtoQsys\styles\<style name>.json`. **My company** is `My company.json`.
- **Share** a style with a colleague: copy the file to the same folder on their PC.
- **Start over**: delete the file (or pick another name in **Drawing style**).
- **Another drafting company**: type a new name in **Drawing style** and train it the same way.
- **(none - read the drawing as it is)** in Drawing style runs without any training, to compare.

---

## 12. Questions

**Do I have to train it before the first run?** No. Run first; train only what the What I Read report shows as wrong.

**Will my answers for one job break another job?** No. Answers about numbered tags, Core channels and wires stay with the
drawing they were given on. Company names apply only where a drawing shows the same thing.

**Does it learn from every drawing I run?** No. Only from Review & fix answers, fix sheets and past jobs you give it.

**I answered something wrong.** Answer it again in Review & fix: the newest answer replaces the old one. Or delete the
style file to start over.

**Where do I see what training changed?** In the job's **Decisions** report: every change is listed with *set by you* or
*learned from N past jobs*.

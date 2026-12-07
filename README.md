# Free42-BENCH

**Version 1.2.5**

A benchmark and graphics showcase for the SwissMicros DM42 (Free42).
It runs ten tests that cover most of the calculator's function groups, checks each result against a reference value,
and shows everything on the DM42's full 400 × 240 pixel graphics screen.
Every device does the same fixed work per test. Results are given in **milliseconds per iteration** and as a **score**,
where a DM42 on batteries = 1000, separately for **CALCULATION** (8 tests) and **GRAPHICS** (2 tests).
A run takes about 2 minutes on a DM42 on batteries.

![BENCH running](img/bench-run.gif)

*BENCH running in Plus42 in DM42 mode, with the drawing slowed to about DM42 speed. The waits while the calculation tests run are shortened.*

| Spiro | 3D surface | Results |
|---|---|---|
| ![Spiro](img/spiro.png) | ![3D surface](img/3d-surface.png) | ![Results, log scale (key 2)](img/results.png) |

*(Screenshots from Plus42 in DM42 mode in a browser. The times are that PC's, not a DM42's.)*

## Measured results

![Measured BENCH results](img/measured-results.png)

The DM42, Windows 11 PC (a Lenovo X1) and iPhone 18 Pro measurements are **the author's own, made on his own devices**. The DM42n measurements were contributed by [folkdeath95](https://forum.swissmicros.com/memberlist.php?mode=viewprofile&u=9394) on the SwissMicros forum. Thank you!
Times on other calculators and PCs will differ.

| Where | Score | Calculation | Graphics | Pass | Measured with |
|---|---:|---:|---:|:---:|:---:|
| DM42, battery (the reference) | 1,000 | 1,000 | 1,000 | 10/10 | 1.2.0 |
| DM42, USB power | 2,289 | 2,301 | 2,244 | 10/10 | 1.2.0 |
| DM42n, battery (by folkdeath95) | 2,424 | 2,432 | 2,391 | 10/10 | 1.1.7 |
| DM42n, USB power (by folkdeath95) | 7,420 | 7,596 | 6,756 | 10/10 | 1.1.7 |
| [Web42](https://rudibr.github.io/DM42EncoderDecoder/calc.html) on Windows 11 | 128,112 | 133,317 | 109,247 | 10/10 | 1.1.3 |
| Plus42 on Windows 11 | 134,410 | 140,050 | 114,030 | 10/10 | 1.1.3 |
| Plus42 on iPhone 18 Pro | 779,323 | 833,789 | 594,791 | 10/10 | 1.1.6 |

These were measured with versions 1.1.3 to 1.2.0. One iteration of each test does exactly the same work in all of them,
so the scores above are calculated from the measured milliseconds per iteration and can be compared with each other and with 1.2.1.
The reference (1,000 points) is the author's DM42 on batteries, measured with v1.2.0.

## Files

| File | |
|---|---|
| `BENCH.txt` | The program listing, with comments. It encodes with [DM42EncoderDecoder](https://rudibr.github.io/DM42EncoderDecoder/) with no errors. The encoder shows three "Plus42 only" warnings, for `GETDS` and `SETDS`; these only run on Plus42, never on a DM42. |
| `BENCH.raw` | The encoded program (6827 bytes), ready to copy to the DM42. |

## Running it

1. Copy `BENCH.raw` to the DM42 (USB disk mode) and load it with **SETUP → File → Load Program**,
   or encode `BENCH.txt` yourself.
2. `XEQ "BENCH"`.
3. The program draws the Spiro and 3D screens, then fills in the results table one test at a time.
   When the table is done, it shows the scores, plays a short tune and waits for a key.
   Press **2** to show the bars on a logarithmic scale and **1** to go back to the linear scale, as often as you like.
4. Press any other key (for example EXIT) to finish. The calculator goes back to the normal display, with `SCORE … (n/10)` in ALPHA, where n is the number of tests passed, and the score in X.
   The per-test results are left in the 10 × 4 matrix `"BRES"`: iterations, milliseconds per iteration, the test's own score, and pass = 1 / fail = 0.

### Reading the results screen

| Column | Meaning |
|---|---|
| ITER | How many iterations of the test ran. |
| MS/IT | Milliseconds per iteration: the test's total time divided by ITER. **This is not the total time.** |
| OK | ✓ if the result matched the reference value, ✗ if not. |
| TIME VS DM42 | **Linear scale (key 1, the default).** Two bars. The **grey dotted** bar on top is the reference time of a DM42 on batteries, always 120 pixels long. The **black** bar below is this run's time per iteration on the same scale. A shorter black bar means faster: on a DM42 on USB it is about half the grey bar, on a PC only a sliver. A test slower than the reference sticks out past the grey bar. Best for comparing calculators. |
| 1 … 1M | **Logarithmic scale (key 2).** The bars now show speed: a longer black bar means faster. Each step of 10× takes about 21 pixels, from 0.1× at the left edge to 1,000,000× at the right, with dotted lines at 1×, 10×, 100× … and labels at 1, 100, 10K and 1M. The grey bar ends at 1× (a DM42 on batteries). Best for fast devices, where you can read the speed of each test straight off the scale. |

The eight calculation tests come first, then a line, then the two graphics tests.
Below the table: the **SCORE** for all ten tests, the **CALCULATION** and **GRAPHICS** scores, and the **RUN** time, which is the real time all the tests took.

### For comparable results on a PC or phone

Plug the laptop in, use a high-performance power mode, keep the Plus42 or Web42 window visible (browsers slow down hidden tabs),
and don't run anything heavy at the same time.

### DM42, Plus42 and Free42

BENCH checks which calculator it is running on before it draws anything:

- **DM42:** `STO "GrMod"` switches to 400 × 240, and BENCH confirms the resolution from `"ResX"`/`"ResY"`.
- **Plus42:** BENCH reads the display size with `GETDS` and uses `SETDS` to set it to 30 × 67 characters (401 × 240 pixels).
  It then shows the same screens as on the DM42, and puts your display size back when you press a key at the end.
- **Free42 on a PC (131 × 16, and no `GETDS`):** text mode. The same ten tests run and are timed in the same way, but there is no title screen,
  pictures or results table, and the program doesn't wait for a key at the end. The result is in ALPHA, X and `"BRES"`.
  If printing is on (`PRON`), each test's line is also printed, for example `8 QUEENS 708X 14.12 MS OK`, followed by the scores and the run time.

On a calculator that isn't a DM42, BENCH also removes the `GrMod` variable it creates, unless one was already there.

The program also has a global label `BFN`. This is the function that SOLVE and INTEG call, and it isn't meant to be run by hand.

## The tests

| # | Test | What it uses |
|---|---|---|
| 1 | SPIRO | A hypotrochoid with 1100 points, made with complex numbers: `E^X` gives the step rotors, and each point is a complex multiplication. Also `PIXEL` and the frame lines. |
| 2 | 3D SURFACE | z = f(x)·f(y) with f(t) = e^(−t²/9)·cos 1.7t. Hidden lines are removed with a floating horizon. Uses about 600 registers through `IND`. |
| 3 | 8 QUEENS | The classic calculator benchmark: the first solution, with 876 placements tried. |
| 4 | REAL MATH | 40 extended "Savage" round trips (x², √, LN/E^X, LOG/10^X, TAN/ATAN, the hyperbolics, SIN/ASIN, COS/ACOS, LN1+X/E^X-1, Y^X, →HMS/→HR, →DEG/→RAD, →POL/→REC), plus GAMMA, COMB, PERM, N!, MOD, %CH, % |
| 5 | COMPLEX | 30 round trips of complex functions (SQRT, X², E^X/LN, LOG/10^X, SIN/ASIN, COS/ACOS, TAN/ATAN, SINH/ASINH, 1/X, Y^X) |
| 6 | MATRIX | A 10 × 10 matrix built with INDEX, RCLIJ, STOEL and J+, then DET, INVRT, ×, TRANS, ÷ (a linear solve), DOT, UVEC, FNRM, RNRM and RSUM |
| 7 | STATISTICS | 80 points with Σ+, then LINF, CORR, SLOPE, YINT, MEAN, SDEV, FCSTY and SUM |
| 8 | SOLVER | PGMSLV/SOLVE: x³ − 2x − 5 = 0, cos x = x and xˣ = 10 |
| 9 | INTEGRATOR | PGMINT/INTEG, with ACC set to 1E-9: ∫₀¹ e^(−x²) dx and ∫₀¹ 4/(1+x²) dx = π |
| 10 | ALPHA/BASE | String hashing with ATOX, ALENG, POSA and AROT, then ROTXY, XOR, AND, OR, NOT and BASE+, the date functions DDAYS, DOW and DATE+, and FUNC with a local variable (LSTO) |

### How the timing works

- **Fixed work.** Each test runs a fixed block of iterations, the same on every device:

  | Test | SPIRO | 3D | 8 QUEENS | REAL | COMPLEX | MATRIX | STATS | SOLVER | INTEG | ALPHA |
  |---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
  | Iterations per block | 3 | 2 | 4 | 6 | 6 | 11 | 23 | 48 | 16 | 17 |

  On a DM42 on batteries one block takes 11–13 s, so a whole run takes about 2 minutes.
- **At least 10 s per test.** After the block, faster devices add single iterations until the test has run for at least 10 s,
  so every device is measured over a similar time. A DM42 on batteries runs exactly one block; ITER then shows the block size.
- **Why 10 s is enough.** `TIME` counts in hundredths of a second, so each reading is off by at most ±0.01 s.
  Over 10–13 s that is under ±0.1%, about ten times smaller than the normal variation between two runs on a DM42 (about 0.5%).
  BENCH uses a single processor core, so it barely heats a PC; Cinebench's 10-minute warm-up isn't needed.
- **The score.** For each test, the speed is the DM42-on-batteries time per iteration divided by the device's time per iteration.
  The score is 1000 × the geometric mean of those speeds: over all ten tests (SCORE), the eight calculation tests (CALCULATION)
  or the two graphics tests (GRAPHICS). The reference times are from the author's DM42 on batteries, measured with v1.2.0.
  The graphics tests are scored separately because their times also depend on how fast each device updates its screen.
- **Checks.** Each test's checksum is compared with a reference value, which is exact for the integer tests
  and within a small relative tolerance for the others.

All text on the graphics screen comes from an 8 × 11 font built into the program and drawn with `AGRAPH`,
in two parts, because one `AGRAPH` row is only 8 pixels tall. The font is the 5 × 7 font scaled up 1.5×. At the start BENCH unpacks it into
a 59 × 16 matrix `"BF"`, which is deleted again at the end. The title and the score are drawn bold.

## Running time

About 2 minutes on a DM42 on batteries: the tests take about 2 minutes (estimated from the measured times per iteration), plus a few seconds for the pictures, the results screen and the tune.
Every faster device takes just over 10 s per test, so about 1 minute 45 seconds.
The block sizes, reference times and reference checksums are in a table near the start of `BENCH.txt` (registers R581–R640).
Changing a test changes its checksum, so update its reference value there to match.

## What it changes and restores

- It saves `REGS` (registers and SIZE) to a variable `BREGS` and restores it at the end. It uses SIZE 650 while running.
  If you have deleted `REGS` (so there are no registers at all), BENCH runs with its own registers and deletes `REGS` again at the end.
- It restores the Σ-register pointer, the angle mode (DEG/RAD/GRAD), the date format (MDY/DMY/YMD) and flags 34/35.
- It runs with a local 4-level stack (`L4STK`), so it works in NSTK mode too. The stack contents aren't kept.
- It sets the curve-fit model to LINF.
- If you stop it partway (EXIT or R/S), nothing is restored at that moment, and the display stays in graphics mode
  (`0` `STO "GrMod"` brings the normal display back). **The next run of BENCH tidies up automatically:** it first puts your registers back
  from `BREGS` and deletes the variables the interrupted run left behind, so you don't lose anything and memory isn't wasted.
  To restore by hand instead: `RCL "BREGS"` `STO "REGS"`.

## Requirements

For the graphics: a SwissMicros DM42 with firmware that has `GrMod`, or Plus42.
Text mode runs on Free42 3.0.11 or later, which is the first version with `WIDTH` and `HEIGHT`, and on any Plus42.
BENCH also uses Free42's `L4STK`, `FUNC`, `LSTO` and date functions.

## How BENCH was made, and credits

BENCH was written with the help of Claude (Anthropic), in one session with the author.
All of the program code was written for BENCH and tested in Plus42 before it ran on the author's DM42.
No program code was copied from elsewhere. Some tests, though, are well-known ideas, and the pixel font is based on an existing font.

**Classic ideas, written for BENCH:**

- **8 QUEENS** is the classic calculator benchmark that the HP Museum forum ([hpmuseum.org](https://www.hpmuseum.org/forum/)) uses to compare calculators.
  BENCH's routine follows the standard backtracking algorithm, so it is likely to look much like the versions published for the HP-41 and HP-42S.
  Its result, 876 queen placements tried before the first solution, is the known benchmark answer and is how the routine was checked.
- **REAL MATH** is based on the **Savage benchmark**, an old floating-point accuracy test that applies functions and their inverses over and over.
  BENCH extends the chain to many more functions.
- **SOLVER** and **INTEGRATOR** use textbook examples: x³ − 2x − 5 = 0 (Newton's classic example), cos x = x,
  the integral of e^(−x²), and the integral of 4/(1+x²) from 0 to 1, which is π.
- **3D SURFACE** removes hidden lines with the classic *floating horizon* method.
- **SPIRO** draws a standard hypotrochoid (the spirograph curve), here by repeated complex-number rotation.

**Made for BENCH:** the program structure, the millisecond timing loop, the checksums and reference checks,
saving and restoring the calculator's settings, the screen detection (DM42, Plus42, Free42), the text drawing (including the double-size font)
and the results screen.

**The pixel font** (8 × 11 on the calculator, 5 × 7 in the results image) is based on `glcdfont.c` from the [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library).
29 of BENCH's 41 characters are identical to it. Most of the others are slightly different versions of the same letters, in the style of the classic
HD44780 LCD font, and the ✓ and ✗ symbols were drawn for BENCH. The Adafruit GFX Library is under this licence:

```
Software License Agreement (BSD License)

Copyright (c) 2012 Adafruit Industries.  All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

- Redistributions of source code must retain the above copyright notice,
  this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

**Looked up online, but not used as program code:** the listing format of [DM42EncoderDecoder](https://github.com/rudibr/DM42EncoderDecoder);
published DM42 timings from the HP Museum forum (only to estimate the running time before BENCH had been run on a DM42);
the [Free42 version history](https://thomasokken.com/free42/history.html), for when `WIDTH` and `HEIGHT` were added;
and the [DM42 user manual](https://technical.swissmicros.com/dm42/doc/dm42_user_manual), for `GrMod`, `ResX` and `ResY`.

**Thanks to:** Thomas Okken for [Free42](https://thomasokken.com/free42/) and [Plus42](https://thomasokken.com/plus42/),
which BENCH was tested in, SwissMicros for the DM42, and [folkdeath95](https://forum.swissmicros.com/memberlist.php?mode=viewprofile&u=9394) on the SwissMicros forum for the DM42n measurements, and tangent on the SwissMicros forum for the feedback that led to the fixed workload and the scores in 1.2.0.

## Version history

- **1.2.5** (2026-12-07): works when the `REGS` variable has been deleted (it used to stop with NONEXISTENT); `REGS` is deleted again at the end.
- **1.2.4** (2026-12-07): fixes "Insufficient Memory" on a second run on the DM42. The font matrix `"BF"` is released before it is deleted at the end,
  and every run starts by shrinking any old `"BF"`, deleting variables an interrupted run left behind, and restoring the registers from an old `BREGS`.
- **1.2.3** (2026-12-07): larger text: an 8 × 11 font (the 5 × 7 font scaled 1.5×) everywhere, with the title and score in bold at the same size.
  The scale keys are now **1** (linear) and **2** (log), because F1 opens the help on a DM42. New layout: the version is in the title line,
  CALCULATION and GRAPHICS are on their own line, and the bars are 144 pixels wide.
- **1.2.2** (2026-12-07): on the results screen, F1 shows the bars on a logarithmic scale (with labels 1 … 1M and dotted gridlines) and F2 on the linear scale; any other key finishes.
- **1.2.1** (2026-12-07): two bars per test: a grey dotted bar for the reference DM42 on batteries above a black bar for this run, on the same time scale.
  After the first block, faster devices add single iterations instead of whole blocks, so a DM42 on USB no longer takes longer than on batteries.
  The score reference is now the author's DM42 on batteries measured with v1.2.0.
- **1.2.0** (2026-12-07): fixed work per test, sized to about 2 minutes on a DM42 on batteries; faster devices repeat it until each test has run for at least 10 s.
  Results in milliseconds per iteration (MS/ITER) with an iteration count, a score (DM42 on batteries = 1000) split into CALCULATION and GRAPHICS,
  and the real run time. The result message is now `SCORE … (n/10)`. `"BRES"` has four columns. Suggested by tangent on the SwissMicros forum.
- **1.1.10** (2026-12-06): the DM42n measurements credited to folkdeath95 on the SwissMicros forum. The program itself changes only in its version number.
- **1.1.9** (2026-12-06): contributed DM42n measurements (battery and USB) added to the measured results. The program itself changes only in its version number.
- **1.1.8** (2026-12-06): a "How BENCH was made, and credits" section in the README, including the Adafruit GFX Library licence for the font.
  The listing's font section names the font's source. The program itself is otherwise unchanged.
- **1.1.7** (2026-12-06): Plus42 on an iPhone 18 Pro added to the measured results. The program itself changes only in its version number.
- **1.1.6** (2026-12-06): measured results ordered from slowest to fastest (Web42 before Plus42). The program itself changes only in its version number.
- **1.1.5** (2026-12-06): new Web42 measurement, now 10/10 at about native Plus42 speed. The program itself changes only in its version number.
- **1.1.4** (2026-12-06): new measured results, all made with v1.1.3. The program itself changes only in its version number.
- **1.1.3** (2026-12-06): the web calculator is now called by its name, Web42, in the README and the results table. The program itself changes only in its version number.
- **1.1.2** (2026-12-06): measured results from the author's DM42 and Windows PC added to the README. The program itself changes only in its version number.
- **1.1.1** (2026-12-06): an animated GIF of a run added to the README. The program itself changes only in its version number.
- **1.1.0** (2026-12-06): Plus42 now shows the same graphics screens as the DM42. BENCH sets its display to 30 × 67 with `SETDS` for the run and restores the size at the end.
- **1.0.0** (2026-12-06): first release.

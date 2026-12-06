# Free42-BENCH

**Version 1.1.10**

A benchmark and graphics showcase for the SwissMicros DM42 (Free42).
It times ten tests, in milliseconds, that cover most of the calculator's function groups, checks each result against a reference value,
and shows everything on the DM42's full 400 × 240 pixel graphics screen.

![BENCH running](img/bench-run.gif)

*BENCH running in Plus42 in DM42 mode, with the drawing slowed to about DM42 speed.*

| Spiro | 3D surface | Results |
|---|---|---|
| ![Spiro](img/spiro.png) | ![3D surface](img/3d-surface.png) | ![Results](img/results.png) |

*(Screenshots from Plus42 in DM42 mode in a browser. The times are that PC's, not a DM42's.)*

## Measured results

![Measured BENCH results](img/measured-results.png)

The DM42, Windows 11 PC (a Lenovo X1) and iPhone 18 Pro measurements are **the author's own, made on his own devices**. The DM42n measurements were contributed by [folkdeath95](https://forum.swissmicros.com/memberlist.php?mode=viewprofile&u=9394) on the SwissMicros forum. Thank you!
Times on other calculators and PCs will differ.

| Where | Total | Pass | BENCH version |
|---|---:|:---:|:---:|
| DM42, battery | 21,203.33 ms | 10/10 | 1.1.3 |
| DM42, USB power | 9,325.67 ms | 10/10 | 1.1.3 |
| DM42n, battery (by folkdeath95) | 8,741.67 ms | 10/10 | 1.1.7 |
| DM42n, USB power (by folkdeath95) | 2,943.75 ms | 10/10 | 1.1.7 |
| [Web42](https://rudibr.github.io/DM42EncoderDecoder/calc.html) on Windows 11 | 211.53 ms | 10/10 | 1.1.3 |
| Plus42 on Windows 11 | 208.52 ms | 10/10 | 1.1.3 |
| Plus42 on iPhone 18 Pro | 31.02 ms | 10/10 | 1.1.6 |

All seven pass 10/10. The DM42n is about 2.4× faster than the DM42 on batteries and 3.2× faster on USB power. Web42 in the browser runs BENCH about as fast as the native Plus42 app on the same PC. Plus42 on the iPhone is the fastest, about 680× a DM42 on batteries.
Versions 1.1.3 to 1.1.10 have the same tests and reference values, so the times can be compared.

## Files

| File | |
|---|---|
| `BENCH.txt` | The program listing, with comments. It encodes with [DM42EncoderDecoder](https://rudibr.github.io/DM42EncoderDecoder/) with no errors. The encoder shows three "Plus42 only" warnings, for `GETDS` and `SETDS`; these only run on Plus42, never on a DM42. |
| `BENCH.raw` | The encoded program (4664 bytes), ready to copy to the DM42. |

## Running it

1. Copy `BENCH.raw` to the DM42 (USB disk mode) and load it with **SETUP → File → Load Program**,
   or encode `BENCH.txt` yourself.
2. `XEQ "BENCH"`.
3. The program draws the Spiro and 3D screens, then fills in the results table one test at a time.
   When the table is done, it plays a short tune and waits for a key.
4. Press any key. The calculator goes back to the normal display, with `T=… MS n/10` in ALPHA and the total time in milliseconds in X.
   The per-test results are left in the 10 × 2 matrix `"BRES"`, with milliseconds in column 1 and pass = 1 / fail = 0 in column 2.

### DM42, Plus42 and Free42

BENCH checks which calculator it is running on before it draws anything:

- **DM42:** `STO "GrMod"` switches to 400 × 240, and BENCH confirms the resolution from `"ResX"`/`"ResY"`.
- **Plus42:** BENCH reads the display size with `GETDS` and uses `SETDS` to set it to 30 × 67 characters (401 × 240 pixels).
  It then shows the same screens as on the DM42, and puts your display size back when you press a key at the end.
- **Free42 on a PC (131 × 16, and no `GETDS`):** text mode. The same ten tests run and are timed in the same way, but there is no title screen,
  pictures or results table, and the program doesn't wait for a key at the end. The result is in ALPHA, X and `"BRES"`.
  If printing is on (`PRON`), each test's line is also printed, for example `8 QUEENS 8.62 MS OK`.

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

Free42's `TIME` only counts in hundredths of a second. To get usable millisecond figures on fast machines,
each test runs again and again until at least 0.5 s has passed, and its time is the elapsed time divided by the number of runs.
On a DM42 most tests already take longer than that, so they run once. On a PC emulator each test runs hundreds of times.
Each test's checksum is compared with a reference value, which is exact for the integer tests
and within a small relative tolerance for the others. A ✓ or ✗ is shown on that test's row.
The bars show each test's time relative to the slowest one.
The total is the sum of the per-run times. It doesn't include the drawing of the results screen or the pauses.

All text on the graphics screen comes from a 5 × 7 font built into the program and drawn with `AGRAPH`.
The title uses the same font at double size.

## Running time

The goal is well under a minute on a DM42 running on batteries.
On the author's DM42 the tests take about 21 s on batteries and about 9.3 s on USB power (see [Measured results](#measured-results)).
The whole run, including the pictures and the results screen, stays well under a minute.
If the 3D or Spiro screens draw slower than expected, lower the point count `1100` in test 1 or the line count `0.02` (21 lines) in test 2.
Changing a test changes its checksum, so update its reference value (labels 71–80) to match.

## What it changes and restores

- It saves `REGS` (registers and SIZE) to a variable `BREGS` and restores it at the end. It uses SIZE 600 while running.
- It restores the Σ-register pointer, the angle mode (DEG/RAD/GRAD), the date format (MDY/DMY/YMD) and flags 34/35.
- It runs with a local 4-level stack (`L4STK`), so it works in NSTK mode too. The stack contents aren't kept.
- It sets the curve-fit model to LINF.
- If you stop it partway (EXIT or R/S), nothing is restored and `BREGS` is left behind:
  `RCL "BREGS"` `STO "REGS"` gets your registers back, and `0` `STO "GrMod"` gets the normal display back.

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

**The 5 × 7 pixel font** is based on `glcdfont.c` from the [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library).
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
which BENCH was tested in, SwissMicros for the DM42, and [folkdeath95](https://forum.swissmicros.com/memberlist.php?mode=viewprofile&u=9394) on the SwissMicros forum for the DM42n measurements.

## Version history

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

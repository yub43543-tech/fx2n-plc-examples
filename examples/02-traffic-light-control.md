# 02 · Traffic-Light Control 交通信号灯控制

## 控制要求 Control requirements

A single two-direction crossing, repeating cycle (total 50 s):

| Phase | NS direction | EW direction | Duration |
|-------|--------------|--------------|----------|
| 1 | Green | Red | 20 s |
| 2 | Green flashing (0.5 s on/off) | Red | 3 s |
| 3 | Yellow | Red | 2 s |
| 4 | Red | Green | 20 s |
| 5 | Red | Green flashing | 3 s |
| 6 | Red | Yellow | 2 s |

A start switch (X0) enables the cycle; turning it off returns all lamps
to off after the current output scan (simple coursework version).

## I/O 分配表 I/O allocation

| Address | Device | Meaning |
|---------|--------|---------|
| X0 | SA | Run switch |
| Y0 | HL1 | NS green |
| Y1 | HL2 | NS yellow |
| Y2 | HL3 | NS red |
| Y3 | HL4 | EW green |
| Y4 | HL5 | EW yellow |
| Y5 | HL6 | EW red |

Internal devices: `M0` cycle-running flag; `T0–T4` phase timers
(100 ms base: K200 = 20 s, K30 = 3 s, K20 = 2 s); `M8013` is the FX2N
1 s clock special relay — here a 0.5 s flash is made with two timers,
or simply with `M8011` (10 ms) scaled — this example uses the built-in
**M8013 (1 s clock, 0.5 s ON / 0.5 s OFF)** directly for flashing.

## 梯形图讲解 Ladder explanation

The program is a chain of timers; each phase's end starts the next
timer, and the last timer resets the first (via M0 self-hold drop and
re-trigger). Lamp outputs are combinations of "phase active" flags:

```
M10 = phase 1 (NS green)      M13 = phase 4 (EW green)
M11 = phase 2 (NS flashing)   M14 = phase 5 (EW flashing)
M12 = phase 3 (NS yellow)     M15 = phase 6 (EW yellow)

Y0 (NS green)  = M10 OR (M11 AND M8013)
Y1 (NS yellow) = M12
Y2 (NS red)    = M13 OR M14 OR M15
Y3 (EW green)  = M13 OR (M14 AND M8013)
Y4 (EW yellow) = M15
Y5 (EW red)    = M10 OR M11 OR M12
```

## 指令表 Instruction list (phase chain excerpt)

```
; run flag
LD    X0
OR    M0
ANI   X1            ; X1 = stop pushbutton if fitted; omit if unused
OUT   M0

; phase 1: T0 times 20 s while M10 active
LD    M0
ANI   M13           ; not yet in second half
ANI   M11
ANI   M12
OUT   M10
LD    M10
OUT   T0  K200      ; 20 s
LD    T0
OUT   M11           ; enter flashing phase (held by next rung in full pgm)

; flashing phase: T1 times 3 s
LD    M11
OUT   T1  K30
LD    T1
OUT   M12

; yellow phase: T2 times 2 s
LD    M12
OUT   T2  K20
LD    T2
OUT   M13           ; switch to EW green, and M10 drops via ANI M13
...                 ; phases 4-6 mirror phases 1-3 with T3, T4, T5
LD    T5            ; end of phase 6
RST-style reset of the chain -> M10 restarts (see note)
```

> Note: in the full GX Works2 program each phase flag is written with
> `SET` when entered and `RST` when the next phase starts, which keeps
> exactly one flag on at a time. The excerpt above shows the timing
> chain; the lamp rungs follow the table in the explanation section.

## 关键指令 Key instructions

| Instruction | Role here |
|-------------|-----------|
| `OUT T K…` | On-delay timer; base 100 ms for T0–T199 on FX2N |
| `M8013` | Special relay: 1 s clock pulse for lamp flashing |
| `SET / RST` | Clean one-hot phase flags |
| `ANI` | Prevents the first half-cycle re-triggering while phase 4 runs |

**Common pitfall.** Writing the flash as `Y0 = M11` alone gives a solid
green for 3 s. The flashing behaviour only appears when the phase flag
is ANDed with a clock relay such as M8013.

# 01 · Motor Start/Stop with Interlock 电机启停与互锁控制

## 控制要求 Control requirements

Two motors (M1, M2) drive two conveyors that feed the same hopper, so
they must **never run at the same time**:

- Press SB1 → M1 starts and keeps running (self-holding).
- Press SB2 → M2 starts and keeps running.
- If one motor is running, the start button of the other is ignored
  (electrical interlock in software).
- Press SB0 (stop) → both motors stop.
- A thermal overload contact (FR) opening stops both motors.

## I/O 分配表 I/O allocation

| Address | Device | Meaning |
|---------|--------|---------|
| X0 | SB0 (NC contact) | Stop button (wired NC, program uses NO logic) |
| X1 | SB1 (NO) | Start M1 |
| X2 | SB2 (NO) | Start M2 |
| X3 | FR (NC contact) | Thermal overload relay |
| Y0 | KM1 | Contactor, motor 1 |
| Y1 | KM2 | Contactor, motor 2 |

> Wiring note: stop and overload contacts are wired **normally closed**
> so that a broken wire fails safe (motor stops). The program therefore
> tests them with `LD` (NO instruction), not `LDI`.

## 梯形图讲解 Ladder explanation

```
Rung 1 (M1):  X1 (start) OR Y0 (self-hold), in series with X0 (stop),
              X3 (overload) and the NC contact of Y1 (interlock).
Rung 2 (M2):  X2 (start) OR Y1 (self-hold), in series with X0, X3 and
              the NC contact of Y0 (interlock).
```

The self-holding branch keeps the coil energised after the start button
is released; the cross-connected NC contacts (Y1 in rung 1, Y0 in rung 2)
implement the interlock — a running motor electrically blocks the other.

## 指令表 Instruction list

```
; --- Motor 1 ---
LD    X1          ; start M1
OR    Y0          ; self-holding contact
ANI   Y1          ; interlock: M2 must be off
AND   X0          ; stop button (NC wired, healthy = ON)
AND   X3          ; overload relay (NC wired, healthy = ON)
OUT   Y0

; --- Motor 2 ---
LD    X2          ; start M2
OR    Y1          ; self-holding contact
ANI   Y0          ; interlock: M1 must be off
AND   X0
AND   X3
OUT   Y1
```

## 关键指令 Key instructions

| Instruction | Role here |
|-------------|-----------|
| `LD / OR / AND` | Series/parallel contact logic |
| `ANI` | Normally-closed contact of the other motor's coil → interlock |
| `OUT` | Coil output; the coil's own contact provides self-holding |

**Discussion.** The same behaviour can be written with `SET`/`RST`
(start sets the coil, stop resets it). The self-holding form is preferred
in coursework because the output state is recomputed every scan and is
easier to trace in monitor mode; the SET/RST form is more compact when
one coil is driven from many places.

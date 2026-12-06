# 03 · Liquid-Level Tank Control 液位控制（水箱自动补水）

## 控制要求 Control requirements

A supply tank must be kept between a low level and a high level:

- Level falls below **low switch** → inlet pump starts filling.
- Level reaches **high switch** → pump stops.
- Between the switches the pump keeps its previous state
  (**hysteresis** — this is what stops the pump chattering on/off at a
  single threshold).
- Level falls below the **dry-run switch** (below low) → pump is
  forbidden to run, dry-run alarm lamp + buzzer on.
- Level rises above the **overflow switch** (above high) → pump stops
  immediately and overflow alarm is raised.
- Manual/auto selector: in manual mode, pushbuttons start/stop the pump
  directly (dry-run and overflow protection still apply).

## I/O 分配表 I/O allocation

| Address | Device | Meaning |
|---------|--------|---------|
| X0 | SL1 | Dry-run level switch (ON = water present above dry level) |
| X1 | SL2 | Low level switch (ON = level ≥ low) |
| X2 | SL3 | High level switch (ON = level ≥ high) |
| X3 | SL4 | Overflow switch (ON = overflow!) |
| X4 | SA | Manual (ON) / Auto (OFF) selector |
| X5 | SB1 | Manual start |
| X6 | SB2 | Manual stop |
| Y0 | KM | Inlet pump contactor |
| Y1 | HL | Dry-run alarm lamp |
| Y2 | HA | Alarm buzzer |

## 梯形图讲解 Ladder explanation

The auto-mode fill request is a **self-holding flag M0**:

- `SET M0` when level is below low (`X1` OFF) in auto mode.
- `RST M0` when level reaches high (`X2` ON).
- Between the two switches neither SET nor RST fires, so M0 keeps its
  state — the hysteresis band is the distance between SL2 and SL3.

The pump output is then:

```
Y0 = [ (auto AND M0) OR (manual AND manual-run-flag) ]
     AND X0        (dry-run OK)
     AND NOT X3    (no overflow)
```

Alarms are direct: dry-run lamp `Y1 = NOT X0`; overflow also sets an
alarm flag M1 (lamp rung mirrors Y1's pattern).

## 指令表 Instruction list

```
; --- auto fill request with hysteresis (auto mode: X4 = OFF) ---
LDI   X4
ANI   X1            ; below low level
SET   M0            ; request filling
LD    X2            ; reached high level
RST   M0            ; stop requesting

; manual run flag
LD    X4
AND   X5            ; manual start
SET   M2
LD    X6            ; manual stop
RST   M2

; pump output with protections
LD    M0
ANI   X4            ; auto contribution: M0 AND auto
LD    M2
AND   X4            ; manual contribution: M2 AND manual
ORB
AND   X0            ; dry-run protection
ANI   X3            ; overflow protection
OUT   Y0

; alarms
LDI   X0
OUT   Y1            ; dry-run lamp
LD    X3
OUT   M1            ; overflow alarm flag
LDI   X0            ; dry-run active
OR    M1            ; or overflow active
OUT   Y2            ; buzzer on for either alarm
```

## 关键指令 Key instructions

| Instruction | Role here |
|-------------|-----------|
| `SET / RST` | Two-threshold (hysteresis) state memory |
| `ORB` | OR of two series blocks (auto branch / manual branch) |
| `LDI` | Start a rung with a normally-closed contact |
| Protection contacts in series with `OUT` | Guarantees protections override every mode |

**Design point.** Protections (X0, X3) are placed **after** the mode
selection, in series with the coil itself, so no mode — auto, manual, or
a programming mistake in either branch — can run the pump dry or
overflow the tank. Safety conditions belong at the output, not inside
one branch.

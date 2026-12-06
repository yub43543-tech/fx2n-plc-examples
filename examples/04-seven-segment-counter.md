# 04 · 7-Segment Display Counter 七段数码管计数显示

## 控制要求 Control requirements

Count parts passing a photoelectric sensor and show the count on a
single-digit 7-segment display (0–9, then wrap to 0):

- Each part pulse (X0) increments the counter by 1.
- The current count is decoded to 7-segment code and output on Y0–Y6.
- A reset button (X1) returns the count to 0.
- A second part of the exercise repeats the display update using data
  register arithmetic (`INC D0`, compare with 10, `MOV` reset) instead
  of a hardware counter, to compare the two styles.

## I/O 分配表 I/O allocation

| Address | Device | Meaning |
|---------|--------|---------|
| X0 | SQ | Photoelectric sensor (part present) |
| X1 | SB | Reset button |
| Y0–Y6 | LED a–g | 7-segment display segments (via SEGD decode) |
| C0 | — | Counter, preset K10 (counts 0–9 then resets itself) |
| D0 | — | Data register holding the count (register version) |

## 梯形图讲解 Ladder explanation

**Version A — counter + SEGD.** `C0` counts X0 rising edges. The
counter's current value is copied to a register and decoded by the
applied instruction `SEGD`, which converts a 4-digit hex/BCD source
into 7-segment drive data for the low digit; here only the units digit
(0–9) is wired to Y0–Y6. When C0 reaches its preset K10 it resets, so
the display wraps 9 → 0.

**Version B — register arithmetic.** On each X0 rising edge
(differentiated with `PLS`/edge contact), `INC D0` adds one. A compare
`LD= D0 K10` triggers `MOV K0 D0` to wrap the value, and the same
`SEGD D0 K2Y0` rung drives the display. Version B is the pattern used
when the count must also feed arithmetic (totals, batch sizes, rates).

## 指令表 Instruction list

```
; ---------- Version A: counter ----------
LD    X1
RST   C0            ; manual reset
LD    X0
OUT   C0  K10       ; count to 10, self-resetting at preset
LD    M8000         ; RUN monitor (always ON while PLC runs)
MOV   C0  D10       ; copy current count
SEGD  D10 K2Y0      ; decode low digit -> segment outputs
```

`K2Y0` addresses the bit-device group Y0–Y7; only Y0–Y6 are wired to
segments a–g, Y7 is spare.

```
; ---------- Version B: register arithmetic ----------
LD    X0
PLS   M0            ; one-shot on rising edge
LD    M0
INC   D0            ; D0 = D0 + 1
LD=   D0  K10
MOV   K0  D0        ; wrap 10 -> 0
LD    M8000
SEGD  D0  K2Y0
LD    X1
MOV   K0  D0        ; reset button clears register version too
```

## 关键指令 Key instructions

| Instruction | Role here |
|-------------|-----------|
| `OUT C0 K10` | 16-bit up counter, self-reset at preset |
| `MOV` | Copy counter value / load constants into registers |
| `INC` | Register increment (arithmetic on D registers) |
| `PLS` | Rising-edge one-shot so one part = one count |
| `LD=` | Compare contact (D0 equals K10) |
| `SEGD` (FNC 72) | Hex/BCD → 7-segment decode to bit-device group `K2Y0` |
| `M8000` | RUN monitor special relay — enables display refresh every scan |

**Common pitfall.** Without the `PLS` one-shot in version B, `INC D0`
executes on **every scan** while the sensor is covered — a part sitting
in front of the sensor for 100 ms would add hundreds of counts. Edge
differentiation is what ties the arithmetic to events instead of scans.

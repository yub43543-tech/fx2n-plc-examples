# Mitsubishi FX2N PLC Examples

Worked examples for the **Mitsubishi FX2N** PLC, collected from my PLC
coursework in industrial automation (I/O allocation, control logic,
wiring considerations, ladder diagrams, arithmetic and display
functions). Each example follows the same engineering workflow:

1. **Control requirements** — what the machine must do, stated precisely
2. **I/O allocation table** — every input/output assigned before coding
3. **Ladder-logic explanation** — rung by rung
4. **Instruction list (STL/mnemonic)** — the same program in text form
5. **Key instructions** — the FX2N instructions the example teaches

| # | Example | Main concepts |
|---|---------|---------------|
| 01 | [Motor start/stop with interlock](examples/01-motor-start-stop-interlock.md) | Self-holding circuit, interlocking, SET/RST vs. coil |
| 02 | [Traffic-light control](examples/02-traffic-light-control.md) | Timers (T0–T199, 100 ms base), sequential timing, step logic |
| 03 | [Liquid-level tank control](examples/03-liquid-level-control.md) | Level switches, hysteresis, pump/valve control, alarms |
| 04 | [7-segment display counter](examples/04-seven-segment-counter.md) | Counters, BCD, SEGD decode, arithmetic (INC/ADD) |

## Conventions used in this repo

- Addresses follow FX2N conventions: inputs `X0–X7, X10…` (octal),
  outputs `Y0–Y7, Y10…` (octal), auxiliary relays `M`, timers `T`,
  counters `C`, data registers `D`.
- Timer bases on FX2N: `T0–T199` are 100 ms, `T200–T245` are 10 ms.
  A preset of `K50` on T0 therefore means 5.0 s.
- Instruction lists use the standard FX mnemonic set (`LD`, `ANI`,
  `OUT`, `SET`, `RST`, `ANB`, `ORB`, parallel branches shown with
  `MPS/MRD/MPP` where needed).
- Programs are written to be entered in GX Developer / GX Works2 and
  simulated before being downloaded to real hardware.

## Safety note

These are teaching examples. Anything connected to a real motor, pump,
or heater needs its own hard-wired safety chain (emergency stop,
overload protection) that does not depend on the PLC program.

## 中文说明

本仓库整理了我在 PLC 课程学习中完成的三菱 FX2N 系列例程，涵盖
I/O 分配、控制逻辑、梯形图设计、定时器/计数器应用、算术运算与
数码管显示等内容。每个例程都按"控制要求 → I/O 分配表 → 梯形图
讲解 → 指令表 → 关键指令"的工程流程组织，可直接在 GX Works2 中
录入并仿真。例程仅用于教学，真实设备必须另设独立于 PLC 程序的
硬件安全回路。

## License

MIT

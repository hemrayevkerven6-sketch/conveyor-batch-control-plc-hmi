# Project Status

## Environment

- **CODESYS Development System:** V3.5 SP22 Patch 4
- **Language:** Ladder Diagram (LD)
- **PLC:** CODESYS Control Win V3 x64 — software PLC on a laptop; no physical controller
- **Visualization:** CODESYS Visualization, screen `main_HMI`, WebVisu
- **Simulator:** Factory I/O v2.5.10 (Unlicensed)

## Verified in CODESYS online mode

- [x] Build completed with **0 errors**.
- [x] Program in **RUN**.
- [x] `Run_Command` self-holding (latching).
- [x] Motor driven by `Run_Command`.
- [x] `Product_Count` increases on `Product_Sensor` pulses: **0 → 1 → 2**.
- [x] **RUNNING** and **BATCH FULL** lamps in the HMI.
- [x] **START**, **STOP**, and **RESET** buttons set to **Tap**.

## Factory I/O

- Scene built in **Factory I/O v2.5.10 (Unlicensed)**: **6 m conveyor**, **photoelectric sensor**, **box emitter**.
- Planned integration interface: **Modbus TCP**.

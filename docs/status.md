# Project Status

## Environment

- **CODESYS Development System:** V3.5 SP22 Patch 4
- **Language:** Ladder Diagram (LD)
- **PLC:** CODESYS Control Win V3 x64 — software PLC on a laptop; no physical controller
- **Visualization:** CODESYS Visualization, screen `main_HMI`, WebVisu
- **Simulator:** Factory I/O v2.5.10

## Verified in CODESYS online mode

- [x] Build completed with **0 errors, 0 warnings** — *Ready for download*.
- [x] Program in **RUN**.
- [x] `Run_Command` self-holding (seal-in).
- [x] `Conveyor_Motor` driven by `Run_Command`.
- [x] `Product_Count` increases on `Product_Sensor` pulses: **0 → 1 → 2**.
- [x] **RUNNING** and **BATCH FULL** indication in the HMI.
- [x] **START**, **STOP**, and **RESET** buttons on **Tap**.
- [x] Full batch cycle verified: count to **30**, motor stop, red **BATCH FULL** lamp, reset with **RESET**, and start of the next batch with **START**.

## Not verified

- [ ] Connection to **Factory I/O**.

## Factory I/O

- Scene built in **Factory I/O v2.5.10**: **6 m conveyor**, **photoelectric sensor**, **box emitter** (scene not saved).
- Connection to CODESYS: **not completed**.
- Not done: CODESYS driver or **Modbus TCP** connection, mapping of `Product_Sensor` and `Conveyor_Motor`, and a full test with the simulator.

## Next steps

1. Connect Factory I/O through the CODESYS driver or Modbus TCP.
2. Map `Product_Sensor` and `Conveyor_Motor` between Factory I/O and `PLC_PRG`.
3. Test with the simulator and update this section.

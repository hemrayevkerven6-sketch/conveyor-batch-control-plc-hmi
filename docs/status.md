# Project Status

This page separates what was confirmed in CODESYS from what remains untested or incomplete.

## Environment

- **CODESYS Development System:** V3.5 SP22 Patch 4
- **Language:** Ladder Diagram (LD)
- **PLC:** CODESYS Control Win V3 x64 — software PLC on a laptop; no physical controller
- **Visualization:** CODESYS Visualization, screen `main_HMI`, WebVisu
- **Simulator:** Factory I/O v2.5.10 (Unlicensed)

## Tested in CODESYS online mode

- [x] Build completed with **0 errors**.
- [x] Program in **RUN**.
- [x] `Run_Command` self-holding (latching).
- [x] Motor driven by `Run_Command`.
- [x] `Product_Count` increases on `Product_Sensor` pulses: **0 → 1 → 2**.
- [x] **RUNNING** and **BATCH FULL** lamps in the HMI.
- [x] **START**, **STOP**, and **RESET** buttons set to **Tap**.

## Not tested

- [ ] Full cycle of **30 products** with motor stop and red lamp.
- [ ] **RESET** during a full cycle.
- [ ] Connection with **Factory I/O**.

## Factory I/O

Status: **connection planned (Modbus TCP), not completed**.

- Scene built: **6 m conveyor**, **photoelectric sensor**, **box emitter**.
- Factory I/O version: **v2.5.10 (Unlicensed)**.
- The connection to CODESYS was **not made**.
- Reason: the trial version expired, the scene was not saved, and the CODESYS driver was not found in the list.

No Factory I/O I/O mapping, driver configuration, or full test with the simulator was completed.

## Next steps

1. Verify the full 30-product cycle, including motor stop when the batch is full and red lamp indication.
2. Verify RESET during a full cycle.
3. Recreate/save the Factory I/O scene and connect it to CODESYS using the CODESYS driver or Modbus TCP.
4. Map `Product_Sensor` and `Conveyor_Motor` to the simulator tags and test the complete loop.
5. Update this status page with the new results after those tests are performed.

> Status statement: the PLC logic and HMI were verified only to the extent listed above. The Factory I/O connection was not completed.

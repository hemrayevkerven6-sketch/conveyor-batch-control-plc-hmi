# PLC Logic Summary — `PLC_PRG`

Short engineering reference for the Ladder Diagram program. The full rung-by-rung documentation is in [`README.md`](README.md).

## Program blocks and signals

| Signal | Direction | Description |
| --- | --- | --- |
| `Start_PB` | HMI input | START button, momentary (Tap) |
| `Stop_OK` | HMI / permission | `TRUE` by default; STOP Tap FALSE sets it `FALSE` |
| `Reset_PB` | HMI input | RESET button, momentary (Tap) |
| `Product_Sensor` | process input | Photoelectric sensor signal |
| `Sensor_Trigger` | internal | One-scan pulse on the rising edge of `Product_Sensor` |
| `Run_Command` | internal | Latched run command |
| `Product_Count` | internal / HMI | Up-counter value (`WORD`) |
| `Batch_Full` | internal / HMI | Batch-complete flag |
| `Conveyor_Motor` | process output | Motor command |
| `Green_Lamp` | HMI lamp | RUNNING indication |
| `Red_Lamp` | HMI lamp | BATCH FULL indication |
| `Batch_Limit` | constant | Preset batch size = `30` |

## Boolean and counter logic

```text
1) Run_Command    := Stop_OK AND (Start_PB OR Run_Command)
2) Conveyor_Motor := Run_Command AND NOT Batch_Full
3) Sensor_Trigger := R_TRIG(Product_Sensor)
4) Product_Counter (CTU):
       CU    := Sensor_Trigger
       RESET := Reset_PB
       PV    := Batch_Limit (30)
       Q     -> Batch_Full
5) Green_Lamp     := Conveyor_Motor
6) Red_Lamp       := Batch_Full
7) Batch_Full     : reset coil (R) driven by Reset_PB
```

## Intended behavior

1. With `Stop_OK = TRUE`, pressing START sets `Run_Command` and the seal-in contact keeps it set.
2. `Conveyor_Motor` is enabled while `Run_Command` is set and `Batch_Full` is not set.
3. Each rising edge of `Product_Sensor` produces `Sensor_Trigger`, which increments `Product_Counter`.
4. `Product_Count` shows the current count. `Batch_Limit` sets the target count to 30.
5. When the counter reaches the preset, `Batch_Full` is set, the motor rung is disabled, and `Red_Lamp` is indicated by `Batch_Full`.
6. STOP through `Stop_OK` breaks the `Run_Command` circuit.
7. RESET clears the counter and resets `Batch_Full`.

## Verification in CODESYS online mode

- build with 0 errors, 0 warnings;
- application in RUN;
- `Run_Command` self-holding;
- motor driven by `Run_Command`;
- `Product_Count` increments on `Product_Sensor` pulses: `0 → 1 → 2`;
- RUNNING and BATCH FULL lamps in the HMI;
- START, STOP, and RESET set to Tap;
- full batch cycle: count to 30, motor stop, red BATCH FULL lamp, reset with RESET, and start of the next batch with START.

Not verified: connection to Factory I/O. Next step: connect Factory I/O through the CODESYS driver or Modbus TCP and test with the simulator.

See [`docs/status.md`](../docs/status.md).

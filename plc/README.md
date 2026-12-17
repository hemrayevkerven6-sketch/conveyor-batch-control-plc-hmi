# PLC Logic — `PLC_PRG`

The PLC program is written in **Ladder Diagram (LD)** in **CODESYS V3.5 SP22 Patch 4** and runs on the software PLC **CODESYS Control Win V3 x64**. All logic is contained in the program `PLC_PRG`.

> The original CODESYS `.project` file is not included in this repository because it may contain local paths or credentials. The complete logic, variables, and HMI settings are documented in this repository and shown in the screenshots in [`docs/screenshots/`](../docs/screenshots/).

---

## Variables

| Name | Type | Initial value | Purpose |
| --- | --- | --- | --- |
| `Start_PB` | `BOOL` | `FALSE` | START button, Tap |
| `Stop_OK` | `BOOL` | `TRUE` | Permission to run; STOP is Tap with **Tap FALSE** enabled |
| `Reset_PB` | `BOOL` | — | RESET button, Tap |
| `Product_Sensor` | `BOOL` | — | Photoelectric sensor input |
| `Run_Command` | `BOOL` | — | Run command, held by self-holding (latching) |
| `Sensor_Trigger` | `BOOL` | — | Rising-edge pulse from `Product_Sensor` |
| `Batch_Full` | `BOOL` | — | Batch complete |
| `Product_Count` | `WORD` | — | Current number of products |
| `Batch_Limit` | `WORD` | `30` | Products per batch |
| `Conveyor_Motor` | `BOOL` | — | Conveyor motor output |
| `Green_Lamp` | `BOOL` | — | RUNNING lamp |
| `Red_Lamp` | `BOOL` | — | BATCH FULL lamp |

---

## Rungs

### Rung 1 — START/STOP self-holding

```text
Run_Command := Stop_OK AND (Start_PB OR Run_Command)
```

`Start_PB` sets `Run_Command`, and the parallel `Run_Command` contact keeps it latched after START is released. `Stop_OK` is in series as a permission contact; when it is `FALSE`, the circuit is broken and `Run_Command` drops out. `Stop_OK` is initialized to `TRUE`.

### Rung 2 — Conveyor motor output

```text
Conveyor_Motor := Run_Command AND NOT Batch_Full
```

The motor is driven while `Run_Command` is active and `Batch_Full` is not set. When `Batch_Full` becomes `TRUE`, the normally closed `Batch_Full` contact opens and drops the motor output.

### Rung 3 — Sensor edge detection

```text
Sensor_Trigger := R_TRIG(Product_Sensor)
```

The `R_TRIG` block converts the level signal from `Product_Sensor` into a single rising-edge pulse. This gives one count pulse per product instead of counting continuously while the sensor is blocked.

### Rung 4 — Product counter

```text
Product_Counter (CTU):
    CU    = Sensor_Trigger
    RESET = Reset_PB
    PV    = Batch_Limit
    Q     -> Batch_Full
```

The up counter `Product_Counter` counts rising edges at `CU` (`Sensor_Trigger`). `Reset_PB` resets the counter. The preset value `PV` is `Batch_Limit` (`30`). When the count reaches the preset, output `Q` sets `Batch_Full`.

### Rung 5 — RUNNING lamp

```text
Green_Lamp := Conveyor_Motor
```

The green lamp output follows the conveyor motor output.

### Rung 6 — BATCH FULL lamp

```text
Red_Lamp := Batch_Full
```

The red lamp output follows `Batch_Full`.

### Rung 7 — Batch reset

```text
Reset coil (R) on Batch_Full by Reset_PB
```

`Reset_PB` resets `Batch_Full` with a reset coil, so the batch-full state can be cleared from the HMI.

---

## Logic summary table

| Condition | Result |
| --- | --- |
| `Stop_OK = FALSE` | `Run_Command = FALSE` (STOP breaks the self-holding circuit) |
| `Stop_OK = TRUE` and `Start_PB = TRUE` | `Run_Command = TRUE` |
| `Stop_OK = TRUE` and `Run_Command = TRUE` | `Run_Command` remains latched after `Start_PB` is released |
| `Run_Command = TRUE` and `Batch_Full = FALSE` | `Conveyor_Motor = TRUE`, `Green_Lamp = TRUE` |
| `Run_Command = TRUE` and `Batch_Full = TRUE` | `Conveyor_Motor = FALSE`, `Green_Lamp = FALSE` |
| Rising edge on `Product_Sensor` | One count pulse on `Sensor_Trigger`; `Product_Count` increments |
| `Batch_Full = TRUE` | `Red_Lamp = TRUE` |
| `Reset_PB = TRUE` | Counter reset and `Batch_Full` reset |

---

## Logic equations

```text
Run_Command     := Stop_OK AND (Start_PB OR Run_Command)
Conveyor_Motor  := Run_Command AND NOT Batch_Full
Sensor_Trigger  := R_TRIG(Product_Sensor)
Product_Counter : CTU (CU := Sensor_Trigger, RESET := Reset_PB, PV := Batch_Limit)
Batch_Full      := Product_Counter.Q
Green_Lamp      := Conveyor_Motor
Red_Lamp        := Batch_Full
Reset_PB        -> R (Batch_Full)
```

---

## Verification in CODESYS online mode

The implemented `PLC_PRG` logic was checked in CODESYS online mode: build with 0 errors, 0 warnings, RUN state, `Run_Command` self-holding, motor response to `Run_Command`, counting from `0 → 1 → 2` on sensor pulses, HMI lamps, and Tap button configuration.

The full batch cycle was also verified in CODESYS: count to 30, motor stop, red BATCH FULL lamp, reset with RESET, and start of the next batch with START.

Not verified: connection to Factory I/O. See [`docs/status.md`](../docs/status.md).

---

## Screenshots

- [`plc_declarations.jpg`](../docs/screenshots/plc_declarations.jpg) — `PLC_PRG` variable declarations.
- [`plc_schema_1_5.jpg`](../docs/screenshots/plc_schema_1_5.jpg) — ladder diagram, rungs 1–5.
- [`plc_online_rest.jpg`](../docs/screenshots/plc_online_rest.jpg) — online diagram, `Product_Count = 0`.
- [`plc_online_chain.jpg`](../docs/screenshots/plc_online_chain.jpg) — online diagram, rungs 2–7.
- [`plc_online_table.jpg`](../docs/screenshots/plc_online_table.jpg) — online variable table, `Product_Count = 2`.

# Automated Conveyor Control with HMI — CODESYS PLC and Ladder Diagram

Batch conveyor control: count to 30, stop, and reset from the operator panel. A CODESYS Ladder Diagram (LD) student project for batch control of a conveyor: self-holding start/stop, product counting up to a batch limit of 30, automatic motor stop and batch-full indication, operator reset from the HMI, and an operator panel (`main_HMI`).

> **Project status:** PLC logic and HMI verified in CODESYS online mode, including the full 30-product batch cycle. The Factory I/O connection was not completed. See [Status](#status).

---

## Task and where this logic is used

The project implements batch control for a conveyor line. A photoelectric sensor produces a pulse for each product passing on the conveyor. In the PLC logic, the counter counts these pulses; when the batch limit is reached, `Batch_Full` is set, the motor rung is disabled, and `BATCH FULL` is indicated on the HMI. The operator can reset the batch from the HMI and control the conveyor with START and STOP buttons.

The intended operating sequence is:

1. Press **START** — `Run_Command` latches on and the conveyor motor runs.
2. Each product passing the sensor increments `Product_Count`.
3. When the count reaches `Batch_Limit` (30), `Batch_Full` is set, the motor is switched off by the logic, and the red **BATCH FULL** lamp is indicated.
4. The operator checks the batch and presses **RESET** — the counter and `Batch_Full` are cleared.
5. Press **START** to run the next batch.

Batch control of this kind is used in:

- **Packaging** — boxes of 30.
- **Pharmaceuticals** — blisters and vials of a fixed count.
- **Logistics** — counting units until a container is full.

---

## Tools and versions

| Tool | Version / configuration | Role |
| --- | --- | --- |
| CODESYS Development System | V3.5 SP22 Patch 4 | Ladder Diagram programming, variable declarations, Build, Login, Start |
| Programming language | Ladder Diagram (LD) | PLC logic in `PLC_PRG` |
| PLC runtime | CODESYS Control Win V3 x64 (software PLC on a laptop) | Executes the program without a physical controller |
| Visualization | CODESYS Visualization — screen `main_HMI`, WebVisu | Operator panel: Button with Tap, Lamp, Rectangle with `%d` variable |
| Communication Settings / Gateway | Built into CODESYS | Finding and selecting the soft PLC (Scan Network), active path |
| Factory I/O | v2.5.10 | 3D simulator: 6 m conveyor, photoelectric sensor, box emitter. Scene built; connection to CODESYS not completed. |

Connecting Factory I/O to CODESYS through a driver or Modbus TCP is planned and not done. The logic and the HMI were verified in online mode in CODESYS.

---

## PLC logic (`PLC_PRG`)

The program is written in Ladder Diagram (LD). The rungs are listed below in order. The same logic and the variable table are documented in [`plc/README.md`](plc/README.md) and [`plc/logic_summary.md`](plc/logic_summary.md).

### Variables

| Name | Type | Initial value | Role |
| --- | --- | --- | --- |
| `Start_PB` | `BOOL` | `FALSE` | START button (Tap) |
| `Stop_OK` | `BOOL` | `TRUE` | Permission to run; STOP is Tap with **Tap FALSE** enabled |
| `Reset_PB` | `BOOL` | — | RESET button (Tap) |
| `Product_Sensor` | `BOOL` | — | Photoelectric sensor input |
| `Run_Command` | `BOOL` | — | Run command, held by self-holding (latching) |
| `Sensor_Trigger` | `BOOL` | — | Rising-edge pulse from `Product_Sensor` |
| `Batch_Full` | `BOOL` | — | Batch complete |
| `Product_Count` | `WORD` | — | Current product count |
| `Batch_Limit` | `WORD` | `30` | Batch size |
| `Conveyor_Motor` | `BOOL` | — | Conveyor motor output |
| `Green_Lamp` | `BOOL` | — | RUNNING lamp |
| `Red_Lamp` | `BOOL` | — | BATCH FULL lamp |

### Rungs

| Rung | Logic | Purpose |
| --- | --- | --- |
| 1 | `Run_Command := Stop_OK AND (Start_PB OR Run_Command)` | Self-holding START/STOP. `Stop_OK = FALSE` breaks the circuit. |
| 2 | `Conveyor_Motor := Run_Command AND NOT Batch_Full` | Motor runs while `Run_Command` is active and the batch is not full. |
| 3 | `Sensor_Trigger := R_TRIG(Product_Sensor)` | One pulse per product on the rising edge of the sensor. |
| 4 | `Product_Counter` (CTU): `CU = Sensor_Trigger`, `RESET = Reset_PB`, `PV = Batch_Limit`; `Q → Batch_Full` | Counts products and sets `Batch_Full` at the batch limit. |
| 5 | `Green_Lamp := Conveyor_Motor` | Green RUNNING lamp follows the motor output. |
| 6 | `Red_Lamp := Batch_Full` | Red BATCH FULL lamp follows `Batch_Full`. |
| 7 | Reset coil `(R)` on `Batch_Full` by `Reset_PB` | Resets the batch-full state from the operator panel. |

![PLC logic, rungs 1–5](docs/screenshots/plc_schema_1_5.jpg)

*Ladder diagram, rungs 1–5.*

---

## HMI (`main_HMI`)

The operator panel is built with CODESYS Visualization and uses the screen `main_HMI`. WebVisu is configured in the project. The controls are set up as follows:

| Element | Variable | Setting |
| --- | --- | --- |
| START button | `Start_PB` | Event **Tap**; both checkboxes off |
| STOP button | `Stop_OK` | Event **Tap**; **Tap FALSE** enabled |
| RESET button | `Reset_PB` | Event **Tap**; both checkboxes off |
| RUNNING lamp | `Green_Lamp` | Element **Lamp**; Background Image **Green** |
| BATCH FULL lamp | `Red_Lamp` | Element **Lamp**; Background Image **Red** |
| Counter | `PLC_PRG.Product_Count` | Element **Rectangle**; Text `%d`; Text variable `PLC_PRG.Product_Count` |

![main_HMI in CODESYS online mode](docs/screenshots/hmi_online.jpg)

*`main_HMI` in CODESYS online mode: RUNNING, BATCH FULL, counter showing 2, and the START/STOP/RESET buttons.*

More detail: [`hmi/README.md`](hmi/README.md).

---

## Errors and fixes

Ten problems were found during development and fixed. The complete table is in [`docs/errors_and_fixes.md`](docs/errors_and_fixes.md). It covers the inverted lamp contacts, Toggle versus Tap button behavior, the `Stop_OK` initial value, resetting `Batch_Full`, downloading to the HMI, starting the program and software PLC, recovery after a CODESYS editor crash, and writing to the CTU counter.

---

## Status

### Verified in CODESYS online mode

- Build completed with **0 errors, 0 warnings** — *Ready for download*.
- Program in **RUN**.
- `Run_Command` self-holding (seal-in).
- `Conveyor_Motor` driven by `Run_Command`.
- `Product_Count` increases on `Product_Sensor` pulses: **0 → 1 → 2**.
- **RUNNING** and **BATCH FULL** lamps in the HMI.
- **START**, **STOP**, and **RESET** buttons set to **Tap**.
- Full batch cycle: count to **30**, motor stop, red **BATCH FULL** lamp, reset with **RESET**, and start of the next batch with **START**.

### Not verified

- Connection to **Factory I/O**.

### Factory I/O

The scene was built in **Factory I/O v2.5.10**: a **6 m conveyor**, a **photoelectric sensor**, and a **box emitter** (scene not saved). The connection to CODESYS was **not completed** — connecting through the CODESYS driver or **Modbus TCP**, mapping `Product_Sensor` and `Conveyor_Motor`, and a full test with the simulator are planned and not done. See [`factory-io/README.md`](factory-io/README.md) and [`docs/status.md`](docs/status.md).

### Next steps

1. Connect Factory I/O through the CODESYS driver or Modbus TCP.
2. Map `Product_Sensor` and `Conveyor_Motor` between Factory I/O and `PLC_PRG`.
3. Test with the simulator and update this section.

---

## How to reproduce

1. Install **CODESYS Development System V3.5 SP22 Patch 4** and **CODESYS Control Win V3 x64**.
2. Create a standard CODESYS project with the software PLC and add a program `PLC_PRG` in **Ladder Diagram (LD)**.
3. Declare the variables from the [Variables](#variables) table, including `Stop_OK : BOOL := TRUE` and `Batch_Limit : WORD := 30`.
4. Enter the seven rungs from the [Rungs](#rungs) table.
5. Start the software PLC (**Start PLC**) and open **Communication Settings → Scan Network**; select the software PLC.
6. Use **Login with Download** so the current program is transferred to the PLC.
7. Use **Debug → Start** and confirm that the application is in **RUN**.
8. Add a Visualization named `main_HMI` and configure the buttons, lamps, and counter as described in [HMI](#hmi-main_hmi).
9. Open `main_HMI` in CODESYS online mode (or through WebVisu) and test START, STOP, RESET, sensor pulses, and the full batch cycle.
10. Factory I/O integration is a separate step: connect through the CODESYS driver or **Modbus TCP**. This step has **not been completed** in this project.

---

## Gallery

All screenshots are in [`docs/screenshots/`](docs/screenshots/).

| Screenshot | What it shows |
| --- | --- |
| <img src="docs/screenshots/hmi_online.jpg" width="420" alt="main_HMI panel online"> | `main_HMI` in CODESYS online mode: RUNNING, BATCH FULL, counter showing 2, and START/STOP/RESET buttons. |
| <img src="docs/screenshots/plc_online_table.jpg" width="420" alt="Online variable table with Product_Count = 2"> | Online variable table, `Product_Count = 2`. |
| <img src="docs/screenshots/plc_online_chain.jpg" width="420" alt="Online ladder diagram, rungs 2–7"> | Online ladder diagram, rungs 2–7. |
| <img src="docs/screenshots/plc_online_rest.jpg" width="420" alt="Online ladder diagram with Product_Count = 0"> | Online ladder diagram, `Product_Count = 0`. |
| <img src="docs/screenshots/plc_declarations.jpg" width="420" alt="PLC_PRG variable declarations"> | `PLC_PRG` variable declarations. |
| <img src="docs/screenshots/plc_schema_1_5.jpg" width="420" alt="Ladder diagram, rungs 1–5"> | Ladder diagram, rungs 1–5. |
| <img src="docs/screenshots/communication_settings.jpg" width="420" alt="Communication Settings with software PLC active"> | CODESYS Communication Settings, software PLC active. |
| <img src="docs/screenshots/build_result.jpg" width="420" alt="CODESYS build result with 0 errors, 0 warnings"> | Build result with 0 errors, 0 warnings — Ready for download. |
| <img src="docs/screenshots/factory_io_scene.jpg" width="420" alt="Factory I/O conveyor scene"> | Factory I/O scene with the conveyor, photoelectric sensor, and box emitter; connection to CODESYS not completed. |

---

## Author

**Kerven**

## License

MIT — see [`LICENSE`](LICENSE).

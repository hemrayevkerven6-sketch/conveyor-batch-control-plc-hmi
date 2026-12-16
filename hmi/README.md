# HMI — `main_HMI`

The operator panel is built with **CODESYS Visualization** and uses the screen `main_HMI`. WebVisu is configured as the web visualization target in the CODESYS project.

## Controls

| Element | Variable | Input event | Options | Function |
| --- | --- | --- | --- | --- |
| START | `Start_PB` | **Tap** | Both checkboxes off | Momentary start command; TRUE while pressed |
| STOP | `Stop_OK` | **Tap** | **Tap FALSE** enabled | Pressing sets `Stop_OK = FALSE`, which breaks the `Run_Command` circuit |
| RESET | `Reset_PB` | **Tap** | Both checkboxes off | Momentary reset of `Product_Counter` and `Batch_Full` |

### Why Tap / Tap FALSE matters

- **START** and **RESET** are momentary buttons. Setting them to **Tap** fixed the problem where a button behaved as a toggle instead of being momentary.
- **STOP** uses `Stop_OK`, which is initialized to `TRUE` as a run permission. Its button is set to **Tap** with **Tap FALSE** enabled, so pressing STOP sets the variable to `FALSE` and stops the conveyor instead of starting it.

## Lamps

| Lamp | Element type | Variable | Appearance |
| --- | --- | --- | --- |
| RUNNING | **Lamp** | `Green_Lamp` | Background Image **Green** |
| BATCH FULL | **Lamp** | `Red_Lamp` | Background Image **Red** |

`Green_Lamp` is driven by `Conveyor_Motor`. `Red_Lamp` is driven by `Batch_Full`.

## Counter

| Property | Value |
| --- | --- |
| Element | **Rectangle** |
| Text | `%d` |
| Text variable | `PLC_PRG.Product_Count` |
| Value type | `WORD` |

The counter displays the current product count. Writing a value such as `30` directly into the counter in online mode does not hold, because the CTU block overwrites it on each cycle; use sensor pulses (`Product_Sensor`) for testing.

## WebVisu

- Visualization manager: CODESYS Visualization.
- Screen: `main_HMI`.
- Web visualization target: **WebVisu**.
- The screenshot in this repository shows `main_HMI` in CODESYS online mode. Browser access through WebVisu was not independently recorded in the test notes.

## Screenshot

![main_HMI in CODESYS online mode](../docs/screenshots/hmi_online.jpg)

*`main_HMI` in CODESYS online mode: RUNNING, BATCH FULL, counter showing 2, and the START/STOP/RESET buttons.*

## Related documents

- [PLC logic](../plc/README.md)
- [Errors and fixes](../docs/errors_and_fixes.md)
- [Status](../docs/status.md)

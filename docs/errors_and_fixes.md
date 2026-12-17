# Errors and Fixes

The table records ten problems found while building and testing the CODESYS project, with the cause and the fix that was applied.

| # | Problem | Cause | Fix |
| --- | --- | --- | --- |
| 1 | Lamps lit the wrong way round | Inverted contact (`/`) in the lamp rungs | Removed the inversion (Green from `Conveyor_Motor`, Red from `Batch_Full`) |
| 2 | Button was not momentary | Toggle instead of Tap | Tap with variable |
| 3 | STOP started the conveyor instead of stopping it | `Stop_OK` without Tap FALSE | Tap FALSE on STOP |
| 4 | START did not work after launch | `Stop_OK` without initial `TRUE` | `Stop_OK : BOOL := TRUE` |
| 5 | Motor did not start after a batch | `Batch_Full` was not reset | R coil on `Batch_Full` by `Reset_PB` |
| 6 | HMI showed an old version | Program not downloaded | Login with Download, Start |
| 7 | HMI waited for a connection | Program not running | Debug → Start |
| 8 | No connection to the PLC | Soft PLC not running or not found | Start PLC, Scan Network, select the device |
| 9 | Project closed after a crash | CODESYS editor crash | Restore from RECOVERED, save a copy |
| 10 | A manually written 30 does not stay in the counter | CTU updates the value with its own logic | Test through the sensor (`Product_Sensor` pulses) |

## Notes

- The software PLC used in the project is **CODESYS Control Win V3 x64** on a laptop; no physical controller was used.
- Items 1–10 are issues encountered during development and the fixes applied.
- See [`status.md`](status.md) for verification results.

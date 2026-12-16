# Errors and Fixes

The table records ten problems found while building and testing the CODESYS project, with the cause and the fix that was applied.

| # | Problem | Cause | Fix |
| --- | --- | --- | --- |
| 1 | Lamp lit the wrong way round | Inverted contact in the lamp rungs | Inversion removed |
| 2 | Button was not momentary | Toggle instead of Tap | Set to Tap |
| 3 | STOP started instead of stopping | `Stop_OK` without Tap FALSE | Enabled Tap FALSE |
| 4 | START did not work after launch | `Stop_OK` without initial `TRUE` | `Stop_OK : BOOL := TRUE` |
| 5 | Motor did not start after a batch | `Batch_Full` was not reset | R coil on `Batch_Full` driven by `Reset_PB` |
| 6 | HMI showed an old version | Program was not downloaded | Login with Download |
| 7 | HMI waited for a connection | Program was not running | Debug → Start |
| 8 | No connection to the PLC | Software PLC not started | Start PLC, Scan Network |
| 9 | Project closed after a crash | Editor crash | Restored from RECOVERED, saved as a copy |
| 10 | Manually writing 30 into the counter does not hold | CTU overwrites the value with its logic | Test through the sensor |

## Notes

- The software PLC used in the project is **CODESYS Control Win V3 x64** on a laptop; no physical controller was used.
- Items 1–10 are actual issues encountered during development; they do not by themselves mean the full 30-product batch cycle was verified.
- See [`status.md`](status.md) for the exact test coverage.

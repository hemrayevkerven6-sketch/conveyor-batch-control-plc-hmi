# Factory I/O — Scene and Integration Status

## Scene

The Factory I/O scene was built for a conveyor line in **Factory I/O v2.5.10 (Unlicensed)**:

- **Conveyor:** 6 m conveyor.
- **Sensor:** photoelectric sensor.
- **Emitter:** box emitter.

![Factory I/O scene](../docs/screenshots/factory_io_scene.jpg)

*Factory I/O scene with the conveyor, photoelectric sensor, and box emitter. The connection to CODESYS was not completed.*

## Integration status

**Connection planned (Modbus TCP), not completed.**

The connection between Factory I/O and CODESYS was **not made**:

- the Factory I/O trial version expired;
- the scene was not saved;
- the CODESYS driver was not found in the list.

## Not completed

- CODESYS driver configuration or Modbus TCP connection between Factory I/O and CODESYS.
- I/O mapping for `Product_Sensor` and `Conveyor_Motor` between Factory I/O and `PLC_PRG`.
- A full test with the simulator.

## Planned direction

The intended integration is Modbus TCP between Factory I/O and CODESYS. The scene needs to be recreated and saved, and the sensor and motor tags need to be mapped before the simulator test can be performed.

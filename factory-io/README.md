# Factory I/O — Scene and Integration Status

## Scene

The Factory I/O scene was built for a conveyor line in **Factory I/O v2.5.10**:

- **Conveyor:** 6 m conveyor.
- **Sensor:** photoelectric sensor.
- **Emitter:** box emitter.
- **Safety barrier.**

![Factory I/O scene](../docs/screenshots/factory_io_scene.jpg)

*Factory I/O scene with the conveyor, photoelectric sensor, and box emitter. Connection to CODESYS not completed (scene not saved).*

## Integration status

**Connection to CODESYS not completed.**

Built: conveyor, photoelectric sensor, box emitter.

Not done:

- CODESYS driver or Modbus TCP connection between Factory I/O and CODESYS.
- Mapping of `Product_Sensor` and `Conveyor_Motor` between Factory I/O and `PLC_PRG`.
- Full test with the simulator.

## Planned integration

- **Interface:** CODESYS driver or Modbus TCP.
- **Signals of interest:** `Product_Sensor` and `Conveyor_Motor` for mapping between Factory I/O and `PLC_PRG`.
- **Next step:** connect Factory I/O through the CODESYS driver or Modbus TCP, test with the simulator, and update this section.

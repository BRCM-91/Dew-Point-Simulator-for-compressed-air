# Industrial Dew Point Monitor Modbus Simulator v1.0.0

A standalone Windows tool that simulates up to **five CS Instruments FA 500 dew point sensors** over **Modbus TCP**. Use it to develop and test monitoring software (Node-RED, SCADA, Grafana pipelines, mobile apps) without a physical device.

> This is a test simulator, not a certified replica of an FA 500.

## Download

**`FA500Simulator.exe`**: run it directly, no installation needed.

## Features

- **Five independent devices**, each with its own Modbus TCP server (default ports 502–506, Unit IDs 1–5)
- **You set the conditions**: temperature, relative humidity and process pressure (bar g) per device. The simulator adds small, smoothed sensor noise and slow drift around your setpoints
- **Physically derived values**: dew point, atmospheric dew point, absolute humidity, vapor ratio, humidity grade (degree of saturation), saturation and partial vapor pressure
- **Test scenarios**: Normal operation, Wet compressed air, Dry compressed air, High dew point alarm, Cold start / cooling, and Sensor fault (frozen readings for stale-data logic)
- **Dew point offset** setting for calibration-drift testing
- **Per-server client limit** with a live "Connected Clients" counter (e.g. `1 / 10`)
- Start and stop each server independently

## Modbus interface

| Item | Value |
|---|---|
| Protocol | Modbus TCP |
| Function code | FC03, Holding Registers |
| Start address | 1000 (zero-based) |
| Length | 26 registers = 13 float32 values |
| Encoding | IEEE-754 float32, high word first |

| Slot | Registers | Value |
|---|---|---|
| 0 | 1000–1001 | Temperature (°C) |
| 1 | 1002–1003 | Relative humidity (%RH) |
| 2 | 1004–1005 | Wet-bulb temperature (°C), auxiliary |
| 3 | 1006–1007 | Dew point (°C) |
| 4 | 1008–1009 | Humidity grade (%) |
| 5 | 1010–1011 | Vapor ratio (g/kg) |
| 6 | 1012–1013 | Absolute humidity (g/m³) |
| 7 | 1014–1015 | Specific enthalpy (kJ/kg), auxiliary |
| 8 | 1016–1017 | Air density (kg/m³), auxiliary |
| 9 | 1018–1019 | Saturation vapor pressure (hPa) |
| 10 | 1020–1021 | Partial vapor pressure (hPa) |
| 11 | 1022–1023 | Dew point (°F), auxiliary |
| 12 | 1024–1025 | Atmospheric dew point (°C) |

Slots marked "auxiliary" are extra simulated values; the register layout is based on the FA 500 Node-RED flow this was built for.

## Quick start

1. Run `FA500Simulator.exe`.
2. Press **Start** on one or more devices.
3. Point your Modbus client at the PC's IP address, the device's port and its Unit ID.
4. Pick a scenario, or type temperature, RH and pressure, then press **Apply**.

## Notes

- Port **502** is privileged on some systems. If a server fails to start, run the exe as administrator or change the port in the UI.
- Allow the app through **Windows Firewall** if a client on another machine can't connect.
- Because the exe is unsigned, Windows SmartScreen or your antivirus may show a warning on first run. This is common with packaged Python apps.
- Applying setpoints keeps the current scenario's noise level; Sensor fault freezes the readings.

## Known limitations

- Read-only: writes to registers are ignored
- Holding registers (FC03) only
- Windows only

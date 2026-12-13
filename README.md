# Wind Turbine Monitoring Model

An Arduino-based turbine model with remote controls, light sensing, and a web dashboard. The microcontroller reports sensor data over serial; a Python bridge sends it to Firebase for the dashboard to display alongside a weather forecast.

## What it does

- Reads ambient light from an LDR and uses it in the turbine control logic.
- Accepts IR remote commands to start or stop the stepper, adjust its speed, and position a servo.
- Uses an LED as a status indicator.
- Sends serial data to a Python process that writes current and historical readings to Firebase.
- Displays readings and charts in a browser dashboard, with forecast data from Open-Meteo.

## Data flow

```text
LDR + IR remote -> Arduino controller -> USB serial -> Python bridge -> Firebase -> browser dashboard
                                                                        Open-Meteo -> forecast display
```

## Repository layout

- `WindTurbine/` — Arduino sketch and controller modules for the light sensor, IR receiver, stepper, servo, and LED.
- `arduino_firebase-interface.py` — Reads the Arduino serial stream and writes data to Firebase.
- `index.html` — Firebase-connected dashboard and forecast display.
- `.github/workflows/build.yml` — Arduino CLI compile workflow.

## Build and run

The GitHub Actions workflow currently compiles the sketch for **Arduino Uno**. The earlier project description identified an **Arduino Mega 2560**; confirm which board matches the physical build before relying on the CI target or wiring instructions.

From the repository root, the CI compile target is:

```sh
arduino-cli compile --fqbn arduino:avr:uno WindTurbine
```

To use the data path, connect the board over serial, install the Python bridge's `pyserial` and `firebase-admin` dependencies, configure a Firebase service-account file named `serviceAccountKey.json`, then run:

```sh
python3 arduino_firebase-interface.py
```

The bridge currently expects `/dev/ttyACM0` at 9600 baud; change the serial device for your machine if needed. Keep the service-account file local and never commit it. The dashboard requires internet access and a working Firebase connection.

## Scope and limitations

The dashboard's RPM and power values are calculated estimates based on the available light and forecast inputs; this project does not measure electrical output or rotor RPM with a generator meter or encoder. The current checked-in controller uses the LDR and IR remote; radar or obstacle-detection behavior is not demonstrated in the source. CI verifies compilation only, not the physical hardware, Firebase integration, or dashboard behavior.

# Firmware

Low-level microcontroller firmware for motor control and sensor interfaces.

## Microcontrollers

- **Arduino Mega 2560**: Main motor control (steppers, servos)
- **ESP32-S3**: Auxiliary sensors and wireless communication

## Directory Structure

```
firmware/
├── motor_control/        # Arduino stepper/servo control
│   ├── src/
│   └── platformio.ini
├── sensor_interface/     # ESP32 sensor hub
│   ├── src/
│   └── platformio.ini
└── common/               # Shared libraries
```

## Motor Control (Arduino Mega)

Controls:
- 12x Stepper motors (arm joints) via TMC2209 drivers
- 14x Servo motors (folding mechanism, grippers)
- Limit switches for homing

### Pin Mapping

| Function | Pins |
|----------|------|
| Stepper STEP | 22-33 |
| Stepper DIR | 34-45 |
| Stepper EN | 46 |
| Servos | 2-13 (PWM) |
| Limit Switches | A0-A11 |
| Serial to Jetson | TX0/RX0 |

### Communication Protocol

Uses serial communication with Jetson (115200 baud):

```
Commands:
  M<motor_id> P<position>  - Move motor to position
  M<motor_id> S<speed>     - Set motor speed
  S<servo_id> A<angle>     - Set servo angle
  H                        - Home all axes
  E                        - Emergency stop
  ?                        - Query status

Responses:
  OK                       - Command accepted
  DONE                     - Motion complete
  ERR:<code>              - Error occurred
  POS:<positions>          - Current positions
```

## Sensor Interface (ESP32)

Handles:
- 4x Load cells (HX711)
- 6x IR proximity sensors
- WiFi status reporting

### Pin Mapping

| Function | Pins |
|----------|------|
| HX711 Data | GPIO4, 16, 17, 18 |
| HX711 Clock | GPIO5 |
| IR Sensors | GPIO32-37 |

## Building with PlatformIO

```bash
# Install PlatformIO
pip install platformio

# Build motor control firmware
cd firmware/motor_control
pio run

# Upload
pio run -t upload

# Build sensor interface
cd ../sensor_interface
pio run
pio run -t upload
```

## Dependencies

### Arduino Libraries
- AccelStepper
- Servo
- TMCStepper

### ESP32 Libraries
- HX711
- WiFi
- ESPAsyncWebServer


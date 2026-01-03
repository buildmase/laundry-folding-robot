# Bill of Materials (BOM)

Complete parts list for the Laundry Folding Robot. Prices are estimates and may vary.

## 🧠 Compute & Electronics

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| NVIDIA Jetson Orin Nano (8GB) | 1 | Main compute unit | $499 | [NVIDIA](https://developer.nvidia.com/embedded/jetson-orin-nano) |
| Intel RealSense D435i | 1 | RGB-D camera for vision | $349 | [Intel](https://www.intelrealsense.com/depth-camera-d435i/) |
| Arduino Mega 2560 | 1 | Low-level motor control | $45 | [Arduino](https://store.arduino.cc/) |
| ESP32-S3 DevKit | 2 | Auxiliary control/sensors | $20 | Various |
| 24V 20A Power Supply | 1 | Main power | $40 | Various |
| 5V 10A Power Supply | 1 | Logic/servo power | $20 | Various |
| Buck Converters (various) | 5 | Voltage regulation | $25 | Various |
| **Subtotal** | | | **~$998** | |

## 🦾 Robot Arms

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| 6-DOF Robot Arm Kit | 2 | Main manipulation arms | $300-400 ea | Various (see notes) |
| NEMA 17 Stepper Motors | 12 | Arm joint motors (spare) | $60 | Various |
| TMC2209 Stepper Drivers | 12 | Silent stepper drivers | $36 | Various |
| **Subtotal** | | | **~$696-896** | |

**Arm Options:**
1. **Budget**: Hiwonder LeArm / xArm clone (~$150-200 each)
2. **Mid-range**: BCN3D Moveo inspired build (~$300 each, 3D printed)
3. **Best**: AR4 Robot Arm (~$500 each, high precision)

## 🤲 End Effectors (Grippers)

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| Soft Pneumatic Gripper Kit | 2 | For fabric handling | $80 ea | Various |
| Mini Air Compressor | 1 | For pneumatic grippers | $50 | Various |
| Solenoid Valves | 4 | Pneumatic control | $40 | Various |
| Silicone for casting | 1 | DIY soft grippers | $30 | Smooth-On |
| **Subtotal** | | | **~$280** | |

**Alternative**: Servo-driven soft grippers (no pneumatics, simpler)

## 🏗️ Frame & Structure

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| 2020 Aluminum Extrusion (1m) | 20 | Main frame | $100 | Various |
| 2020 Corner Brackets | 50 | Frame assembly | $40 | Various |
| T-Nuts & Bolts Assortment | 1 | Frame fasteners | $30 | Various |
| 3D Printed Parts (PETG) | ~2kg | Custom brackets, mounts | $60 | Self-print |
| Acrylic Sheets (folding surface) | 2 | 600x400mm, 5mm thick | $40 | Various |
| Linear Rails MGN12H | 4 | 400mm, for positioning | $60 | Various |
| **Subtotal** | | | **~$330** | |

## ⚙️ Folding Mechanism

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| MG996R Servo Motors | 8 | Folding plate actuators | $40 | Various |
| SG90 Micro Servos | 6 | Small mechanism control | $12 | Various |
| PCA9685 Servo Driver | 2 | I2C servo control | $16 | Various |
| Hinges (various sizes) | 20 | Folding plate joints | $20 | Hardware store |
| Springs & Tensioners | Assorted | Mechanism assist | $15 | Hardware store |
| **Subtotal** | | | **~$103** | |

## 🔌 Wiring & Connectors

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| Silicone Wire Kit (various AWG) | 1 | General wiring | $30 | Various |
| JST Connector Kit | 1 | Sensor/motor connectors | $20 | Various |
| XT60 Connectors | 10 | Power connections | $10 | Various |
| Cable Management (chains, clips) | 1 | Wire organization | $25 | Various |
| Terminal Blocks | 10 | Power distribution | $15 | Various |
| **Subtotal** | | | **~$100** | |

## 🔩 Hardware & Fasteners

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| M3 Screw/Nut/Washer Kit | 1 | General assembly | $25 | Various |
| M4 Screw/Nut/Washer Kit | 1 | Frame assembly | $20 | Various |
| M5 Screw/Nut/Washer Kit | 1 | Heavy duty | $15 | Various |
| Bearings (608ZZ, 625ZZ) | 20 | Rotating joints | $20 | Various |
| Shaft Couplers (5mm-8mm) | 10 | Motor coupling | $15 | Various |
| **Subtotal** | | | **~$95** | |

## 📊 Sensors (Additional)

| Part | Quantity | Description | Est. Price | Link |
|------|----------|-------------|------------|------|
| Load Cells (1kg) | 4 | Weight detection | $20 | Various |
| HX711 Load Cell Amp | 2 | Load cell interface | $8 | Various |
| Limit Switches | 10 | Position sensing | $10 | Various |
| IR Proximity Sensors | 6 | Object detection | $18 | Various |
| **Subtotal** | | | **~$56** | |

---

## 💰 Total Estimated Cost

| Category | Cost Range |
|----------|------------|
| Compute & Electronics | $998 |
| Robot Arms | $696-896 |
| End Effectors | $280 |
| Frame & Structure | $330 |
| Folding Mechanism | $103 |
| Wiring & Connectors | $100 |
| Hardware & Fasteners | $95 |
| Additional Sensors | $56 |
| **TOTAL** | **$2,658 - $2,858** |

> **Note**: Costs can be reduced by:
> - 3D printing more components
> - Using cheaper arm alternatives
> - Sourcing from AliExpress vs Amazon
> - Building incrementally and testing

---

## 🛒 Recommended Suppliers

### Electronics
- **Digi-Key** - Quality components, fast shipping
- **Mouser** - Wide selection
- **Adafruit** - Great for dev boards and sensors
- **SparkFun** - Maker-friendly components

### Mechanical
- **McMaster-Carr** - Everything mechanical
- **Misumi** - Aluminum extrusion, linear motion
- **OpenBuilds** - Extrusion and motion systems
- **Amazon/AliExpress** - Budget options

### 3D Printing
- **Prusa** - Filament and printers
- **Polymaker** - Quality PETG/ABS
- **Overture** - Budget filament

---

## 📋 Ordering Checklist

- [ ] Main compute (Jetson)
- [ ] Camera system (RealSense)
- [ ] Robot arms (2x)
- [ ] Aluminum extrusion frame kit
- [ ] Stepper motors and drivers
- [ ] Servo motors
- [ ] Power supplies
- [ ] Gripper components
- [ ] Wiring and connectors
- [ ] Fasteners and hardware
- [ ] 3D printer filament (if printing parts)


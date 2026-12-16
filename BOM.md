# Project EKO — Bill of Materials (Current Prototype / Old BOM)

> **System:** Project EKO (Emotive Krypto Observer)  
> **Architecture:** Decentralized Dual-Board (Raspberry Pi 4B + Arduino Nano R3)  
> **Locomotion:** 4-Wheel Holonomic Mecanum Drive  
> **Status:** Current Baseline Inventory (Pre-Upgrade)

---

## 1. Compute & Control Core
| Subsystem | Component | Specification | Qty | Role / Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Main Brain** | Raspberry Pi 4 Model B | 2GB RAM, Headless Raspberry Pi OS Lite | 1 | Runs Python, OpenCV/MediaPipe, I2S audio, OLED rendering, and Gemini/ChatGPT APIs over Wi-Fi. |
| **Real-Time Hub** | Arduino Nano R3 | ATmega328P, USB-C (CH340) | 1 | Dedicated real-time microcontroller for ultrasonic polling and motor PWM over USB Serial (`115200` baud). |

---

## 2. Drivetrain & Locomotion
| Subsystem | Component | Specification | Qty | Role / Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Motors** | L-Shaped Geared Yellow BO Motors | 150–200 RPM, 3V–6V DC, plastic gearbox | 4 | Drives the four Mecanum wheels independently. |
| **Motor Drivers** | TB6612FNG Dual H-Bridge Breakout | 1.2A continuous / 3.2A peak per channel | 2 | Controls all 4 motors (Front-Left, Front-Right, Back-Left, Back-Right) for holonomic kinematics ($v_x, v_y, \omega_z$). |
| **Wheels** | Holonomic Mecanum Wheels | 48mm × 25mm (2 pairs, outward "X" roller config) | 4 | Enables 360° omnidirectional strafing, diagonal translation, and zero-radius rotation. |

---

## 3. Perception, Spatial & Safety Sensors
| Subsystem | Component | Specification | Qty | Role / Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Perimeter Obstacle Array** | HC-SR04 Ultrasonic Sensor | 5V acoustic transducer (40 kHz) | 4 | Mounted horizontally (Front, Back, Left, Right) for wall/obstacle detection via single-pin bi-directional Trigger/Echo polling on Nano. |
| **Cliff Detection Array** | HC-SR04 Ultrasonic Sensor | 5V acoustic transducer (40 kHz) | 4 | Mounted pointing downward to detect table edges and drop-offs (combined 8× HC-SR04 on Nano pins `D2–D9`). |
| **Inertial Sensor (IMU)** | MPU6050 (GY-521) | 6-Axis Gyroscope + Accelerometer (I2C) | 1 | Tracks angular velocity ($\omega_z$), tilt, and motion telemetry. |

---

## 4. Vision, Audio & Emotive Interface
| Subsystem | Component | Specification | Qty | Role / Notes |
| :--- | :--- | :--- | :---: | :--- |
| **I2C Expansion** | CJMCU TCA9548A | 8-Channel I2C Multiplexer (`0x70`) | 1 | Resolves identical fixed I2C addresses for the dual OLED eyes and isolates the display/IMU bus on the Pi. |
| **Emotive Face** | 1.3" I2C OLED Display | SH1106 driver, 128×64 monochrome | 2 | Side-by-side animated left/right eyes (Ch 0 & Ch 1 on TCA9548A). |
| **Vision** | Raspberry Pi Camera Module | 5MP OV5647 + 15-pin CSI FFC Ribbon | 1 | Connects directly to Pi MIPI CSI-2 bus for GPU-accelerated OpenCV/MediaPipe tracking. |
| **Audio Input (Ears)** | INMP441 I2S MEMS Microphone | Omnidirectional digital I2S (3.3V) | 2 | Hardware-synced stereo array (Left `L/R` to GND, Right `L/R` to 3.3V) for wake-word & voice capture. |
| **Audio Output (Voice)** | MAX98357A I2S Amplifier + Speaker | Class-D I2S DAC Amp + 3W Speaker | 1 set | Hardware I2S audio output for TTS speech synthesis. |

---

## 5. Power Infrastructure
| Subsystem | Component | Specification | Qty | Role / Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Main Battery** | WATTNINE 3S Li-Ion Pack | 11.1V (12.6V max), 2000mAh, 15C, XT60 | 1 | High-discharge power source feeding motor drivers (`VM`) and buck converter input. |
| **Charger** | Imax B3 Pro Balance Charger | 2S/3S Li-Po / Li-Ion balance charger | 1 | Dedicated safe cell-balancing charger. |
| **Voltage Regulator** | XL4015 Step-Down Buck Converter | 5A adjustable DC-DC (solder-pad version) | 1 | Steps raw 11.1V battery voltage down to regulated `5.1V` for the Raspberry Pi 4B and logic rails. |

---

## 6. Chassis, Wiring & Prototyping Consumables
| Category | Item | Notes |
| :--- | :--- | :--- |
| **Chassis Base** | Rigid MDF / Scrap Wood / Acrylic | Flat structural base plate for initial prototype assembly. |
| **Mounting** | Hot Glue & Zip Ties | Motor mounting, cable strain relief, and vibration damping. |
| **Prototyping** | Solderless Breadboards & DuPont Jumpers | F2F, M2F, and M2M jumper wires for benchtop power and signal routing. |
| **Data Link** | USB-C to USB-A Data Cable | Connects Arduino Nano R3 to Raspberry Pi 4B (must support data, not charge-only). |

---

## 7. High-Level Bus & Power Allocation Summary
* **11.1V Raw Rail:** 3S Battery → TB6612FNG #1 & #2 (`VM`) + XL4015 (`IN+ / IN−`).
* **5.1V Regulated Rail:** XL4015 (`OUT+ / OUT−`) → Raspberry Pi 4B (`5V`) → Arduino Nano (via USB) + MAX98357A (`VIN`) + TB6612FNG (`VCC`).
* **5V Sensor Hub Rail:** Arduino Nano `5V` → 8× HC-SR04 (`VCC`).
* **3.3V Logic/Audio Rail:** Raspberry Pi `3.3V` → 2× INMP441 (`VDD`) + TCA9548A + 2× OLEDs + MPU6050.
* **Common Ground:** Shared reference ground linking Battery `GND`, XL4015 `GND`, TB6612FNG `GND`, Pi `GND`, and Nano `GND`.
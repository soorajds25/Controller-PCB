# Autonomous Navigation Controller V1.0

A 2-layer controller board for a small autonomous robot, built around the **ESP32-S3-WROOM-1-N16R2**. It reads four wheel encoders and up to four time-of-flight distance sensors, sends PWM and direction signals to four external motor drivers, drives two servos, and talks to the rest of the robot over CAN, USB, UART, Wi-Fi or Bluetooth LE.

![Top of the board](docs/images/board-top.png)

*L1 and the USB-C connector J11 have no 3D model, so only their pads show in this picture.*

## At a glance

| Item | Details |
|---|---|
| Controller | ESP32-S3-WROOM-1-**N16R2** (16 MB flash, 2 MB quad PSRAM) |
| Power input | 12 V nominal on a screw terminal, or 5 V from USB-C for bench work |
| Rails | 5 V (XL1509-5.0) and 3.3 V (XL1509-3.3) step-down converters |
| Motors | 4 × PWM + direction outputs at 3.3 V logic, for external drivers |
| Encoders | 4 × quadrature (A/B), 5 V supply, buffered by SN74LVC2G17 |
| Servos | 2 × 3-pin headers with jumper-selected 5 V power |
| Sensors | 4 × ToF ports with XSHUT, 1 × IMU port, 3 × spare I²C ports |
| CAN | SN65HVD230 transceiver, ESD protection, jumper-selected termination |
| User interface | 4 buttons, 1 RGB LED, 1 blue LED, 1 red power LED, RESET and BOOT |
| Board | 100 × 62 mm, 2 layers, 1.6 mm, four M3 holes on a 90 × 52 mm pattern |
| Design tool | KiCad 10 |

**The motor outputs are logic signals only.** This board doesn't contain motor drivers and can't power a motor directly.

## Before first power-up

1. Fit **one** jumper on J22 and **one** on J21 (see [Power](#power)). Without them, the 5 V and 3.3 V rails have no supply.
2. Leave the servo jumpers JP5 and JP6 off until the 5 V rail has been measured.
3. Check the polarity of the 12 V supply at J10.
4. Measure 5 V, 3.3 V and GND at the test pads on the back before connecting sensors or motors.

## Power

```
12 V (J10) ─ F1 ─ Q2 reverse-polarity protection ─┬─ U3 XL1509-5.0 ─ "BUCK" ─┐
                                                  │                         J22 ─ +5V rail
USB-C (J11) ─ F2 ─ VBUS ──────────────────────────│────────────── "USB" ─────┘      │
                                                  │                                 │
                                                  └─ "12V" ─ J21 ─ "USB" ───────────┘
                                                              │
                                                       U4 XL1509-3.3 ─ +3V3 rail
```

### Power jumpers

| Use | J22 (5 V source) | J21 (3.3 V converter input) |
|---|---|---|
| Robot running on 12 V | **BUCK – 5V** | **SEL – 12V** |
| Bench work on USB only | **5V – USB** | **USB – SEL** |

- J21's "USB" pin is connected to the **+5V rail**, not directly to the USB connector. It follows whatever J22 selects.
- With J22 on BUCK, you can plug in USB for programming while the robot runs on 12 V. USB power stays separate from the 5 V rail.
- Each converter is a 2 A part. Servos, encoders and the RGB LED all share the 5 V rail.
- **Don't run servos from USB power.** Servo 1 has no bulk capacitor of its own. On 12 V it relies on C8 at the 5 V converter output.

### Protection

- **F1:** resettable fuse on the 12 V input
- **Q2, D3, R6:** reverse-polarity protection
- **F2:** fuse on the USB supply
- **U7:** ESD protection on USB data
- **D4:** ESD protection on CAN

## Connectors

Pin 1 is the square pad. The tables list pins in pin-number order.

### Power and communication

| Ref | Purpose | Type | Pin 1 | Pin 2 | Pin 3 |
|---|---|---|---|---|---|
| J10 | 12 V input | 5.08 mm screw terminal | +12 V | GND | |
| J20 | CAN bus | 5.08 mm screw terminal | GND | CAN_L | CAN_H |
| J23 | UART0 | 2.54 mm header | TX | RX | GND |
| J11 | USB-C | USB 2.0, connected directly to the ESP32-S3 | | | |

J23 uses 3.3 V logic. TX is an output from the ESP32-S3.

### Motors (JST-XH, 2.5 mm)

| Ref | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 |
|---|---|---|---|---|---|
| J12 | M1 DIR | M1 PWM | M2 DIR | M2 PWM | GND |
| J13 | M3 DIR | M3 PWM | M4 DIR | M4 PWM | GND |

Each PWM line has a 10 kΩ pull-down, so the motors stay off while the ESP32-S3 starts up.

### Encoders (JST-PH, 2.0 mm)

| Ref | Encoder | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
|---|---|---|---|---|---|
| J5 | 1 | B | A | GND | +5 V |
| J6 | 2 | B | A | GND | +5 V |
| J7 | 3 | B | A | GND | +5 V |
| J8 | 4 | B | A | GND | +5 V |

Each signal has a 4.7 kΩ pull-up to 3.3 V, so open-collector encoders work. The Schmitt-trigger buffers accept 5 V signals and pass 3.3 V to the ESP32-S3.

### Servos (2.54 mm headers)

| Ref | Servo | Pin 1 | Pin 2 | Pin 3 | Power jumper |
|---|---|---|---|---|---|
| J14 | 1 | Signal | +5 V | GND | JP5 |
| J15 | 2 | Signal | +5 V | GND | JP6 |

**Check the servo plug before connecting it.** Power is on the middle pin, and the signal is on pin 1.

### Sensors (JST-XH, 2.5 mm)

| Ref | Purpose | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 |
|---|---|---|---|---|---|---|
| J4 | ToF 1 | 3.3 V | GND | SCL | SDA | XSHUT1 |
| J16 | ToF 2 | 3.3 V | GND | SCL | SDA | XSHUT2 |
| J17 | ToF 3 | 3.3 V | GND | SCL | SDA | XSHUT3 |
| J18 | ToF 4 | 3.3 V | GND | SCL | SDA | XSHUT4 |
| J19 | IMU | 3.3 V | GND | SCL | SDA | |
| J24, J25, J26 | Spare I²C | 3.3 V | GND | SCL | SDA | |

All eight ports share one I²C bus with 4.7 kΩ pull-ups (R23, R24).

## Jumpers

| Ref | Fitted | Removed |
|---|---|---|
| J22 | Selects the 5 V source: BUCK or USB | No 5 V |
| J21 | Selects the 3.3 V converter input: 12 V or the 5 V rail | No 3.3 V |
| JP3 **and** JP4 | 120 Ω CAN termination on | Termination off |
| JP5 | Servo 1 powered | Servo 1 has signal only |
| JP6 | Servo 2 powered | Servo 2 has signal only |

Fit JP3 and JP4 together, and only if this board is at one **end** of the CAN bus.

## ESP32-S3 pin map

| GPIO | Function | GPIO | Function |
|---|---|---|---|
| 0 | BOOT button | 18 | Blue LED |
| 1 | Button ladder (analog) | 19 | USB D− |
| 2 | Servo 1 | 20 | USB D+ |
| 3 | Servo 2 | 21 | Encoder 3 B |
| 4 | Encoder 1 A | 35 | M1 PWM |
| 5 | Encoder 1 B | 36 | M1 DIR |
| 6 | Encoder 2 A | 37 | M2 PWM |
| 7 | Encoder 2 B | 38 | M2 DIR |
| 8 | I²C SDA | 39 | M3 PWM |
| 9 | I²C SCL | 40 | M3 DIR |
| 10 | XSHUT1 | 41 | M4 PWM |
| 11 | XSHUT2 | 42 | M4 DIR |
| 12 | XSHUT3 | 43 | UART0 TX |
| 13 | XSHUT4 | 44 | UART0 RX |
| 14 | Encoder 3 A | 45 | Not connected |
| 15 | CAN TX | 46 | Not connected |
| 16 | CAN RX | 47 | Encoder 4 A |
| 17 | RGB LED (WS2812B) | 48 | Encoder 4 B |

**Use the N16R2 module, not an R8 version.** R8 modules use GPIO35, 36 and 37 for their own PSRAM, which would disable motors 1 and 2.

## Buttons and LEDs

| Ref | Function |
|---|---|
| SW2 | RESET |
| SW3 | BOOT |
| SW5–SW8 | User buttons, all read through one analog pin (GPIO1) |
| D5 | Red, on whenever 3.3 V is present |
| D8 | Blue, GPIO18, on when the pin is high |
| D6 | RGB (WS2812B), GPIO17 |

Only one user button can be read at a time. The voltages are listed in [CLAUDE.md](CLAUDE.md#button-ladder).

## Test pads

![Back of the board](docs/images/board-bottom.png)

The back has labelled test pads for VBUS, 5V, 3V3, GND, SDA, SCL, D+, D−, TXD and RXD. The VBUS pad is on the connector side of F2. A short ESP32 pin table is printed there too.

## Programming

The USB-C port connects straight to the ESP32-S3's built-in USB, so no USB-to-serial chip or driver board is needed.

1. Set the jumpers for USB or 12 V power.
2. Connect USB-C and flash with ESP-IDF, Arduino or PlatformIO.
3. If the board isn't detected, hold **BOOT**, tap **RESET**, then release **BOOT**.

Firmware details, including pin definitions and startup order, are in [CLAUDE.md](CLAUDE.md).

## Manufacturing

Send [the gerber zip](autonomous_navigator_controller/autonomous_navigator_controller_gerbers_2027-01-01.zip) to the fab. **Export it again after any PCB change.**

| Setting | Value |
|---|---|
| Layers | 2 |
| Size | 100 × 62 mm |
| Thickness | 1.6 mm |
| Copper | 1 oz |
| Smallest track | 0.152 mm |
| Smallest hole | 0.35 mm |

If the fab asks about the 0.19 mm gap between the USB-C pads and locating holes, it comes from the connector's own footprint and should be accepted.

### Assembly notes

- **Solder D4 before J20.** D4 is on the back, between J20's pins.
- **F2:** use SMD1206P250TF. The [parts list](autonomous_navigator_controller/autonomous_navigator_controller.csv) still shows an older 1 A fuse.
- **C8 and C9:** match the + marks on the board.
- **R7–R10:** leave empty. They are optional XSHUT pull-downs.
- **Antenna:** the ESP32-S3 antenna extends past the board edge. Keep metal and wiring away from it.

## Not on this version

These parts appear in the schematic but are **not on the PCB**:

- **TPS2121** automatic power switch: J22 does this job by hand.
- **INA226** current and voltage monitor: the board can't measure battery voltage or current.
- **TCA9548A** I²C multiplexer: the ToF sensors are separated with XSHUT instead.

## Repository

| Path | Contents |
|---|---|
| [autonomous_navigator_controller/](autonomous_navigator_controller/) | KiCad project, gerbers, parts list and check reports |
| [docs/images/](docs/images/) | Board pictures used here |
| [CLAUDE.md](CLAUDE.md) | Firmware development notes |
| [Updates.md](Updates.md) | Design change log |

## Status

V1.0 passes KiCad's connection check with nothing unconnected. This version hasn't been built or tested yet, so treat the first board as a prototype.

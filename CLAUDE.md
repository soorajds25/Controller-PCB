# Firmware development notes

Guidance for Claude when writing firmware for the Autonomous Navigation Controller V1.0. See [README.md](README.md) for connectors, jumpers and power setup.

**Status:** there is no firmware in this repo yet, and this board version hasn't been tested on real hardware. Everything below comes from the KiCad netlist and Espressif's documentation. When hardware testing proves something different, update this file.

## Rules

1. **Motors must stay off by default.** Set every motor PWM to 0 before configuring anything else. Stop the motors on a command timeout, a fault or a restart.
2. **Don't change pin assignments.** They are fixed by the PCB. Use the header below, and keep GPIO numbers out of other files.
3. **Configure for 16 MB flash and 2 MB *quad* PSRAM.** Never enable octal PSRAM: it takes over GPIO35–37, which drive motors 1 and 2.
4. **Never burn eFuses.** It can't be undone.
5. **Don't write code for parts that aren't on the board:** TPS2121, INA226 and TCA9548A are only in the schematic. There is no battery voltage or current measurement.
6. **Complete the [checklist](#checklist-before-starting-development) with the user before writing firmware.** Never guess a missing answer.
7. **Ask before running code that moves motors or servos.** The wheels should be off the ground for first tests.

## Checklist before starting development

**Don't write firmware until this checklist is complete.** The design files don't contain these answers, so they have to come from the user.

How to use it:

1. Read the answers already filled in below, and ask only about the empty ones.
2. Ask in small groups, not all at once. Explain briefly why each answer matters.
3. Write each answer in this file and tick its box, so it's never asked again.
4. If the user hasn't decided yet, write "not decided", leave the box empty, and don't build the feature that depends on it. Carry on with the rest only if the user agrees.
5. Never fill in an answer by guessing. If the user asks for a suggestion, get their agreement before recording it.
6. Show the user the completed list and get a clear go-ahead before writing code.

### Project

- [ ] **Framework and version** (ESP-IDF, Arduino or PlatformIO):
- [ ] **What the robot should do first**, and what sends it commands (CAN, USB, UART, Wi-Fi or Bluetooth):

### Motors and encoders

- [ ] **Motor driver model:**
- [ ] **Driver's maximum PWM frequency:**
- [ ] **DIR level for forward** (high or low):
- [ ] **Which wheel each motor is** (M1, M2, M3, M4), and that encoder 1 belongs to M1, and so on:
- [ ] **Encoder counts per turn**, and whether that is before or after 4× decoding:
- [ ] **Gear ratio**, and whether the encoder is on the motor shaft or the output shaft:
- [ ] **Wheel diameter and distance between wheels:**
- [ ] **Maximum safe speed for testing:**

### Sensors

- [ ] **ToF sensor model**, how many are fitted, and which way each one faces:
- [ ] **IMU model and I²C address**, and how it is mounted:
- [ ] **Anything connected to the spare I²C ports** J24–J26, with addresses:

### CAN

- [ ] **Bit rate:**
- [ ] **Message format** (IDs, data layout, standard or extended IDs):
- [ ] **Other devices on the bus**, and whether this board is at one end (JP3 and JP4 fitted):
- [ ] **No device on the bus uses CAN FD.** The ESP32-S3 supports classic CAN only, so CAN FD won't work:

### Servos

- [ ] **Servo model and what each one moves:**
- [ ] **Pulse range** (minimum, middle and maximum in µs):
- [ ] **Safe travel limits and starting position:**

### Board limits to confirm with the user

- [ ] **No battery monitoring.** The INA226 isn't on the board, so firmware can't read battery voltage or current. Confirm this is acceptable, or that it will be measured elsewhere:
- [ ] **Button voltages measured on the real board.** SW5 (about 3.0 V) and SW6 (about 2.7 V) are close together, and SW5 is above the ADC's 2.9 V limit. If there is no board yet, write "no board yet", use the calculated values in [Button ladder](#button-ladder), and measure them during the first tests.
  - SW5:
  - SW6:
  - SW7:
  - SW8:
- [ ] **What each user button should do** (only one can be read at a time):

## Pin definitions

```c
// board_pins.h - Autonomous Navigation Controller V1.0
#pragma once

// Motors: external drivers, PWM + direction. 10k pull-downs on PWM only.
#define PIN_M1_PWM      35
#define PIN_M1_DIR      36
#define PIN_M2_PWM      37
#define PIN_M2_DIR      38
#define PIN_M3_PWM      39
#define PIN_M3_DIR      40
#define PIN_M4_PWM      41
#define PIN_M4_DIR      42

// Encoders: buffered, not inverted, external pull-ups
#define PIN_ENC1_A      4
#define PIN_ENC1_B      5
#define PIN_ENC2_A      6
#define PIN_ENC2_B      7
#define PIN_ENC3_A      14
#define PIN_ENC3_B      21
#define PIN_ENC4_A      47
#define PIN_ENC4_B      48

// Servos
#define PIN_SERVO1      2
#define PIN_SERVO2      3

// I2C: one bus, 4.7k pull-ups on the board
#define PIN_I2C_SDA     8
#define PIN_I2C_SCL     9

// ToF shutdown lines: low = sensor off
#define PIN_XSHUT1      10
#define PIN_XSHUT2      11
#define PIN_XSHUT3      12
#define PIN_XSHUT4      13

// CAN (TWAI)
#define PIN_CAN_TX      15
#define PIN_CAN_RX      16

// User interface
#define PIN_BUTTONS     1    // ADC1 channel 0, resistor ladder
#define PIN_RGB_LED     17   // one WS2812B
#define PIN_BLUE_LED    18   // high = on
#define PIN_BOOT_BUTTON 0    // low = pressed

// Used by USB and UART0: don't reuse
#define PIN_USB_DN      19
#define PIN_USB_DP      20
#define PIN_UART0_TX    43
#define PIN_UART0_RX    44
```

GPIO45 and GPIO46 aren't connected to anything. There are no spare GPIOs on a connector, and no interrupt lines from the IMU or ToF sensors, so those must be polled.

## Peripheral plan

| Function | Peripheral | Notes |
|---|---|---|
| 4 encoders | PCNT, all 4 units | One unit per encoder. None are left over |
| 4 motor PWMs | LEDC timer 0, channels 0–3 | |
| 2 servos | LEDC timer 1, channels 4–5 | 50 Hz |
| RGB LED | RMT, 1 TX channel | |
| Sensors | I²C, 1 controller | |
| CAN | TWAI | The chip has only one |
| Buttons | ADC1 channel 0 | Works alongside Wi-Fi |
| Console and flashing | USB Serial/JTAG | UART0 on J23 as backup |

MCPWM is free and can be used for the motors instead of LEDC.

## Startup order

1. Set all motor PWM pins to output low, then set the DIR pins.
2. Set XSHUT1–4 low.
3. Start the console and log the reset reason.
4. Configure motor PWM at 0% duty.
5. Start the encoders and clear their counts.
6. Start I²C and bring up the ToF sensors one at a time, then the IMU.
7. Start CAN, buttons, LEDs and servos.
8. Start the control loop and its timeout, then allow motor commands.

A missing sensor should be reported, not stop the board from starting.

## Subsystem notes

### Motors

- Speed is the PWM duty and direction is the DIR level.
- DIR pins have no pull resistors, so they float until configured. The PWM pull-downs keep the motors off during that time.
- Reduce PWM to 0 before changing direction.
- 20 kHz at 11 bits works with LEDC and is above hearing range. Check the driver's limit first.
- As a starting point, stop the motors if no command arrives for 500 ms.
- GPIO39–42 are also the external JTAG pins. Debug over USB instead.

### Encoders

- Use both PCNT channels of each unit for 4× quadrature decoding. ESP-IDF's `rotary_encoder` example shows the setup.
- The hardware counter is 16-bit. To count further, enable `accum_count`, use large high and low limits, and add watch points at both limits.
- Enable the PCNT glitch filter. Keep its time well below the shortest expected pulse.
- Internal pull-ups aren't needed.
- Count direction depends on motor wiring. Correct it with a sign setting for each wheel, and don't swap the pins.

### Servos

- 50 Hz at 14 bits gives about 1.22 µs per step. 14 bits is the LEDC maximum on this chip.
- Start with 1000–2000 µs pulses (about 819–1638 counts) until the real limits are known.
- Servos only have power when JP5 and JP6 are fitted. Firmware can't detect or switch this.
- Don't move servos when the board runs on USB power. Move them one at a time where possible, because they share the 2 A 5 V supply.
- GPIO3 (servo 2) is also a boot strapping pin. It has no effect with the default eFuses.

### I²C and ToF sensors

- Start at 100 kHz. The schematic recommends 2.2 kΩ pull-ups for 400 kHz, but 4.7 kΩ are fitted.
- Many ToF sensors share one default address. The VL53L0X and VL53L1X both use 0x29.
- Give each sensor its own address on every boot, because they forget it when they lose power or are shut down:
  1. Hold all XSHUT lines low.
  2. Release one XSHUT line and wait for that sensor to start.
  3. Change its address, then move to the next one.
- Keep every new address clear of 0x29 and the IMU.
- The XSHUT pull-downs aren't fitted, so sensors may all start at the same address before firmware runs. Always reset them with step 1.
- Use timeouts on every transfer, and recover the bus if it gets stuck.

### CAN

- The chip supports classic CAN 2.0 only. **It doesn't support CAN FD**, and CAN FD traffic on the bus will cause errors.
- Use the bit rate from the checklist. If the user wants a suggestion, 500 kbit/s is a good start. The SN65HVD230's maximum is 1 Mbit/s.
- R16 (10 kΩ) slows the signal edges. The designer notes it can be shorted for full speed.
- The transceiver is always on. Firmware can't put it in standby.
- Handle bus-off recovery. Sending with no other device on the bus gives acknowledge errors, so use self-test mode for bench tests.

### Button ladder

All four buttons share GPIO1. Calculated voltages with a 3.3 V supply:

| Button | Voltage | Suggested range |
|---|---|---|
| None | 0 V | below 0.80 V |
| SW8 | 1.65 V | 0.80–1.95 V |
| SW7 | 2.24 V | 1.95–2.47 V |
| SW6 | 2.70 V | 2.47–2.80 V |
| SW5 | 3.00 V | above 2.80 V |

- Use 12 dB attenuation and ESP-IDF's ADC calibration.
- **SW5 is above the ADC's specified 2.9 V limit.** Treat anything over the top threshold as SW5, and don't expect an accurate reading.
- SW5 and SW6 are close together. Measure both on the real board and adjust the threshold.
- Only one button can be read at a time.
- Debounce by needing the same result for about 20–30 ms.

### LEDs

- There is one WS2812B, and its colour order is GRB. Keep the brightness low.
- The blue LED is on when GPIO18 is high. The red LED is power only and can't be controlled.

## Build settings

ESP-IDF (`sdkconfig.defaults`):

```
CONFIG_IDF_TARGET="esp32s3"
CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y
CONFIG_SPIRAM=y
CONFIG_SPIRAM_MODE_QUAD=y
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
```

Arduino: choose **ESP32S3 Dev Module**, 16 MB flash, **QSPI PSRAM** (not OPI), and **USB CDC On Boot: Enabled**.

Driver APIs change between ESP-IDF versions, especially TWAI, I²C and ADC. Check the documentation for the installed version before writing driver code.

## First tests on a new board

Test one thing at a time, with motors and servos disconnected until step 7.

1. Rails: 5 V and 3.3 V at the test pads
2. USB: flash a program and read the console
3. Memory: 16 MB flash and 2 MB PSRAM detected
4. LEDs and buttons: record the real button voltages
5. I²C: scan with all XSHUT lines low, then release them one at a time
6. CAN: self-test mode, then with a second device
7. Encoders: turn each wheel by hand and check the count and direction
8. Motor signals: check PWM and DIR on J12 and J13 with a meter or oscilloscope
9. Motors: one at a time, low duty, wheels off the ground
10. Servos: on 12 V power, one at a time, starting from the middle position

## Hardware source of truth

The KiCad files in `autonomous_navigator_controller/` override this document. To check a connection, export the netlist to a temporary folder:

```
kicad-cli sch export netlist -o <temp folder>/board.net autonomous_navigator_controller/autonomous_navigator_controller.kicad_sch
```

- Don't edit the KiCad files during firmware work. If firmware needs a hardware change, tell the user.
- If the schematic changes, update the pin list here and the tables in README.md.

## References

- [ESP32-S3-WROOM-1 datasheet](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
- [ESP32-S3 datasheet](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)
- [ESP-IDF guide for ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/index.html)
- [SN65HVD230 CAN transceiver](https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf)
- [SN74LVC2G17 encoder buffer](https://www.ti.com/lit/ds/symlink/sn74lvc2g17.pdf)

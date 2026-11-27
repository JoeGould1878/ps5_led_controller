# PS5 LED Controller

An ESP32 project that reads a PlayStation 5 (DualSense) controller over Bluetooth and lights four LEDs from its face buttons. Built with [Bluepad32](https://github.com/ricardoquesada/bluepad32) and ESP-IDF, in C.

<!-- ADD: photo or short clip of the LEDs reacting to the controller -->

## What it does

- Pairs with a DualSense controller over Bluetooth.
- Each face button drives one LED: Cross, Circle, Square and Triangle.
- The R1 shoulder button switches between two behaviours. In one, an LED is on only while its button is held. In the other, pressing the button toggles the LED on or off.
- It is event-driven. A Bluepad32 callback runs when the controller sends new data, and `main` just sets things up and hands over to the Bluetooth stack.

## Hardware

| Part | Notes |
| --- | --- |
| ESP32 dev board (classic ESP32) | The DualSense uses Bluetooth Classic, which the S3, C3 and similar chips do not have |
| 4 LEDs + resistors | One per face button |
| PS5 DualSense controller | |

LED pins (set at the top of `main/main.c` and `components/gamepad_interface/gamepad_interface.c`):

| Button | GPIO |
| --- | --- |
| Cross | 25 |
| Circle | 26 |
| Square | 27 |
| Triangle | 32 |

Wire each LED from its GPIO through a resistor (around 330 Ω) to GND.

## Build and flash

Bluepad32 is expected in the `bluepad32/` folder. If it is empty after cloning:

```sh
git clone --recursive https://github.com/ricardoquesada/bluepad32 bluepad32
```

Then, with ESP-IDF activated:

```sh
idf.py set-target esp32
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

## Pairing the controller

1. Put the DualSense in pairing mode: hold **PS** and **Create** together until the light bar flashes quickly.
2. Wait for the ESP32 log to show the controller connecting.
3. Press the face buttons.

Pairing information is stored in the ESP32's NVS flash, so it reconnects after a reset.

## Layout

```text
main/                          app_main: NVS and GPIO setup, then starts the gamepad interface
components/gamepad_interface/  Bluepad32 platform callbacks, button state as a bitmask
bluepad32/                     Bluepad32 (external, see above)
```

## Credits

- [Bluepad32](https://github.com/ricardoquesada/bluepad32) by Ricardo Quesada does the Bluetooth gamepad handling. The platform callback structure in `gamepad_interface.c` is adapted from its custom-platform example, as marked in the file.
- Written by Joe Gould.

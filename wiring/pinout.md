# Reference hardware

The tested combination is the Anycubic Kobra Go **LCD_2.4_V0.0.4**, its original ten-wire extension cable and an ESP32-S2 Mini V1.0.0. The printer controller is independent. The [R4 carrier](../README.md) powers the screen from the S2 USB-C input. The unmodified bracket and normal guide were used on the completed build.

## Cable orientation

Power down the printer and unplug USB-C. Disconnect the display ribbon from the mainboard. Connect one end of the original straight cable to the display. Look **into the holes of the free female end**, with the center key facing **down**. A1–A10 are local position labels, not IDC numbering. The same drawing does not apply when looking directly into the male PCB connector.

```text
         FREE FEMALE END · FRONT VIEW
        ┌────┬────┬────┬────┬─────┐
        │ A1 │ A2 │ A3 │ A4 │ A5  │
        ├────┼────┼────┼────┼─────┤
        │ A6 │ A7 │ A8 │ A9 │ A10 │
        └────┴────┴─┬──┴────┴─────┘
                    ▼ key
```

| Top | Signal | S2 Mini | Bottom | Signal | S2 Mini |
|---|---|---|---|---|---|
| A1 | Encoder A | GPIO35 | A6 | Encoder B | GPIO18 |
| A2 | Knob press | GPIO33 | A7 | Chip select | GPIO12 |
| A3 | Data / command | GPIO5 | A8 | MOSI | GPIO11 |
| A4 | Backlight enable | GPIO16 | A9 | SPI clock | GPIO7 |
| A5 | Ground | GND | A10 | Panel supply | USB VBUS, 5 V |

Use GPIO numbers, not connector positions. Confirm the ground and supply pins on your own revision before powering it. Keep 5 V away from GPIOs. Use a single supply and leave the original motherboard disconnected from this cable. No panel removal is needed.

## Perfboard connections

With USB-C on the left, count C1 to C17 from left to right and F1 to F10 from top to bottom. For soldering, flip the board horizontally. C17 is now on the left. Keep the original coordinate names.

| Ribbon | Male header | S2 socket | Net |
|---|---|---|---|
| A1 | C16 F3 | C6 F10 | GPIO35 |
| A2 | C16 F4 | C5 F10 | GPIO33 |
| A3 | C16 F5 | C6 F1 | GPIO5 |
| A4 | C16 F6 | C3 F10 | GPIO16 |
| A5 | C16 F7 | C2 F10 | GND |
| A6 | C17 F3 | C4 F10 | GPIO18 |
| A7 | C17 F4 | C2 F1 | GPIO12 |
| A8 | C17 F5 | C3 F1 | GPIO11 |
| A9 | C17 F6 | C5 F1 | GPIO7 |
| A10 | C17 F7 | C1 F10 | VBUS |

[See the ten wires from the solder side](usb-c.svg). Check the [S2 Mini schematic](https://www.wemos.cc/en/latest/_static/files/sch_s2_mini_v1.0.0.pdf) and board markings before power-up. VBUS is the 5 V rail. Leave 3V3 unused.

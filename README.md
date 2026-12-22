# KobraLink Hardware · R4

[Montaje en español](MONTAJE.md) · [KobraLink Software](https://github.com/JD154/kobralink-software) · [Print files](print/) · [CAD](cad/) · [Wiring diagram](wiring/usb-c.svg) · [Pinout](wiring/pinout.md) · [References](NOTICE.md)

KobraLink connects the original **Anycubic Kobra Go display** to a **LOLIN S2 Mini (ESP32-S2)** using the stock ten-wire ribbon. The adapter mounts on the right rail in the electronics bay. The S2 receives power through USB-C and supplies the panel through the ribbon. The printer mainboard stays separate.

The tested build uses the **R4 plate**, the **normal IDC guide** and a separate **Open Bench Rail bracket**. This repository contains the mechanical designs, wiring and assembly instructions. Once the adapter is assembled, follow the [interactive setup guide](https://github.com/JD154/kobralink-software/blob/main/docs/setup.md#interactive-setup) to install the Linux service and pair the ESP32-S2.

![R4 adapter, USB-C on the left and the normal IDC guide on the right](images/adapter-r4-usb.png)

## What to print

| Part | Print | CAD |
|---|---|---|
| R4 snap-in plate | [plate-r4.3mf](print/plate-r4.3mf) | [Plate STEP](cad/plate-r4.step) |
| Normal keyed guide, 4.98 mm between ribs | [idc-guide-normal.3mf](print/idc-guide-normal.3mf) | [Guide STEP](cad/idc-guide-normal.step) |
| Assembly for clearance checks | Print the two parts above | [USB-C assembly STEP](cad/adapter-r4-usb.step) |

The assembly shows the plate, perfboard, sockets, S2 outline, IDC headers and guide. Electronic components are simplified. Cables, solder, the rail and the separate bracket are omitted. [Other fits and power options](optional/README.md) are outside the reference build.

## Parts

| Qty | Item |
|---:|---|
| 1 | Anycubic Kobra Go display, PCB `LCD_2.4_V0.0.4`, with the original keyed 2 × 5 cable |
| 1 | LOLIN S2 Mini V1.0.0 with the two outer 1 × 8 pin strips and a USB-C power cable |
| 1 | Isolated-pad perfboard, 2.54 mm pitch, 17 columns × 10 rows, 1.6 mm thick |
| 2 | 1 × 8 female headers for the removable S2 |
| 2 | Straight 1 × 5 male headers, 2.54 mm pitch, side by side for the ribbon |
| 10 | Short insulated jumpers, eight signals plus 5 V and ground |
| 1 each | PETG plate and normal guide, printed at 100% |
| 1 set | [Bracket for Open Bench Rail](https://makerworld.com/en/models/2710507-bracket-for-open-bench-rail) and two matching clips, obtained separately |

The standard bracket fit the right rail on the tested printer without modification. Check the [bracket files](NOTICE.md) and your rail profile before printing.

## Prepare the carrier

1. Print the plate flat, retaining tabs up. Print the guide on its flat base, large opening up. A starting point for PETG is 0.20 mm layers, four perimeters on the plate and three on the guide. Keep the guide cavity and the flex slots clear.
2. Cut the perfboard halfway between holes. The nominal outline is **43.18 × 25.40 mm**. Leave a little extra when cutting by hand and file to fit. Test the empty board in the plate and remove it before soldering.
3. Looking at the component side, place USB-C on the left and the ribbon on the right. Count columns from the left and rows from the top. Fit the sockets across C1–C8 on F1 and F10. Fit both male strips in C16 and C17 on F3–F7.

## Wire and verify

![Solder side, USB-C right, ten insulated jumpers](wiring/usb-c.svg)

Flip the perfboard left to right with F1 still at the top. The diagram is an example route. The coordinates in the [pin table](wiring/pinout.md#perfboard-connections) identify the solder joints. Follow the **A labels**, which are specific to this build.

1. Solder off the printed carrier with the S2 removed, all power disconnected and the ribbon unplugged. Confirm isolated copper pads. Keep wires out of the four amber support areas.
2. Route signals to F1 first, then F10. Leave insulation intact at crossings. Connect A5 to GND and A10 to VBUS directly. Each endpoint receives one jumper.
3. With the board unpowered and modules removed, meter each pair for continuity. Check neighboring contacts and verify no short between 5 V and GND. Check the actual S2 pin labels and confirm the panel supply orientation before applying power.
4. Let the solder cool. Press the guide over the black header bases, with the keyway on the right when USB-C is on the left. Check that the plug seats fully and the key blocks reverse insertion. Stop if the pins start to bend.

## Fit on the right rail

Attach the R4 plate to the bracket with its two clips. With the S2 removed, slip the USB-C end of the perfboard under the fixed hooks. Lower the ribbon end until both retaining tabs return. Check that no wire is pinched, then insert the S2.

Check the ribbon reach before securing the assembly. The reference installation works but leaves slight tension. Choose a rail position that leaves slack at both connectors. A small lateral offset toward the screen remains an open improvement. R4 preserves the tested dimensions.

Connect the original ribbon to the adapter only. Use one USB-C supply. For removal, disconnect power and the ribbon, pull the S2 out of its sockets and release the two spring tabs just enough to lift the board.

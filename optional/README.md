# Optional variations

[Return to the tested USB-C build](../README.md)

## Guide fit

Try the [normal 4.98 mm guide](../print/idc-guide-normal.3mf) first. These two variants change only the spacing between the internal ribs that grip the plastic bases. Both are unverified on the finished printer.

| Symptom | Alternative |
|---|---|
| Guide is hard to install | [Looser fit, 5.08 mm](idc-guide-loose.3mf) |
| Guide lifts when unplugging | [Tighter fit, 4.88 mm](idc-guide-tight.3mf) |

Fit the guide after soldering. Never press against the metal pins.

## JST-XH power input · design option only

The completed unit uses **USB-C**. This optional circuit was checked for nominal mechanical clearance only. No JST or separate power branches are required on the reference build.

A vertical [JST-XH B2B-XH-A with an XHP-2 housing](https://www.jst-mfg.com/product/pdf/eng/eXH.pdf) can be trial-fitted in C13 F8 and C13 F9. Verify the 2.50 mm header fits the 2.54 mm grid without forcing it. The contacts below describe a proposed harness. Verify the actual polarity with a meter.

| Regulated input | JST pad | S2 socket branch | Screen branch |
|---|---|---|---|
| Ground | C13 F8 | C2 F10, GND | C16 F7, A5 |
| +5 V | C13 F9 | C1 F10, VBUS | C17 F7, A10 |

For this variation, replace the two direct power jumpers with four branches and keep the eight signal wires unchanged. Size the converter for both loads. Keep the original printer controller disconnected from this ribbon.

**Unplug the JST before connecting USB-C, including for flashing.** On the [S2 Mini V1.0.0 schematic](https://www.wemos.cc/en/latest/_static/files/sch_s2_mini_v1.0.0.pdf), VBUS and the USB supply share the same net. Never apply 5 V to 3V3 or any GPIO.

# Microphone strip for the doorbell in the IKEA KALLSUP housing

A narrow 47.4 x 6.5 mm board with two PDM microphones. It is glued inside to the top wall of the housing and
connects to the [main board](../ESP32S3_Board/README.md) with one cable.
[Place in the housing, holes and mounting](../Enclosure/README.md).

**This is a fallback and has not been ordered on its own.** The same strip already hangs at the front edge of the
[main board rev 0.9](../ESP32S3_Board/README.md) and is broken off after bring-up. That strip is 1.6 mm thick.
If it touches the keys in the housing, use this 0.8 mm board.

Microphone strip rev 0.1. The board is routed in KiCad 10 but not made yet.

![Strip, component side](Mic_Strip_F.png)

[KiCad project](Mic_Strip.kicad_pro) · [Schematic PDF](Mic_Strip.pdf) · [KiCad schematic](Mic_Strip.kicad_sch) ·
[PCB](Mic_Strip.kicad_pcb) · [STEP assembly](Mic_Strip.step) · [Strip in the housing](../Enclosure/mic_strip/mic_strip.png)

All parts are on side F, which faces into the housing. Side B is bare: the tape goes there.

## Connection

**Connect only to J403 of the main board.** The connector is the same as on Qwiic and STEMMA QT, but the pinout
differs: do not plug their cables or modules in here.

| Pad J1 (J404 on the break-off strip) | Label | J403 | Net | Wire |
| --- | --- | --- | --- | --- |
| 1, square | 3V3 | 1 | 3V3_SW | red |
| 2 | GND | 2 | GND | black |
| 3 | CLK | 3 | PDM_CLK | yellow |
| 4 | DAT | 4 | PDM_DATA | white |

Looking at the parts with the labels reading from bottom to top, the pads are **DAT, CLK, GND, 3V3** from left to right.

Cable: a ready-made JST SH 1.0 mm plug with four AWG28 wires, 200 mm long,
[LCSC C53413421](https://www.lcsc.com/product-detail/C53413421.html). Cut it about 6 cm from the plug and solder
it to J1. Before soldering, **check the wires by pin number with a meter**; do not rely on the colours.

A STEMMA QT cable with a plug on one end also fits, for example Adafruit 4209. Its colours are misleading here:
the black wire is pin 1, that is 3V3, and the red wire is pin 2, that is GND.

Behind the plug there are only 2 mm to the lid of the housing:
[how to lay the wires and what to trim on the lid](../Enclosure/README.md).

## Schematic

- U1 (on the left when looking at the grille, X 14): L/R = GND, data on the falling CLK edge. U2 (on the right,
  X 56): L/R = VDD, data on the rising edge. Both lines are shared. The sound holes are 42 mm apart;
  Espressif recommends 40–65 mm.
- The filters, the placement of R2, R3, R4 and L1 next to the module antenna and the microphone data are explained in
  [Microphones](../ESP32S3_Board/README.md#microphones) of the main board. There the same parts are called R416–R419,
  C416, C417 and L402.
- **L1 is a 22 nH inductor; do not replace it with a ferrite bead.**

The effect of the strip on Wi-Fi has not been measured.

## Parts

The board has 9 parts, meant for factory assembly. The four wires are soldered by hand.

| References | Part | Qty per strip | LCSC |
| --- | --- | ---: | --- |
| U1, U2 | MEMSensing MSM261DDB019, bottom port | 2 | C51928210 |
| C1, C2 | 100 nF, 0402 | 2 | C1525 |
| R1–R4 | 100 Ω, 0402 | 4 | C25076 |
| L1 | Sunlord SDCL1005C22NJTDF, 22 nH, 0402 | 1 | C15178 |

## Panel

[Gerber and drill files](production/Mic_Strip_r01_Gerber.zip) · [BOM](production/Mic_Strip_r01_BOM.csv) ·
[CPL](production/Mic_Strip_r01_CPL.csv)

![Panel of three strips](Mic_Strip_panel.png)

A single strip is too narrow for machine assembly, so the files hold a ready-made **70 x 70 mm panel of three strips**.

- FR-4, 2 layers, all parts on the top side.
- **Board thickness 0.8 mm, tape 0.3 mm.** Together 1.1 mm, the same as in the housing model (0.6 mm + 0.5 mm there).
  The files do not contain the thickness.
- Pin 1 of U1 and U2 is at the triangle, top left.
- The Ø0.325 mm sound inlet of the microphone must land in the Ø0.5 mm board hole. Per the drawing, for exact alignment
  the body centre should sit 0.06 mm closer to the hole.
- The Ø0.5 mm holes under the microphones are acoustic: do not fill them and do not cover them with solder mask or flux.
  No ultrasonic cleaning and no blowing into the holes.

Break the strips off along the perforation: first the two bridges on one side, then on the other, without bending
the strip near the microphones. Remove the burrs with a needle file, with the sound holes covered by clean tape.

## To check on the prototype

- Recording from both microphones: which channel ESP-IDF calls left, and whether there are errors at the 2.048 MHz
  clock through the cable.
- Converter noise. Inductor L501 on the main board (5 V from PD 12 V) is under the left microphone, about 4 mm away.
  Compare recordings on the SJÖSS charger, on plain 5 V and on battery.
- Wi-Fi signal level with and without the strip.
- Sealing and the level difference: see the [procedure](../Enclosure/README.md).

## Checks

ERC and DRC report no violations, no unrouted connections and no differences from the schematic. The board has
18 tented vias, 0.55/0.30 mm, none in a pad. Epoxy via filling is not needed. The panel passes DRC as well.
In the housing model the strip with its cable clears everything.

The schematic takes the microphone and GND symbols from the main board library
(`../ESP32S3_Board/Board.kicad_sym`, see `sym-lib-table`), so open [Mic_Strip.kicad_pro](Mic_Strip.kicad_pro)
inside the full repository.

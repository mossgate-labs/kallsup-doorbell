# BLE bell push: PB-03F and CR2450

**Not developed further.** Rev 0.1 is a draft: the board is routed, but was never made or tested, and there is no firmware.
The files stay here for anyone who wants to continue.

A wireless bell push for the door. It is off almost all the time (Off mode, 0.57 µA). A press wakes
it up, it sends Bluetooth LE advertisements for about 3 seconds and switches off again. The
[main board](../ESP32S3_Board/README.md) receives them.

![Bell push in the Hammond 1551F enclosure](BLE_Button_housing.png)

KiCad 10 project: open `BLE_Button.kicad_pro`.

| File | What it is |
| --- | --- |
| [BLE_Button.pdf](BLE_Button.pdf) | Schematic |
| [BLE_Button.step](BLE_Button.step) | 3D model of the board with parts and cell |
| [Lid_drilling.pdf](Lid_drilling.pdf) | Lid drilling template, 1:1 scale |
| [Hammond_1551F_drilled.step](Hammond_1551F_drilled.step) | Enclosure with the holes. Modelled from the Hammond drawing, not a manufacturer file |

## 1. Board

| Component side | Cell side |
| --- | --- |
| ![Component side](BLE_Button_F.png) | ![Cell side](BLE_Button_B.png) |

- 31.9 x 29.9 mm, 37.4 x 29.9 mm with the module antenna. Two layers, **1.0 mm thick**.
- The cell sets the size: with the holder tabs it is 29.1 mm long, and the button has to fit next to
  the module. The outline is fitted to the enclosure, so the board sits in it without screws.
- The antenna overhangs the board edge. There is no copper and no cell under it.
- All parts can be soldered with an iron: 0805, 1206 and SOT-23 packages, extended pads for the
  module and the button.
- The bottom row of module pins (9-14) is not used and need not be soldered.

The negative contact is bare copper under the cell, so the surface finish matters. **OSP is not
suitable:** the copper under the contact will oxidise. Use HASL or ENIG.

## 2. Schematic

| PB-03F pin | Connected to |
| --- | --- |
| P15 (1) | Button SW1 to GND, pull-up R1 1 MΩ, C4 10 nF. Wakes the module on a falling edge |
| P14 (7) | Cell voltage through R5, for a low-battery warning |
| P7 (4) | LED D1, on at high level |
| P9, P10 (22, 21) | UART for flashing, through R3 and R4 |

P15 and P7 are the pins of the button and the red LED on the PB-03F-Kit development board.

- **C1 and C2** (2 x 100 µF) supply the transmitter current: an old or cold cell sags even at 10 mA.
- **Q1** protects the module if the cell is inserted the wrong way round. It does not protect the
  cell: a reversed cell is shorted through the holder. The positive side faces out; the board is
  marked "+ OUT".

## 3. Cell life

Estimate, not a measurement:

| Consumption | Per year |
| --- | --- |
| Off mode, 0.57 µA | 5 mAh |
| 10 presses a day, 0.003 mAh each at most | up to 10 mAh |
| Leakage of C1 and C2 | usually small; up to 50 mAh if both are at their datasheet limit |

A CR2450 holds about 620 mAh. By consumption alone this lasts for decades; with the worst-case
capacitor leakage, about nine years. In practice the ageing of the cell limits the life to about
10 years.

Ai-Thinker specifies at least 2.7 V for the module; the PHY6252 chip itself runs from 1.8 V. Only a
test will show how a nearly empty cell behaves in frost.

## 4. Parts

All parts are hand-soldered.

| Reference | Part | LCSC |
| --- | --- | --- |
| U1 | Ai-Thinker PB-03F module | C2980027 |
| BT1 | Cell holder MYOUNG MY-2450-03 | C2988622 |
| SW1 | Button HX 12x12x7.3TPFT-B | C36498966 |
| C1, C2 | 100 µF 6.3 V 1206, CL31A107MQHNNNE | C15008 |
| Q1 | AO3401A | C15127 |
| C3 | 100 nF 0805, CC0805KRX7R9BB104 | C49678 |
| C4 | 10 nF 0805, CL21B103KBANNNC | C1710 |
| D1 | Red LED 0805, NCD0805R1 | C84256 |
| R1 | 1 MΩ 0805 | C17514 |
| R2 | 330 Ω 0805 | C17630 |
| R3, R4, R5 | 1 kΩ 0805 | C17513 |
| | CR2450 cell | C56314177 |
| | Button cap Omron B32-1610, Ø9.5 mm | [TME](https://www.tme.com/ca/en/details/b32-1610/microswitches-tact/omron-electronic-components/) |
| | Enclosure Hammond 1551FGY (grey) or 1551FBK (black) | [Rapid](https://www.rapidonline.com/hammond-1551fgy-miniature-plastic-enclosure-50-x-35-x-15-grey-30-4508), [Bürklin](https://www.buerklin.com/en/p/hammond/general-purpose-enclosures/1551fgy/61H2081), [RS](https://uk.rs-online.com/web/p/general-purpose-enclosures/7417379) |

There are no Gerber files: plot them from `BLE_Button.kicad_pcb`. The bare board is 1.0 mm thick, with HASL or ENIG.

## 5. Hammond 1551F enclosure

A ready-made ABS box, 50 x 35 x 15 mm, closed with two screws. The board lies on the base with the
cell holder down. The screw posts hold it lengthwise, the walls crosswise.

- The lid needs two holes: Ø10.5 mm for the button cap and Ø2.5 mm for the LED. Print
  [Lid_drilling.pdf](Lid_drilling.pdf) at 100 % scale for the positions.
- 1.1 mm is left above the module. Put a strip of soft foam, 1.5-2 mm thick, there: it holds the
  board down.
- The button cap stands 5.3 mm above the lid.
- A 1.6 mm board does not fit: the button would hit the lid.
- To change the cell, remove the lid and take the board out. The base stays on the wall.

Checked on a model built from the Hammond drawing of 2023-08-31: the board touches nothing, also
when shifted by 0.3 mm in any direction. The smallest gap to the enclosure at the board edges is
0.3 mm, from the button to the lid about 0.5 mm. A real enclosure has not been measured.

**The enclosure is not sealed.** RS lists it as IP54, but the button hole removes this protection.
It suits a porch or a place under a canopy. Where rain can reach it, cover the button with a film or
use another enclosure.

Enclosures that were not chosen:

| Enclosure | Why not |
| --- | --- |
| SZOMK AK-R-240, round push Ø50 x 14 mm with a cell compartment (AliExpress) | Looks like a real bell push, but there is no drawing. From the photos the PB-03F does not fit beside the central button; a sample and a round board are needed |
| RF Solutions ENCL-KIT1, 66 x 36 x 17 mm, up to IP65 | Made for a 23A battery; the screw passes through the board where the cell is |
| Hammond 1551G, 50 x 35 x 20 mm | Same area, but 5 mm taller: the button cap would barely come out of the hole |

## 6. Module firmware

The SDK is open: [AiThinker-Open-BlueTooth-PB-03](https://github.com/Ai-Thinker-AIoT/AiThinker-Open-BlueTooth-PB-03).
Its sources are marked as Phyplus property, so they are not included in this repository.

Flashing:

1. **Remove the cell.** Otherwise the adapter charges it.
2. Solder a USB-UART adapter with 3.3 V levels to the pads: 3V3 and GND to its supply, board TX to
   adapter RX, board RX to adapter TX.
3. Start the flashing tool, for example `rdwr_phy62x2.py` from [pvvx/THB2](https://github.com/pvvx/THB2).
4. Remove and reapply 3V3: the module has no reset pin, and the boot loader answers only right after
   power-up. It may take several attempts.

This procedure is checked against the documentation only.

## 7. Assembly

1. Component side: small parts first, then the module, the button last.
2. Cell side: the cell holder. Put the iron tip into the gap between the two tabs at each end. Do
   not tin the negative pad: a solder bump would lift the cell.
3. Check that 3V3 and GND are not shorted, then flash the module.
4. Fit the button cap after soldering: heat deforms it.
5. Insert the cell with the positive side out.

A metal door behind the enclosure shortens the range a lot. Test the place before you stick the
enclosure on.

## 8. Checks

| Check | Result |
| --- | --- |
| ERC | 0 errors, 0 warnings |
| DRC | 0 violations, 0 unconnected items |
| Schematic and PCB parity | no differences |
| Fit in the enclosure (3D) | no contact |

The footprints of the PB-03F, the cell holder and the button follow the manufacturers' drawings.
The 3D models of the module, the holder and the button cap are simplified; the button is shown with
a C&K PTS125 model of the same size.

## 9. What is missing

- A first assembled board.
- Write the firmware: wake on P15, advertise the press counter and the cell voltage, switch off.
- Make the main board receive these advertisements and tell its own bell push from others.
- Measure the Off-mode current and the range on an assembled bell push.

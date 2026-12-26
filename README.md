# Smart Door Bell

<p align="center">
  <img src="RGB_Clock/KALLSUP-RGB.gif" width="420" alt="The doorbell with the optional clock ring around the speaker grille">
</p>

A doorbell built into the housing of an IKEA KALLSUP Bluetooth speaker. The speaker keeps its housing,
loudspeaker, Li-ion cell, keys and front panel. Its electronics give way to a new main board with an
ESP32-S31 or ESP32-S3 module. The board charges the cell, plays any melody from a microSD card and is
controlled from a phone over Wi-Fi.

The bell push outside the door is wired to the main board. An optional ring of 72 RGB LEDs around the speaker grille
shows the time.

## At home

Somebody rings: the doorbell chimes and the clock ring flashes. The players start muted, so turn the sound on.

https://github.com/user-attachments/assets/d4e08284-c2b8-4f4b-a4e7-8d1cae48814a

The rest of the time it is a clock and a speaker, a cube with 70 mm sides.

| Next to the computer (no sound) | In the kitchen, with music |
| --- | --- |
| https://github.com/user-attachments/assets/16d39460-de87-4639-96e2-62f05ee639b7 | https://github.com/user-attachments/assets/5c75cb96-c78f-4fbf-8364-54f1d3d27cd8 |

These are renders of the CAD model. There is no firmware yet, so the lights and the sound show the idea.

## Features

- **Sound.** Melodies from a microSD card (4-bit SDMMC) through the speaker's own 4 Ω, 3 W loudspeaker.
  AW88298 class-D amplifier with a built-in boost converter, so the bell is loud on battery too.
- **Phone.** Control over Wi-Fi. With the ESP32-S31 module the phone can also play music on the doorbell
  over Bluetooth Classic (A2DP), as on an ordinary speaker. Both modules have Bluetooth LE.
- **Microphones.** Two PDM MEMS microphones, 42 mm apart, on a strip behind the top wall of the housing.
  They meet Espressif's ESP-SR requirements for microphones and microphone pairs.
- **Power.** USB-C input with USB PD 12 V (designed for the IKEA SJÖSS 20 W charger) or plain 5 V from any
  USB port. The 14500 Li-ion cell of the speaker, with a charger and protection, keeps the bell working
  without the charger.
- **Controls.** The original keys of the speaker press two buttons on the board; an RGB status LED sits
  under the light guide of the housing.
- **Bell push.** Dry-contact input for a wired push (terminal J301, not fitted by default). A draft of a
  wireless [BLE bell push](BLE_Button/README.md) is in the repository, but it is not developed further.
- **Clock ring (optional).** 60 + 12 SK6805-EC14 LEDs around the grille, powered and driven by the main
  board through a three-wire cable.
- **USB host (optional).** A second USB-C port, J102, supplies 5 V up to 1.5 A to an external USB device.
- **Helper MCU.** A CH32V003 drives the status LED and the clock ring data, measures the input and cell
  voltages and reads the charger status, and talks to the ESP module over I2C.
- **Touch buttons (optional).** With the ESP32-S31, wires from four pads lead to pieces of copper foil behind the
  plastic of the housing.
- **Motion sensor (optional).** An LSM6DS3TR-C accelerometer and gyroscope for gestures: turn the cube on its
  side, pick it up, rotate it or knock on it. It can wake the board from sleep through the helper MCU.

## Boards

| | Board | What it is |
| --- | --- | --- |
| <img src="ESP32S3_Board/ESP32S3_Board_F.png" width="150" alt="Main board, side F"> <img src="ESP32S3_Board/ESP32S3_Board_B.png" width="150" alt="Main board, side B"> | [**Main board**](ESP32S3_Board/README.md), rev 0.9 | 6-layer board in the slots of the speaker housing. ESP32-S31-WROOM-1 or, with two 0 ohm jumpers fitted, ESP32-S3-WROOM-1. Side F is meant for factory assembly; 20 parts on side B are soldered by hand. The microphone strip hangs on the front edge and is broken off after bring-up. KiCad 10 project, schematic PDF, STEP, Gerber, BOM and placement files. |
| <img src="RGB_Clock/RGB_Clock_F.png" width="150" alt="Clock ring, front"> | [**Clock ring**](RGB_Clock/README.md), rev 0.2 | Optional two-layer ring around the speaker grille with 72 RGB LEDs, JST PH cable to J303 of the main board. 1:1 fitting template, production files and an [interactive simulator](RGB_Clock/KALLSUP-RGB.html) (download it and open it in a browser; it works offline). |
| <img src="Mic_Strip/Mic_Strip_F.png" width="310" alt="Microphone strip"> | [**Microphone strip**](Mic_Strip/README.md), rev 0.1 | Fallback: the same microphone strip as a separate 0.8 mm board, 47.4 x 6.5 mm. Needed only if the 1.6 mm strip broken off the main board is too thick for the housing. |
| <img src="BLE_Button/BLE_Button_F.png" width="150" alt="BLE bell push board"> <img src="BLE_Button/BLE_Button_housing.png" width="150" alt="BLE bell push in its enclosure"> | [**BLE bell push**](BLE_Button/README.md), rev 0.1 | Wireless bell push: PB-03F Bluetooth LE module and a CR2450 cell in a Hammond 1551F enclosure, with a lid drilling template. Draft, not developed further. |

## Housing

The [Enclosure](Enclosure/README.md) folder holds a FreeCAD and STEP model of the KALLSUP housing,
measured from a real speaker, with the main board, the microphone strip and the cables of the strip and
the clock ring in place. The openings that the lid and the top wall need are in the model.

<p align="center">
  <img src="Media/inside.png" width="860" alt="Translucent view from the back with the names of the boards and connectors: USB for charging, USB for external devices, place for an external button connector, microphones, radio module, clock ring, loudspeaker, battery">
</p>

## Assembly

The speaker is opened from below: two screws hold the back cover. Its keys, loudspeaker and cell stay where they
are, only the old board comes out. You need a small screwdriver, a drill with 1.5 mm and 2 mm bits, a burr or a knife
for the windows and ribs, a soldering iron, a crimping tool for the plug of the clock ring and double-sided tape.

The whole assembly in a minute and a half:

https://github.com/user-attachments/assets/b5911339-5c83-43c0-89ec-a06d03aa7aae

<p align="center">
  <img src="Media/assembly-steps.jpg" width="860" alt="Assembly in 16 steps, from the ready-made speaker to the doorbell">
</p>

The film and the pictures are renders of the CAD model. Nobody has built a unit this way yet. The dimensions of the
holes, windows and cables are in the [Enclosure](Enclosure/README.md) folder.

The design files are made with KiCad 10 and FreeCAD 1.1.

## Status

The main board, the clock ring and the microphone strip are designed. Nothing has been tested on hardware yet, and
there is no firmware yet.

- [ ] Main board: bring-up, firmware for the ESP module and for the CH32V003 helper MCU
- [ ] Microphone strip: check that the keys clear it, break it off after bring-up
- [ ] Clock ring: check the cable fit, LED orientation, shutdown current and regulator temperature

## License

The hardware design files are licensed under the
[CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0).

IKEA, KALLSUP and SJÖSS are trademarks of Inter IKEA Systems B.V. This project is not affiliated with
or endorsed by IKEA.


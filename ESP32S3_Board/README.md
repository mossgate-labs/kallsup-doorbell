# Main board: ESP32-S31 or ESP32-S3

**Rev 0.9 prototype. Not tested on hardware yet. Firmware is not written yet.**

The main board replaces the electronics of the IKEA KALLSUP speaker. The housing, the loudspeaker and the Li-ion
cell stay. The board sits in the same housing slots as the IKEA board: see [Enclosure](../Enclosure/README.md).
Project overview: [README](../README.md).

What is on the board:

- Module U301 on the bottom side: ESP32-S31-WROOM-1-N16R16V by default, or ESP32-S3-WROOM-1-N8R2 on the same
  footprint with two 0 Ω jumpers fitted. See [Two module options](#two-module-options).
- USB-C J101: power input (USB PD 12 V from an IKEA SJÖSS 20 W adapter, or plain 5 V), firmware upload and console.
- USB-C J102, optional: USB host port with 5 V up to 1.5 A for an external USB device.
  See [USB host port J102](#usb-host-port-j102-optional).
- 1S Li-ion cell (14500, 750 mAh) with protection and a 0.36 A charger.
- Class D amplifier AW88298 with a built-in boost converter, for the 4 Ω 3 W loudspeaker of the housing.
- Two PDM microphones on a strip at the front edge. The strip is broken off after bring-up.
  See [Microphone strip](#microphone-strip).
- microSD card in 4-bit SDMMC mode, with both modules.
- Helper MCU U304 (CH32V003): status LED, clock ring data, three voltage inputs, three status inputs.
  See [Helper MCU U304](#helper-mcu-u304).
- Motion sensor U305 (LSM6DS3TR-C), optional: accelerometer and gyroscope. The board works without it.
  See [Motion sensor U305](#motion-sensor-u305-optional).
- Output J303 (5 V and data) for the [clock ring](../RGB_Clock/README.md).
- Four touch inputs J304, optional, with the ESP32-S31 only. See [Touch buttons J304](#touch-buttons-j304-optional).
- Input J301 for a wired bell push (not fitted by default), buttons RESET, S1 (BOOT) and S2, RGB status LED under
  the light guide of the housing.

The board is designed for factory assembly of side F, except J102. The 20 parts of side B, the four wires of the
microphone strip and, if used, the wires of the touch buttons are soldered by hand: see
[Hand-soldered parts](#hand-soldered-parts). All files are listed below.

Open `ESP32S3_Board.kicad_pro` in KiCad 10. Without KiCad, see the schematic in [ESP32S3_Board.pdf](ESP32S3_Board.pdf)
and the board in [ESP32S3_Board.step](ESP32S3_Board.step). The PDF, STEP and Gerber files are exported from KiCad 10.

## Files

| File | What it is |
| --- | --- |
| `ESP32S3_Board.kicad_pro` | KiCad 10 project |
| `ESP32S3_Board.kicad_sch` | Root sheet with six sub-sheets |
| `usb.kicad_sch` | Sheet USB: USB-C J101 and J102, power switches of J102 and their control, USB switch U102 |
| `dc_dc.kicad_sch` | Sheet DC_DC: USB PD input, plain 5 V input, 5 V and 3.3 V converters, power of the clock ring |
| `power.kicad_sch` | Sheet Power: cell, protection, charger, system rail VSYS, voltage dividers |
| `mcu.kicad_sch` | Sheet MCU: module, buttons, U304 with the status LED, motion sensor U305, bell push input, touch inputs, UART pads, clock ring output, GPIO table |
| `audio_sd.kicad_sch` | Sheet Audio_SD: amplifier and its 1.8 V regulator, microphone strip connector, microSD, power switch 3V3_SW |
| `mic_strip.kicad_sch` | Sheet Mic_Strip: microphones U403, U404, their filters and the cable pads J404 |
| `ESP32S3_Board.kicad_pcb` | PCB: 6 layers, 51 x 61.1 mm, 51 x 69.2 mm with the microphone strip, cut-out under the module antenna |
| [ESP32S3_Board.pdf](ESP32S3_Board.pdf) | All schematic sheets |
| [ESP32S3_Board.step](ESP32S3_Board.step) | Board with parts, in housing coordinates (see [Outline](#outline-and-fit-in-the-housing)) |
| `ESP32S3_Board_F.png`, `ESP32S3_Board_B.png`, `ESP32S3_Board_SD.png` | Renders from KiCad |
| `ESP32S3_Board_dnp.png` | Places left empty and the break lines of the microphone strip |
| [production/ESP32S3_Board_r09_Gerber.zip](production/ESP32S3_Board_r09_Gerber.zip) | Gerber and drill files, rev 0.9 |
| [production/ESP32S3_Board_r09_BOM.csv](production/ESP32S3_Board_r09_BOM.csv), [production/ESP32S3_Board_r09_CPL.csv](production/ESP32S3_Board_r09_CPL.csv) | BOM and parts placement, both sides, rev 0.9 |
| [ESP32S3_Board_r09_hand_solder_bom.csv](ESP32S3_Board_r09_hand_solder_bom.csv) | Hand-soldered parts and cables for five boards: part numbers and quantities |
| [ESP32S3_Board_r09_digikey_order.csv](ESP32S3_Board_r09_digikey_order.csv), [ESP32S3_Board_r09_digikey_order.txt](ESP32S3_Board_r09_digikey_order.txt) | The same list as a DigiKey order: DigiKey part numbers, quantities, references |
| `Board.kicad_sym`, `sym-lib-table` | Project symbols: ESP32-S3_S31-WROOM-1 (the ESP32-S3-WROOM-1 symbol with pads 44, 46, 50, 52, 54 and 55), AW88298QNR, CH221K, DM3D-SF, ETA1061V50S2G, FS8205A in SOT-23-6 (HJ8205 is fitted), LSM6DS3TR-C, MSM261DDB019, SN74LV1T125DBVR, TPS25200DRV, TPS2553DBV, TPS565201DDCR, TPS63001DRC, USBLC6-2SC6 (SRV05-4 is fitted) and a bar-style GND symbol |
| `Board.pretty/`, `fp-lib-table` | Project footprints: ESP32-S3-WROOM-1 with pads 44, 46, 50, 52, 54 and 55 for the ESP32-S31, a Ø0.5 mm plated hole in each of them, no tracks allowed under pads 42–61, and a 2 mm plated hole in the exposed pad; RGB LED 1615; button 6 x 6 mm, 7.5 mm high; DM3D-SF with a model of an inserted card; USB-C Hanbo MC-121-L100 and WBQFN-24 of the AW88298, both from the datasheet drawings; LGA-14 of the motion sensor with long pads for hand soldering; wire pads of the strip and of J304 |
| `Board.3dshapes/` | 3D models for them: microSD card, LED; J303 (JST S3B-PH-SM4-TB), SW301 (XKB TS-1187A) and the 7.5 mm buttons S1 and S2, drawn from the manufacturer drawings; simple models of JST ZH B3B-ZR, USB-C Hanbo MC-121-L100, WBQFN-24 and QFN-20 (envelope) |

## Two module options

The ESP32-S31-WROOM-1-N16R16V is the default because of Bluetooth Classic: a phone can play music through the
doorbell as through an ordinary speaker (A2DP). The ESP32-S3 has Bluetooth LE only. Both modules have the same size,
pads 1–40, exposed pad (EP) and antenna cut-out. The board is the same; the ESP32-S3 needs two more jumpers. The
firmware differs, and so do the GPIO numbers on the same pads: both columns are in the [GPIO map](#gpio-map).
**IO numbers in the rest of this document are for the ESP32-S3.**

| | ESP32-S31-WROOM-1-N16R16V (default) | ESP32-S3-WROOM-1-N8R2 |
| --- | --- | --- |
| Bluetooth | LE 5.4 and Classic (A2DP) | LE 5 |
| CPU, memory | RISC-V, 16 MB flash, 16 MB PSRAM | Xtensa, 8 MB flash, 2 MB PSRAM |
| ESP-IDF | 6.1 or newer; ESP-SR support is preliminary | any current version |
| microSD | SDMMC, 4 bits; the SD/MMC controller works only on IO20–IO25, which are pads 15–20 | SDMMC, 4 bits |
| USB host on J102 (option) | separate USB host on pads 54 and 55 under the module | shared USB, switched by U102 |
| Touch buttons on J304 (option) | 4 inputs, pads 44, 46, 50 and 52 under the module | no |
| Programming and console via J101 | USB Serial/JTAG, works at the same time as J102 | USB Serial/JTAG while USB_SEL = 0 |
| Wi-Fi 802.11b transmit, peak current | 375 mA | 355 mA |

The S31 data come from the preliminary datasheets of the
[module v0.5](https://documentation.espressif.com/esp32-s31-wroom-1_wroom-1u_datasheet_en.pdf) and the
[chip v0.6](https://documentation.espressif.com/esp32-s31_datasheet_en.pdf). Check for newer versions before buying.
Neither module has been tested on this board.

With the ESP32-S3, use a module with 2 MB PSRAM or without PSRAM (N8R2, N16R2, N4R2). Modules with Octal PSRAM
(N8R8, N16R8) do not fit: they use IO35–IO37 for memory, and these pins are used on this board.
The ESP32-S31 has no such limit: its PSRAM takes no module pads.

### Jumpers

0 Ω, 0402. The factory assembles the board for the S31, without jumpers.

- **ESP32-S3:** fit R111 and R112 on side B by hand. They connect D+ and D− of J102 to the USB switch U102. Their
  numbers are printed on the board.
- **ESP32-S31:** leave R111 and R112 empty. J102 is wired straight to module pads 55 (D+) and 54 (D−).

### Soldering the ESP32-S31

Six pads under the module are used, 0.4 x 0.8 mm each: 54 (D−) and 55 (D+) for the USB host on J102, and 44, 46, 50
and 52 for the [touch buttons](#touch-buttons-j304-optional). A soldering iron cannot reach them from the side. Each has a
plated Ø0.5 mm hole instead and is soldered through it from side F. No hot air is needed. Only the S31 has these pads.

1. Tin these pads of the module thinly and evenly. Apply flux.
2. Place the module on pads 1–40, tack two pins at opposite corners and check the position. The module must lie flat
   on the board.
3. Solder pads 1–40 along the edge, and the EP through the 2 mm hole from side F.
4. From side F, heat the holes with a fine tip. Put it on the tab of the pad: at 54 and 55 on the side away from R501, at
   44, 46 and 50 away from C204 and R219, whose VSYS pads are 0.4 mm away. Use 0.3 mm solder and only a little: excess can
   flow under the module and short to the EP, 0.25 mm away.
5. With a multimeter, check that the USB lines are not shorted to each other, to GND or to PD_RAW (the near pad of R501
   is only 0.25 mm away). Put the probes on the empty places R111 and R112, on the pads nearer to the rear edge of the
   board: D+ at R111, D− at R112. The meter cannot show whether pads 54 and 55 themselves are soldered: ESD102 sits on
   the same lines. Check them with a USB device in J102.
6. Check the touch lines on the pads of J304. There are 1 kΩ resistors between them and the module: a short to GND or VSYS
   reads about 1 kΩ, a short between two lines about 2 kΩ.
7. Solder J403 after the module: there is 0.8 mm between them.

This way of soldering has not been tried on hardware yet. Pads 54 and 55 can stay unsoldered without a USB host on J102,
and 44, 46, 50 and 52 without touch buttons: everything else, including programming through J101, does not depend on them.
With the ESP32-S3 all six holes stay empty.

The other S31 pads under the body (42, 43, 45, 47–49, 51, 53, 56–61) are not connected. The copper under them is covered
with solder mask on purpose: open copper 0.2 mm from the holes would help solder to bridge. No tracks or vias run under
them; the footprint of U301 forbids it. The footprint is made for soldering the module by hand: the six pads have no
paste, so a reflow oven would not solder them.

**Charging is off until the S31 firmware runs.** At start the S31 pulls MAX_LOAD to 1 itself. Charging and J102 are
enabled when the firmware sets it to 0. With a blank or hung module the cell does not charge from J101.

### Sleep and wake-up of the ESP32-S31

| Mode | Module current, datasheet | Wakes it |
| --- | --- | --- |
| Light sleep | 0.05–0.07 mA; with PSRAM on, from 0.17 mA | timer, any GPIO, BLE and Wi-Fi |
| Deep sleep | 0.012 mA, radio off | timer, S2 (BTN2), wired bell push J301 (BELL), U304 (AUX_INT) and through it the motion sensor U305 |

- The [BLE bell push](../BLE_Button/README.md) needs light sleep: in deep sleep the module does not hear it.
- S1 (BOOT) wakes the S31 only from light sleep, S2 from either.
- This is the current of the module alone, without the rest of the board. Measure the current with BLE reception on
  hardware.
- U304 must sleep too while the module sleeps. Measure its current on hardware.

## Schematic

The sheets are connected by global labels, power by power symbols. On the MCU sheet local labels connect the UART,
the AUX lines, the LED and the ring data. Reference numbers follow the sheets: 1xx USB, 2xx power, 3xx module,
4xx audio, microSD and microphones, 5xx 5 V input.

The parts list is in the schematic. The `Assembly` field is `Factory` or `Hand`. Parts marked DNP are not
fitted: J301, J302, R206, R218, and the ESP32-S3 jumpers R111, R112. The bottom-side parts, except U301 and U305, are
marked `Factory` too; they are soldered by hand when only side F is factory-assembled.

The USB ESD protection is drawn with a USBLC6-2SC6 symbol, but an SRV05-4 in the same package is fitted: four channels
on pins 1, 3, 4 and 6, with pins 1 and 6, and 3 and 4, on the same net, so two channels protect each line. On ESD101
and ESD102 I/O1 is on D− and I/O2 on D+; on ESD103 I/O1 is on CC1 and I/O2 on CC2.

### USB

- J101 and J102 are on side F. Same connector, different roles.
- J101 is the power input: IKEA SJÖSS 20 W with PD 12 V / 1.67 A, or plain 5 V. A PC port both powers and programs
  the board; no charged cell is needed. Rd 5.1 kΩ on CC1 and CC2 (R101, R102).
- U102 FSUSB42 switches the only USB port of the ESP32-S3: USB_SEL = 0 – J101 (default, for programming),
  USB_SEL = 1 – J102 through R111 and R112. The ESP32-S31 has two USB ports: J101 goes through U102, J102 goes
  straight to pads 54 and 55.
- Protection: SRV05-4 on D+ and D− of both connectors and on CC of J102, SMF13A on PD_RAW and at the bell push input,
  SMF5.0A on J102.

### USB host port J102 (optional)

J102 is a USB host port with a 5 V supply up to 1.5 A for an external USB device. It is not in the BOM and CPL, and the
Gerber has no paste openings for it. Copper, mask openings and holes are there. If a USB host is needed, solder a Hanbo
MC-121-L100 (LCSC C6332277, not sold by DigiKey) by hand, the same part as J101. The renders and the STEP show J102
fitted, to check the housing. The lid needs a [second window](../Enclosure/README.md#main-board-in-the-housing) for it.

The BOM and CPL include the J102 support parts: U101, U204, Q204, D102, ESD102, ESD103, C102–C105, C211,
R103–R109, R220, R221. They stay so that only the connector has to be added later.

- Rp 12 kΩ to 3.3 V on CC advertises 1.5 A. HOST_CC (ADC of U304) shows whether a device is connected: about 3.3 V –
  no, about 2.1 V – yes (Rd 5.1 kΩ in the device).
- U101 TPS2553 feeds 5 V to J102: load up to 1.5 A (R109 15.8 kΩ 1 %, limit 1.51–1.73 A). Enable:
  HOST_EN = HOST_REQ AND NOT MAX_LOAD. Fault output: HOST_FLT_N. The switch blocks reverse current from J102.
- U204 TPS2553 (R220 200 kΩ, limit 0.12–0.16 A) feeds 5 V from LED_5V to J102 while U101 is off (no adapter, or
  MAX_LOAD = 1): the USB link with the device stays, without charging it. On battery this needs RGB_EN = 1 (U302 on)
  and HOST_REQ = 1.
- U101 takes 5 V only from J101, so a device on J102 is not charged from the cell.
- **A charger in J102 neither powers nor damages the board.** Over a C-to-C cable it does not turn its 5 V on: J102 has
  no Rd on CC. Over an A-to-C cable 5 V reaches VBUS_HOST but goes no further: U101 and U204 block reverse current when
  off (leakage up to 1 µA), and switch off within about 4 ms when on. HOST_CC then reads "no device". Only a
  non-standard supply that gives more than 7 V at once is dangerous: that is the limit of the TPS2553
  ([datasheet](https://www.ti.com/lit/ds/symlink/tps2553.pdf)). J101 and J102 look the same: charge only through J101.
- ESP32-S31: USB_SEL is always 0, J101 stays with programming and the console.
- ESP32-S3: one USB port for both connectors. USB_SEL = 1 gives it to J102, and USB on J101 is gone meanwhile.
- Cable from J102: at most 5 m (USB 2.0 limit) and with thick power wires. The voltage drop in the cable reduces the
  current the device can take.

### Power input and converters

- Design adapter: IKEA SJÖSS 20 W ([PDF](https://www.ikea.com/pdoc/00019_2583280_2_100.pdf)),
  profile **USB PD 12 V / 1.67 A**. CH221K (U501) requests 12 V (R502 47 kΩ from CFG to VDD). PD_RAW does not feed the
  5 V loads directly. U502 [TPS565201](https://www.ti.com/lit/ds/symlink/tps565201.pdf) makes 5.016 V nominal, 4.89 to
  5.15 V with 1 % resistors: VOUT = 0.76 V x (1 + 56k / 10k). D503 enables U502 when the input is above about 6–7 V, but
  it does not check the PD contract. Do not rely on protection against a wrong 20 V contract or a weak adapter.
- **Plain 5 V (PC port, charger without PD) also powers the board.** U503
  [TPS25200](https://www.ti.com/lit/ds/symlink/tps25200.pdf) passes PD_RAW to VBUS_IN while the input is below 7.6 V
  (6.8–8.45 V). Current limit 2.62–2.96 A (R507 34.8 kΩ), output at most 5.55 V. With PD 12 V U503 is off and U502
  makes 5 V.
  - 5 V / 3 A adapter: total load up to 2.6 A; watch the droop on VBUS_SENSE.
  - PC port with 500 mA: MAX_LOAD = 1 (no charging, no J102) and no bright ring.
- U203 TPS63001 makes 3.3 V from VSYS, buck-boost. The available current depends on VSYS.
- C101 + C502 + C503 + C508 = 8.0 µF at the input (C502 6.8 µF 25 V 0805). At the 5 V output C505, C506 and C509,
  3 x 22 µF 16 V: together about 25 µF at 5 V.

### Cell and system power

- Cell: 1S 14500, 750 mAh, on J201 (JST ZH, 1.5 mm pitch, vertical): 1 – BAT+, 2 – NTC, 3 – cell minus.
- Protection U201 DW01A and Q201 HJ8205 with R201, R202 and C201 is fitted. **Do not fit R218**: it bypasses the
  protection. A [KALLSUP teardown](https://github.com/CaputoDavide93/Kallsup-Sendspin-Music-Assistant) does not
  confirm a protection circuit inside the cell. Discharge goes straight through Q203: BAT+ → Q203 → VSYS, without a
  current limiter.
- From the cell: at most 1 A continuous, more only for the length of a ring. C213 and C214 (470 µF 10 V each on VSYS,
  8 mm high, on side F) hold VSYS during audio peaks. The current is limited by the firmware (amplifier limit,
  brightness) and by the protection U201, Q201. Loud sound is possible without the adapter.
- Charger U202 TP4056, 0.36 A (R203 3.3 kΩ), half the capacity of the cell. The NTC of the cell (10 kΩ, B3950) with
  R204 and R205 enables charging at 1…46 °C; without an NTC fit R206. MAX_LOAD = 1 disables charging and J102.
  CHRG_N and STDBY_N go through 10k/12k dividers to PC0 and PC3 of U304.
- System rail VSYS: from VBUS through D201 SS34, or from the cell through Q203 AO3401A. While VBUS is present, Q203 is
  off and the TP4056 charges only the cell. Without a cell the board runs from J101 through D201. Charging then does
  not start: without an NTC the TEMP pin sits at 91 % of VBUS, and the TP4056 charges only below 80 %.
- ADC dividers, both read by U304:
  - VBUS_SENSE = PD_RAW x 0.18, draws current only from J101: 0 V – cell, 0.9 V – 5 V input, 2.16 V – PD 12 V.
    The firmware chooses the current budget from it.
  - VBAT_SENSE = VBAT / 2, 1 MΩ + 1 MΩ, about 2 µA from the cell. C208 (100 nF) gives the ADC a low source impedance.

### Power budget

- Estimated 5 V current: J102 1.50 A + ring 1.10 A + charging 0.36 A + audio 3 W / (4.5 V x 0.8) +
  logic 3.3 V x 0.753 A / (4.5 V x 0.85) ≈ **4.44 A**. **All of them at once is not allowed**: that is about 25.3 W at
  the input at 88 % efficiency. U502 is rated for 5 A, but 20 W at this efficiency gives about 3.5 A at 5.016 V.
- Planned budget: **3 A**. This is not a hardware cut-off. The firmware manages it by operating modes, not by
  measuring current.
  - Clock ring up to 100 mA, logic, amplifier idle, J102 and charging: 0.10 + 0.65 + 1.50 + 0.36 = 2.61 A.
  - Full white and 3 W audio, without J102 and charging: 1.10 + 0.83 + 0.65 ≈ 2.58 A, about 14.7 W from the
    adapter without cable losses.
- **MAX_LOAD** (IO45) drives Q202 (sheet Power) and Q204 (sheet USB) together. MAX_LOAD = 1: Q202 pulls CE of the
  charger low, Q204 pulls EN of U101 low regardless of IO38. MAX_LOAD = 0: charging is enabled, and the request
  HOST_REQ (IO38) passes through R221 to HOST_EN. Charging cannot be disabled separately while J102 is on.
- R221 (4.7 kΩ) limits the IO38 current to about 0.70 mA at 3.3 V while the lock is on. With R107 (100 kΩ) EN gets
  about 3.15 V when enabled. This is not an overload sensor: the ESP32 must set MAX_LOAD before it turns on heavy
  loads.

### Module, buttons, LED, bell push input

- U301 sits on the bottom side together with the buttons and the LED. A frame on the MCU sheet lists how the
  ESP32-S31 differs; another frame lists the ESP32-S3 module data and its current in each mode.
- Y301: 32.768 kHz crystal on IO15 and IO16 (XTAL_32K_P, XTAL_32K_N). With it the ESP32 sleeps between BLE events
  without the 40 MHz crystal: about 0.23 mA instead of 3.3 mA (ESP-IDF example power_save). Epson Q13FC13500004:
  12.5 pF, ESR 70 kΩ; Espressif asks for at most 70 kΩ. C305 and C306 are 18 pF each; tune them by frequency on
  hardware. On the S31 the crystal pins are swapped, which does not matter for a crystal. Espressif usually fits no
  parallel 5–10 MΩ resistor.
- Buttons: RESET (SW301, side F, labelled on the board), S1/BOOT (SW302, IO0) and S2 (SW303). S1 and S2 are 6 x 6 mm,
  plunger 7.5 mm above the board, on side B under the keys of the housing.
- RGB LED D301 TJ-S1615SW6TGLCCSRGB (1.6 x 1.5 mm), common cathode, on side B under the light guide of the housing.
  U304 drives it. A replacement with another pinout is in [D301 orientation](#d301-orientation).
- Bell push input J301: terminal block, 3.81 mm pitch. **Dry contact only: never connect the transformer of an old
  bell.** D302 (SMF13A) suppresses pickup on a long wire; an SMF5.0A would leak more, and the input is always at 3.3 V.
  R308 and BAV99 (D303) protect the input, 1 kΩ and 100 nF filter it. Pressed: BELL = 0. The input wakes the module from
  deep sleep.
- J301 is not fitted (DNP). The input parts R307–R309, C304, D302 and D303 are. R307 holds BELL high, so there are no
  false presses, and the wire or the terminal block can be soldered later.
- UART J302: debug pads with 1.27 mm pitch on side B, not fitted. 1 – 3.3 V, 2 – TXD0, 3 – RXD0, 4 – EN of the module,
  5 – IO0, 6 – GND. Do not connect the clock ring here. UART0 works independently of the ring, also when the USB of
  the ESP32-S3 is switched to J102. Use a USB-UART adapter with 3.3 V levels: its RX to TXD0, TX to RXD0, GND to GND,
  supply not connected. A header to solder by hand is in [Hand-soldered parts](#hand-soldered-parts). Programming and JTAG
  debugging run over USB through J101 and do not need the UART.

### Helper MCU U304

**Why.** On the ESP32-S31 the SD/MMC controller works only on IO20–IO25, which are module pads 15–20. Neural network
models are loaded from the card into PSRAM, so the card uses pads 15–20 with both modules. The module had no free
pads left. The slow signals (status LED, three ADC inputs and three status signals) went to U304 CH32V003F4U6
(QFN-20, 3 x 3 mm, LCSC C5299908). U304 makes the clock ring data; the module switches the
ring power.

Link between the module and U304:

| Module pad | S3 | S31 | Net | U304 pin | Function |
| ---: | --- | --- | --- | --- | --- |
| 6 | IO6 | IO4 | AUX_SWIO | 15, PD1/SWIO | WCH programming and debug, pull-up R318 10 kΩ, pad TP301 |
| 7 | IO7 | IO5 | AUX_INT | 14, PC7 | 1 = U304 has an event; wakes the module from deep sleep |
| 30 | IO37 | IO44 | AUX_NRST | 1, PD7/NRST | 0 = reset U304 |
| 32 | IO39 | IO46 | AUX_SDA | 8, PC1 | I2C data, pull-up R316 4.7 kΩ |
| 33 | IO40 | IO47 | AUX_SCL | 9, PC2 | I2C clock, pull-up R317 4.7 kΩ |

R316–R318 are pulled up to +3V3. The motion sensor U305 is on the same I2C bus.

| U304 pin | Port | Net | Function |
| ---: | --- | --- | --- |
| 2 | PA1, A1 | VBAT_SENSE | ADC, VBAT / 2 |
| 3 | PA2, A0 | VBUS_SENSE | ADC, PD_RAW x 0.18 |
| 7 | PC0 | CHRG_N | 0 = charging, pull-up R209 |
| 10 | PC3 | STDBY_N | 0 = charging done, pull-up R211 |
| 11 | PC4, A2 | HOST_CC | ADC, device on J102 |
| 12 | PC5 | HOST_FLT_N | 0 = J102 power fault, pull-up R108 |
| 13 | PC6 | RGB_DIN | clock ring data through U303 and R311 to J303.3 |
| 16 | PD2, T1CH1 | LED_R | red, through R304 |
| 18 | PD4 | IMU_INT | event of the motion sensor U305, wakes U304 |
| 19 | PD5, T2CH4 | LED_G | through R305; on the Kingbright LED it lights blue |
| 20 | PD6, T2CH3 | LED_B | through R306; on the Kingbright LED it lights green |
| 6 | VDD | +3V3 | C310 100 nF next to it |
| 4, 21 | VSS, EP | GND | |

Pins 5 and 17 are not connected.

- U304 runs from +3V3, not from 3V3_SW: the LED and the measurements work while the peripherals are off.
- Module pads 12, 38 and 39 are not connected. Pad 34 drives RGB_EN.
- Pads 6 and 7 belong to the group 4–11 that can wake the S31 from deep sleep.
- Pad 16 is the strapping pin IO46 on the S3. It carries SD_D1, whose pull-up R408 goes to 3V3_SW. 3V3_SW is off at
  start, so IO46 = 0, as required.
- RESET, S1 (BOOT), S2 and the bell push input stay on the module: they need a direct input for boot and wake-up.
- U304 has no firmware yet. While it is blank, the LED and the ring are not controlled, and the module cannot read
  the voltages and the charge status. Program U304 right after the module, see [Firmware notes](#firmware-notes).
- External programmer WCH-LinkE: use TP301 (label SWIO on side B, next to J302). Hold the module in reset during
  external programming: EN to GND (J302.4 and J302.6).

### Motion sensor U305 (optional)

LSM6DS3TR-C: accelerometer and gyroscope in one LGA-14 package, 2.5 x 3 mm. With it the firmware can tell which side the
housing lies on and whether it was picked up, turned or knocked on. This firmware does not exist yet. Everything else
works without U305.

| U305 pin | Net | Function |
| --- | --- | --- |
| 14 SDA, 13 SCL | AUX_SDA, AUX_SCL | I2C bus of the module and U304, address 0x6A |
| 4 INT1 | IMU_INT | to U304 pin 18 (PD4) |
| 8 VDD, 5 VDDIO | +3V3 | C311 and C312, 100 nF each, next to them |
| 12 CS | +3V3 | selects I2C |
| 2 SDx, 3 SCx | +3V3 | not used |
| 1 SA0 | GND | lowest address bit |
| 6, 7 | GND | |
| 9 INT2, 10, 11 | – | not connected |

- **Sleep.** U305 runs from +3V3, not from 3V3_SW, and works while the module sleeps. IMU_INT wakes U304, and U304 wakes
  the module through AUX_INT. Current per the datasheet: 3 µA powered down, 9 µA with the accelerometer alone at 12.5 Hz,
  0.29–0.9 mA with the gyroscope.
- **Place.** Side B, front edge, X 53.6, Y 14.7. C311 and C312 are on side F below it. The sensor
  axes match the housing axes: X to the right, Y from the grille to the lid, Z up.
- **Part to buy.** In December 2026 DigiKey had no LSM6DS3TR-C. The [shopping
  list](ESP32S3_Board_r09_hand_solder_bom.csv) has the LSM6DSLTR instead: same pins, address and registers.
- **Soldering.** Pin 1 is at the white triangle, at the bottom right when looking at side B with the USB connectors
  down. The pads reach 0.55 mm out from under the package. Tin them thinly, apply flux, place the sensor and heat it with
  hot air or with a tip on the pad ends. Add no more solder: it must not get on the side walls of the package, where
  tracks of the sensor are exposed. Wash off the flux, but not in an ultrasonic bath. Do not reuse a sensor that was
  unsoldered. This follows the
  [ST
  guidelines](https://www.st.com/resource/en/technical_note/tn0018-surface-mounting-guidelines-for-mems-sensors-in-an-lga-package-stmicroelectronics.pdf);
  it has not been tried on this board yet.

### Touch buttons J304 (optional)

The S31 senses touch by itself, without another chip. Four of its touch inputs go to the pads of J304 on side B, between
J301 and J403. The label TOUCH is next to them, the digit 1 at the first pad. Solder wires there from the electrodes:
pieces of copper foil glued to the plastic of the housing from inside. Without touch buttons there is nothing to solder.
With the ESP32-S3 the pads of J304 are not connected to anything.

| J304 | Module pad | S31 pin | Touch channel | Resistor |
| ---: | ---: | --- | ---: | --- |
| 1 | 44 | IO10 | 4 | R319 |
| 2 | 46 | IO12 | 6 | R320 |
| 3 | 50 | IO16 | 10 | R321 |
| 4 | 52 | IO18 | 12 | R322 |

- **Resistors.** 1 kΩ in series, on side F. They reduce interference and static discharge.
- **Soldering.** The pads of J304 are 1.0 x 1.9 mm, 1.5 mm pitch. The module pads are soldered from side F, see
  [Soldering the ESP32-S31](#soldering-the-esp32-s31).
- **Electrodes.** Start with foil of about 10 x 10 mm; find the size and the threshold on a prototype in the closed housing.
  Keep the wires short and away from the clock ring, the loudspeaker and the antenna.
- **Sleep.** The datasheet promises wake-up by touch but does not say from which sleep mode. Until this is checked, rely on
  S2 and BELL.
- There is no firmware for these buttons yet, and they have not been tested on hardware.

### Clock ring output

- J303, JST PH (S3B-PH-SM4-TB, side entry), on side B: **1 – LED_5V, 2 – GND, 3 – data**. Connect it pin for pin to
  J1 of the clock ring rev 0.2. Cable and mounting: [clock ring](../RGB_Clock/README.md),
  [J303 drawing](../RGB_Clock/J303.png).
- From USB the ring is always powered from VBUS_IN through D501, up to 1.1 A; U302 is off. On battery U302 with L301
  feeds LED_5V through D502, ring up to 100 mA.
- U302 must be the ETA1061V50S2G with a fixed 5 V output; pin 5 is not connected. C307 10 µF at the input, C308 22 µF
  at the output. With EN = 0 the converter disconnects the load. The typical off current of U302 is 0.32 µA (datasheet,
  not a board measurement). Without the disconnect even dark pixels draw about 22 mA (72 x 0.3 mA, LED C2909055).
- RGB_EN (module pad 34) drives EN of U302. R310 (1 kΩ) holds EN low; about 3.3 mA flows through it when EN is high.
- RGB_DIN from PC6 of U304 goes to the buffer U303 (SN74LV1T125, 3.3 V to 5 V) with R312 (100 kΩ) to GND. U303 runs
  from LED_5V with C309 100 nF; its output goes through R311 (100 Ω) to J303.3.
- The ring has 72 SK6805-EC14 LEDs.

### Audio

- U402 [AW88298QNR](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/datasheet/core/K128%20CoreS3/AW88298.PDF):
  class D, I2S input, set up over I2C (address 0x34, AD1 = AD2 = 0). It runs straight from VSYS (3.0–5.5 V). The boost
  converter is inside, 1.6 MHz; outside are only L401 (1 µH) and C401–C404. The datasheet gives 5.2 W into 8 Ω and
  5.35 W into 6 Ω at 1 % distortion and 4.2 V supply; it has no figures for 4 Ω.
- The loudspeaker of the housing is 4 Ω, 3 W, so the firmware limits the power. For loads below 5 Ω the datasheet
  requires the boost output below 9 V, but after reset it is 9.5 V. Set 6.0 V: by calculation this gives up to 3.9 W
  into 4 Ω without clipping a sine. The original amplifier of the speaker, ANT8817S, gives 3.5 W at 1 %.
- The output is bridged: never connect VON or VOP to GND. Speaker connector J401: JST PH, 2 pins, vertical.
- AMP_RST_N = 0 turns the amplifier off; it then draws about 0.3 µA from VSYS. R404 holds it low until the ESP32 starts.
- U401 ME6211C18 makes 1.8 V for the digital part of the amplifier (4.5 mA). U401, the VDDIO input and the I2C pull-ups
  R401, R402 are on 3V3_SW, so the amplifier is fully off when the switch is off.
- The amplifier measures its supply voltage (register 0x12) and its temperature, and detects output shorts. The cell
  voltage is measured by the ADC of U304 (VBAT_SENSE).
- Q401 switches 3V3_SW, the supply of the microSD, the microphones and the amplifier logic (on at PERIPH_EN_N = 0).
  R411 and C410 give a soft start of about 1 ms.

### Microphones

- J403 connects the [microphone strip](#microphone-strip) with two PDM microphones MSM261DDB019: SNR 66 dB(A),
  sensitivity −26 dBFS ±1 dB, phase match ±2° at 100 Hz–3 kHz, acoustic overload 120 dB SPL, power supply rejection
  60 dB. This meets the Espressif ESP-SR requirements for single microphones and microphone pairs.
- Both share one PDM line. The left one (L/R = GND) outputs data on the falling CLK edge, the right one (L/R = VDD) on
  the rising edge. Each is powered through 100 Ω and 100 nF on the strip, as in the datasheet.
- R415 (33 Ω) on the clock, 3.7 mm of track from module pad 10, softens the edges in the cable of about 6 cm. On DATA
  a series 100 Ω sits only at the right microphone, on the strip.
- On the strip R417–R419 and L402 sit in the middle (X 44). The module antenna is near the right microphone: the series
  parts keep the copper at that end short at 2.4 GHz. There is no common GND pour to the right of them. Do not replace
  L402 with a ferrite: the ground of U404 would jump by volts on DATA edges.
- Mechanics (ESP-SR): 40–65 mm between the microphones, axis horizontal, away from the loudspeaker, short and sealed
  sound channel. On the strip the axes are 42 mm apart, about 3.8 mm from the microphone to the air; thin double-sided tape
  seals the channel. Holes in the wall and mounting: [Enclosure](../Enclosure/README.md).
- MSM261DDB019 pinout per the [MEMSensing datasheet V1.2](https://www.lcsc.com/datasheet/C51928210.pdf), page 10:
  1 – DATA, 2 – L/R, 3 – GND (ring around the port), 4 – CLK, 5 – VDD. It matches the KiCad footprint
  Knowles_LGA-5_3.5x2.65mm. Supply 1.6–3.6 V.

### microSD

- J402 Hirose DM3D-SF, 4-bit SDMMC with both modules. 10 kΩ pull-ups to 3V3_SW on CMD and DAT0–DAT3. The card detect
  contacts (DET_A, DET_B) are not connected; they are not needed.
- R420 (33 Ω, 0402) is in series at the clock source, at pin 19 of U301. Check its value with a scope at the card.
- C409 (100 nF) sits on side B under J402, 0.6 mm from its pads to the vias at pins 4 and 6.
- Socket: [microSD socket](#microsd-socket). Routing: [microSD and USB routing](#microsd-and-usb-routing).

## Microphone strip

![Places left empty and the break lines of the microphone strip](ESP32S3_Board_dnp.png)

Both microphones sit on a strip of 47.4 x 6.5 mm. It hangs on the board by two bridges; 3V3_SW, GND, clock and data
run over the right bridge. While the strip is attached, no cable is needed. **Do not plug anything into J403 while
the strip is attached.** After it is broken off, the strip is glued inside the top wall of the housing and connected
to J403 by a cable.

The gap between the strip and the board is 1.6 mm. Each bridge has two rows of Ø0.6 mm holes: one right at the strip,
the other 0.15 mm inside the board edge. After both breaks the edges are almost flat and usually need no filing. The
row at the strip is weaker, so it should break first. If 1.6 mm tabs stay on the board, that is fine: in the housing
model they touch nothing new.

**Breaking off the strip:**

1. Debug the whole board, then disconnect USB and the cell.
2. Cover the sound holes of the strip with clean tape against dust.
3. Separate the strip along the row at the strip: cut with a fret saw or a cutting disc. To break it instead, first
   score the row with a knife on both sides, hold the bridge with pliers and bend the strip. Do not bend by the board
   itself: bending cracks ceramic capacitors.
4. Remove the rest of the bridges along the second row, at the board edge. The nearest ceramic capacitor, C507, is
   3 mm from the bridge.
5. On the strip and on the board, check 3V3, GND, CLK and DAT for shorts between them. Then seal the cut edges with
   varnish: copper is exposed there.

**After separation**, stubs of the clock and data tracks of about 51 and 63 mm remain on the board. A signal crosses
such a stub in about 0.4 ns; the half period of a 2.048 MHz clock is 244 ns. A line calculation with a 65 mm cable and
typical ESP32 and microphone outputs gives about 1.3 ns of edge delay, no false switching and no added overshoot.
It is not checked on hardware.

**Cable after separation:** the wiring, the ready-made cable and its length are in
[microphone strip](../Mic_Strip/README.md#connection). There the pads are called J1, on the break-off strip J404.

J403 is JST SH, 1 mm pitch, on side B, opening towards the lid. It is not compatible with Qwiic and STEMMA QT,
although the connector is the same.

**The strip is 1.6 mm thick**, like the board, but the place in the housing was planned for 0.8 mm. So the tape must
be thin, 0.15 mm. By calculation about 0.07 mm remain to the plungers of S1 and S2, and only if the board is pressed
down during assembly. If they touch, file the strip down to 0.4 mm on side F where the keys pass: X 17.5–22.5 and
47.5–52.5. There is no copper on that side there. Fallback: order the [separate 0.8 mm strip](../Mic_Strip/README.md).

- On the ESP32-S3 the clock and data are IO17 and IO18, on the ESP32-S31 IO6 and IO7. R415 (33 Ω) sits at module
  pad 10.
- Check Wi-Fi and the noise of L501 after mounting: in the housing the strip is closer to the antenna and to the
  inductor than on the whole board.

## Connectors

| Ref | Side | Part | Pins |
| --- | --- | --- | --- |
| J101 | F | USB-C Hanbo MC-121-L100 | power input (PD 12 V or 5 V), USB to the module |
| J102 | F | USB-C Hanbo MC-121-L100, hand-soldered, optional | USB host, 5 V up to 1.5 A |
| J201 | F | JST ZH B3B-ZR, 1.5 mm, vertical | 1 – BAT+, 2 – NTC, 3 – cell minus |
| J301 | F | terminal block 3.81 mm, 2 pins, not fitted (DNP) | wired bell push, dry contact |
| J302 | B | pads 1.27 mm, not fitted (DNP) | 1 – 3.3 V, 2 – TXD0, 3 – RXD0, 4 – EN, 5 – IO0, 6 – GND |
| J303 | B | JST PH S3B-PH-SM4-TB, side entry | 1 – LED_5V, 2 – GND, 3 – data (clock ring) |
| J304 | B | four wire pads, 1.5 mm pitch | touch inputs 1–4, ESP32-S31 only |
| J401 | F | JST PH B2B-PH-K, 2 pins, vertical | loudspeaker |
| J402 | F | Hirose DM3D-SF | microSD |
| J403 | B | JST SH SM04B-SRSS-TB, side entry | 1 – 3V3_SW, 2 – GND, 3 – PDM_CLK_MIC, 4 – PDM_DATA |
| J404 | strip | four wire pads | 3V3, GND, CLK, DAT (cable to J403) |
| TP301 | B | bare pad, label SWIO | SWIO of U304 |

## GPIO map

The same pads serve both modules. Pads 12, 38 and 39 are not connected.

| S3 | S31 | Pad | Net | Function |
| --- | --- | ---: | --- | --- |
| IO0 | IO61 | 27 | BOOT | button S1, boot mode |
| IO1 | IO57 | 39 | – | not connected; U304 measures VBAT_SENSE |
| IO2 | IO56 | 38 | – | not connected; U304 measures VBUS_SENSE |
| IO3 | IO20 | 15 | SD_D0 | microSD DAT0 |
| IO4 | IO2 | 4 | BTN2 | button S2; wakes from deep sleep |
| IO5 | IO3 | 5 | BELL | bell push, 0 = pressed; wakes from deep sleep |
| IO6 | IO4 | 6 | AUX_SWIO | U304: programming and debug, TP301 |
| IO7 | IO5 | 7 | AUX_INT | U304: 1 = event; wakes from deep sleep |
| IO8 | IO35 | 12 | – | not connected |
| IO9 | IO22 | 17 | SD_D2 | microSD DAT2 |
| IO10 | IO23 | 18 | SD_D3 | microSD DAT3 |
| IO11 | IO24 | 19 | SD_CLK | microSD CLK through R420 |
| IO12 | IO25 | 20 | SD_CMD | microSD CMD |
| IO13 | IO36 | 21 | PERIPH_EN_N | 0 = power for microSD, microphones and amplifier logic |
| IO14 | IO37 | 22 | AMP_SCL | amplifier I2C, clock |
| IO15 | IO0 | 8 | – | 32.768 kHz crystal Y301 |
| IO16 | IO1 | 9 | – | 32.768 kHz crystal Y301 |
| IO17 | IO6 | 10 | PDM_CLK | microphone strip clock, through R415 to J403 |
| IO18 | IO7 | 11 | PDM_DATA | microphone strip data, J403 |
| IO19 | IO33 | 13 | USB_DN | USB through U102 |
| IO20 | IO34 | 14 | USB_DP | USB through U102 |
| IO21 | IO38 | 23 | I2S_DOUT | amplifier, data |
| IO35 | IO42 | 28 | USB_SEL | 0 = J101, 1 = J102; S31 only 0 |
| IO36 | IO43 | 29 | AMP_RST_N | 1 = amplifier on |
| IO37 | IO44 | 30 | AUX_NRST | 0 = reset U304 |
| IO38 | IO45 | 31 | HOST_REQ | 1 = request 5 V on J102, only with MAX_LOAD = 0 |
| IO39 | IO46 | 32 | AUX_SDA | I2C of U304 and U305, data |
| IO40 | IO47 | 33 | AUX_SCL | I2C of U304 and U305, clock |
| IO41 | IO54 | 34 | RGB_EN | 1 = turn on U302 |
| IO42 | IO55 | 35 | AMP_SDA | amplifier I2C, data |
| IO43 | IO58 | 37 | TXD0 | UART0 TX, J302.2 |
| IO44 | IO59 | 36 | RXD0 | UART0 RX, J302.3 |
| IO45 | IO60 | 26 | MAX_LOAD | 1 = hardware lock of charging and of the 1.5 A supply on J102; S31: 1 until the firmware runs |
| IO46 | IO21 | 16 | SD_D1 | microSD DAT1; S3 strapping pin, pull-up R408 to 3V3_SW |
| IO47 | IO39 | 24 | I2S_BCLK | amplifier, bit clock |
| IO48 | IO40 | 25 | I2S_LRCLK | amplifier, word clock |

Only on the S31, under the module: pads 44, 46, 50 and 52 (IO10, IO12, IO16, IO18) are the touch inputs TOUCH1–TOUCH4 of
[J304](#touch-buttons-j304-optional); 54 and 55 are D− and D+ of the USB host on J102.

### Boot strapping pins

- **S3:** IO0 = 1 at start (R302). IO45 = 0 from the internal pull-down; R208 does not override it. IO46 = 0: it
  carries SD_D1, and its pull-up R408 goes to 3V3_SW, which is off at start. IO3 (SD_D0) selects the JTAG source only
  if the eFuse STRAP_JTAG_SEL is burnt.
- **S31:** IO61 = 1 at start (R302). IO60 = 1 from the internal pull-up; R208 (1 MΩ) does not override it.
  IO36 = 1 from a 10 kΩ resistor in the module, helped by R411 and R412. IO36 sets the flash voltage.

### Firmware notes

These are requirements for the firmware, which is not written yet. IO numbers are for the S3; for the S31 use the
other column of the [GPIO map](#gpio-map).

Modules:

- ESP32-S31: USB_SEL always 0; J102 is served by the separate USB OTG controller. The card uses the SDMMC driver,
  4 bits, slot on IO20–IO25. After start set MAX_LOAD = 0, otherwise the cell does not charge. Deep sleep with wake-up
  from BTN2, BELL and AUX_INT uses LP IO2, IO3 and IO5.
- ESP32-S31: do not drive IO8, IO9, IO11, IO13–IO15, IO17, IO19 and IO48–IO53 (S31 numbers) as outputs. They are the
  unconnected pads under the module, and only solder mask separates them from the ground below.
- ESP32-S3: the card also uses SDMMC, 4 bits, with pins set through the GPIO matrix: D0 – IO3, D1 – IO46, D2 – IO9,
  D3 – IO10, CLK – IO11, CMD – IO12. Switch USB_SEL together with the USB controller: USB Serial/JTAG for J101,
  USB OTG in host mode for J102.
- 32.768 kHz crystal: CONFIG_RTC_CLK_SRC_EXT_CRYS and CONFIG_BT_CTRL_LPCLK_SEL_EXT_32K_XTAL. If the crystal does not
  start, ESP-IDF silently uses the 40 MHz crystal, and the sleep current rises to several mA.

U304:

- The module programs U304 itself over AUX_SWIO, with the single-wire WCH debug protocol, as in ch32fun and in the
  cnlohr programmer on ESP32. Data go over a separate I2C bus (AUX_SDA, AUX_SCL). Reset: AUX_NRST.
  AUX_INT = 1: U304 has an event (CHRG_N, STDBY_N or HOST_FLT_N changed, a voltage crossed a threshold, or the motion
  sensor U305 reported one).
- LED PWM: LED_R on TIM1_CH1 (PD2), LED_G on TIM2_CH4 (PD5), LED_B on TIM2_CH3 (PD6); PD5 and PD6 need the full TIM2
  remap (TIM2_RM = 11). ADC: VBAT_SENSE – A1, VBUS_SENSE – A0, HOST_CC – A2. The ADC reference is the 3.3 V supply;
  correct it with the internal Vrefint (about 1.2 V). PC0, PC3 and PC5 already have external pull-ups.
- Ring data on PC6 (SPI MOSI with DMA).
- The module sets up and reads the motion sensor U305 over AUX_SDA and AUX_SCL: address 0x6A, WHO_AM_I (0x0F) = 0x6A. No
  answer means that the sensor is not fitted. Before sleep route the wanted event to INT1. U304 catches it on PD4
  (EXTI4) and raises AUX_INT. Turn on the internal pull-down of PD4: without the sensor nothing drives this input.

Power and loads:

- On reset R107 turns the J102 power off. Charging is enabled at once on the S3 (R208), on the S31 only after the
  firmware sets MAX_LOAD = 0. Until initialisation keep the amplifier off and send a black frame to the ring.
  Turn on HOST_REQ only with VBUS_IN present, a device seen on HOST_CC and a free budget, reserving the full 1.5 A for J102.
- Before full white or loud sound: finish USB traffic, stop the host on J102, set USB_SEL = 0 (IO35), then
  MAX_LOAD = 1 (IO45). Clear HOST_REQ (IO38), so that J102 does not turn on again without a new check when the lock is
  released. Wait until the load is off before raising brightness and volume; check the delay on hardware. The device on
  J102 loses power and the USB link. While either of these modes is active, do not enable charging or J102.
- Going back: first dim the ring to clock mode and turn the amplifier off. With HOST_REQ = 0 clear MAX_LOAD (charging
  allowed), check the power and HOST_CC again, then set HOST_REQ and initialise USB on J102 again. Check the transitions
  and an ESP32 reset with the ring powered: the pixels may keep the previous frame.
- While 3V3_SW is off, keep the microSD, microphone and amplifier pins (I2S, I2C, AMP_RST_N) low or as inputs without
  pull-ups. Otherwise these parts are powered through them.

Clock ring:

- On battery only: first set RGB_DIN = 0 on U304, then RGB_EN = 1 on the module, and wait for 5 V to settle. Check on
  hardware that there are no flashes, and measure the quiescent current. From USB the clock runs all the time; on
  battery for 10 s after the last press of S2 or a ring. Before sleep set RGB_DIN and RGB_EN to 0.
- With PD keep RGB_EN = 0 and turn the ring off with a black frame. When PD is lost, keep RGB_DIN and RGB_EN low until
  the ring has fully reset. On battery limit LED_5V in software to 100 mA including the quiescent current; lower volume
  and brightness by the total current budget.

Amplifier:

- Turn-on: PERIPH_EN_N = 0, wait for 3.3 V and 1.8 V, AMP_RST_N = 1, wait at least 1 ms, start the I2S clocks, set up
  over I2C (address 0x34, up to 400 kHz), clear PWDN, wait for PLL lock, clear AMPPD and HMUTE.
- Before the first sound write 0x6657 to register 0x61 (BSTCTRL2): boost output 6.0 V. After reset it is 9.5 V, and a
  load below 5 Ω needs less than 9 V.
- The AW88298 driver in esp_codec_dev from Espressif is made for the M5Stack CoreS3 and turns the boost off
  (0x61 = 0x0673). After it starts, write 0x6657, otherwise the sound is quiet. The CoreS3 uses another address, 0x36.
- Limit the power to 3 W, the limit of the loudspeaker: enable HAGC (bit 6 of register 0x05) and set AVTH = 0x4E in
  register 0x09. This is a calculation; check it on hardware.
- Inductor current limit: bits 3:0 of register 0x05, 1.5 A + 0.25 A per step, 3.5 A after reset. The cell has only
  750 mAh, so on battery lower the limit and check the VSYS droop on loud passages.

Microphones:

- Microphones on I2S0: only it has PDM-to-PCM conversion. Amplifier on I2S1.
- PDM in stereo (both slots): the left microphone of the strip (U403, X 14) outputs data on the falling CLK edge, the
  right one (U404, X 56) on the rising edge. Left and right as seen facing the grille. Check on hardware which one
  ESP-IDF calls left.
- Microphone clock: 1.1–4.8 MHz (normal mode) or 150–900 kHz (low-power mode). At 16 kHz use
  PDM_CLK = 128 x fs = 2.048 MHz (I2S_PDM_DSR_16S): the ESP-IDF default is 64 x fs = 1.024 MHz, which lies between the
  modes. With the clock stopped the microphones sleep at about 1 µA.
- Speech processing: ESP-SR AFE. Echo cancellation (AEC) works with two microphones, BSS and MISO with two, noise
  suppression with one channel. The AEC reference is taken in software: the same samples that go to the amplifier over
  I2S1. The delay between them must be constant.
- During a call limit the volume: per ESP-SR, the loudspeaker sound at the microphone must not exceed 102 dB SPL at
  1 kHz, otherwise the echo cannot be cancelled.

## PCB

| Side F: bottom, towards the loudspeaker | Side B: top, towards the housing keys |
| --- | --- |
| ![Side F](ESP32S3_Board_F.png) | ![Side B](ESP32S3_Board_B.png) |

Side B is shown as seen with the board turned over: left to right it is a mirror of side F. Module U301 sits on
side B, its antenna over the board cut-out. In the side F render the antenna shows through the cut-out (dark
rectangle on the right); left of it is the ring of the hole in the module EP.

### Outline and fit in the housing

- 6 layers, 1.6 mm, outline 51 x 61.1 mm without the microphone strip. The board lies in the housing slots in place
  of the IKEA board, on the same lower lips.
- Coordinates here are in the axes of the housing model ([Enclosure](../Enclosure/README.md)): X from left to right
  looking at the grille, Y from the grille to the lid. In KiCad (100, 50) mm is added. The STEP uses the housing
  coordinates.
- From the slot stop (Y 31.3) to the rear edge the board is 51 mm wide, like the IKEA board. In front of the stop it is
  3.7 mm narrower on each side (X 13.2–56.8), where the slot lips merge into the wall.
- Cut-out 13 x 5.5 mm in the middle of the front edge (X 28.5–41.5, Y 6–11.5), over the speaker frame.
- Two ribs under the top wall (X 30.2 and 39.8) come down almost to the board, so side B has no parts along them
  except U301. One rib and one slot lip have to be trimmed at the module.
- The board is cut out under the module antenna: X 52.1–60.5, Y 39.25–57.9 (8.4 x 18.65 mm), as Espressif recommends.
- Rear edge: J102 (X 19.05), J101 (X 35, in place of the IKEA USB-C) and the terminal block J301 (X 47.2).
- J403 sits on side B above J101 (X 35, Y 61.5), opening towards the lid: plug in the strip cable with the board in
  place and the lid off. J303 sits near the front edge (X 22.4, Y 11.6); its plug enters from the lid side.
- On side F the slot lip covers the board edge by about 0.65 mm (1.2 mm with the board pushed sideways). Part bodies on
  side F keep at least 1.7 mm from the side edges, except J201 (1.67 mm).
- Trims, lid windows and clearances are in [Enclosure](../Enclosure/README.md#main-board-in-the-housing).
- Two pairs of lid catches, about 1 mm wide at X 13.35 and 56.65, hold the rear edge and reach onto the board to Y 65.
  No parts may be there, on either side.

### Sides and parts

- F: bottom, towards the loudspeaker. 156 parts for factory assembly, 9 of them on the microphone strip. USB-C J101, the
  place for J102, microSD J402, cell connector J201, speaker connector J401, capacitors C213 (X 39.9, Y 40.7) and C214
  (X 50.4, Y 35.45). U304 sits behind the microSD socket; U302, U303 and L301 for the clock ring are to the right.
- B: top, towards the top wall, 20 hand-soldered parts: module U301, buttons S1 and S2 under the housing keys (X 20 and
  50, Y 35), LED D301 under the light guide (X 35, Y 35), motion sensor U305 at the front edge (X 53.6, Y 14.7), J303,
  J403, C409, D501 and the 5 V converter (U502, L501, D503, R504, R505, C502–C506, C509). The UART pads J302 (X 20,
  Y 45.3) are only for debugging, and the pad TP301 (X 24.3, Y 39.7) stays unsoldered. The wires of the touch
  buttons go to the pads J304 (X 40.8–45.3, Y 61.6). The silkscreen labels J303, J403, the jumpers R111 and R112, TP301
  (SWIO) and J304 (TOUCH).
- The module is mirrored on side B: pins 1–14 at the rear (Y 57.15), 27–40 at the front (Y 39.65), 15–26 on the left
  (X 33.35).
- If the module has to be reworked by hand, remove J403 first: pin 1 of the connector is 0.8 mm from module pad 12.
  The module EP is soldered from side F through the 2 mm hole.

### microSD socket

![microSD: pins at the card entry and an inserted card](ESP32S3_Board_SD.png)

Close-up of J402: left without a card, right with a card inserted.

- J402 is a Hirose DM3D-SF (LCSC C719027). The card is pushed in and pulled out by hand
  (push-pull).
- Eight pins come out at the card entry, 1.1 mm pitch; the shield and DET pins are at the sides. All of them can be
  reached with a soldering iron.
- The entry faces the front edge. The card enters over the cut-out. Inserted, it sticks out by 4.35 mm; its end is at
  Y 11.2, 0.3 mm past the cut-out edge and 1 mm from the loudspeaker. In front of the entry (X 29–41, Y 11.5–15.6)
  there are no parts: room for the card and the iron.
- To change the card, take the board out of the housing.

### Layers and rules

| Layer | Use |
| --- | --- |
| F.Cu | parts, signals, GND pour |
| In1.Cu | solid GND |
| In2.Cu | power (3V3_SW, VBUS_HOST, LED_5V), slow signals, GND pour |
| In3.Cu | solid +3V3; GND on the microphone strip |
| In4.Cu | solid GND |
| B.Cu | signals, VSYS, cell polygons, GND pour |

- Stack JLC06161H-3313 (the widths of the USB pairs are calculated for it): 1.6 mm nominal, 1.54 mm ±10 % by the sum
  of its layers. F.Cu to In1.Cu and B.Cu to In4.Cu are 0.0994 mm apart, In2.Cu to In3.Cu 0.1088 mm.
- The fast buses (USB, microSD, I2S) run only on F.Cu and B.Cu, each next to a solid ground layer. In3.Cu carries only
  two short tracks, 3V3_SW and AUX_INT, 18 mm in all.
- Through-hole pins are not connected to In4.Cu, which makes them easier to solder: vias join the ground of this layer.
  No through-hole pin connects to +3V3 on In3.Cu.
- Surface finish: ENIG.
- Net classes: Default – track 0.15 mm, clearance 0.15 mm. Power – 0.4 mm (VSYS, BAT+, +3V3, 3V3_SW, GND, LED_5V,
  SW of U302, amplifier, cell and speaker nets). Power5V – 0.8 mm, clearance 0.2 mm (VBUS_IN and VBUS_HOST), narrower
  at part pins and on branches with little current. From U204 at the front edge VBUS_HOST runs to J102 on In2.Cu.
- High-current nets at the cell and the amplifier are wider than their class. BAT+ from J201 to Q203 and the cell minus
  are polygons on B.Cu, at least 1 mm wide. VSYS from D201 and Q203 to L401 is a 0.8 mm track on B.Cu with 5 and 4 vias
  at its ends. The boost output and the L401 node are polygons on F.Cu. Speaker lines are 0.4–0.5 mm, narrower right at
  the amplifier pins. Nine vias under the amplifier carry heat to the GND layer.
- Power nets change layers through several vias in parallel. By a copper resistance calculation at the highest current
  of each net, no via carries much more than 1 A. This is not measured.
- The SW node from U302 to L301 is 3.02 mm on F.Cu, 0.55 mm wide, without vias. Power and data to J303 run on B.Cu,
  0.8 and 0.15 mm wide.
- 416 vias, 0.45/0.3 mm, all epoxy filled and capped (IPC-4761 type VII). Solder mask covers the vias, except those in
  pads. Only 27 vias are in pads, all in thermal pads: U402 (9), U202 (5), U203 (5), U301 (4), U503 (3) and U304 (1).
  Small parts have no vias under them, which helps when you rework the board with an iron; the exceptions are one GND
  via under ESD101 and two under U502. KiCad renders do not draw the filling, so some vias look open: all of them will
  be closed on the board.
- The EP of module U301 has a 2 mm plated hole in the middle and a 3.2 mm ring around it on side F. There is no paste
  over the hole and the ring: four corner paste openings of the nine remain. Solder the pad from side F: put the tip on
  the ring and into the hole, and the solder flows through the hole to the module pad. The pad on the board is 3.9 mm,
  leaving 0.95 mm of copper around the hole. This is a pin hole, not a via, and **must not be filled**. Four filled
  vias at the pad corners carry heat to the GND layer, 0.83 mm from the 2 mm hole. In3.Cu and In4.Cu have a 4 x 4 mm
  window under the pad, so the iron does not have to heat two more copper layers. The nearest part to the ring on side
  F is R501, at 1.5 mm.
- Module pads 44, 46, 50, 52, 54 and 55 have plated Ø0.5 mm holes with a 0.8 mm ring, without paste. On side F each has a
  0.6 mm tab for the soldering tip; from 55 to the pad of R501 there is 0.25 mm. **These six holes must not be filled
  either**, nor the two Ø0.5 mm acoustic holes under U403 and U404. On the inner layers foreign copper stays 0.3 mm away
  from the six holes.

### microSD and USB routing

Lengths are the sum of the copper centre lines, pin to pin, without the vertical part of vias. A USB-C connector has
two contacts per line, so there are two numbers.

| Nets | Length, mm | Vias |
| --- | ---: | ---: |
| SD_CLK: U301 – R420 / R420 – J402 | 5.80 / 32.48 | 1 / 0 |
| SD_CMD: U301 – J402 | 36.00 | 1 |
| SD_D0 / D1 / D2 / D3: U301 – J402 | 46.44 / 46.13 / 41.08 / 38.62 | 1 / 1 / 1 / 1 |
| USB_DP / USB_DN: U301 – U102 | 17.27 / 17.71 | 1 / 1 |
| D+ / D−: U102 – J101 | 12.15 and 13.09 / 13.50 and 10.72 | 0 / 0 |
| HOST_DP / HOST_DN: J102 – U301 (S31) | 40.54 and 41.48 / 43.60 and 40.82 | 0 / 0 |
| PDM_CLK: U301 – R415 / R415 – J403 | 3.69 / 14.68 | 1 / 2 |
| PDM_DATA: U301 – J403 | 16.03 | 0 |
| TOUCH1 / 2 / 3 / 4: U301 – R319…R322 | 17.41 / 15.78 / 13.66 / 7.73 | 1 / 1 / 1 / 1 |
| R319 / R320 / R321 / R322 – J304 | 6.49 / 6.37 / 6.24 / 3.03 | 1 / 1 / 1 / 1 |

- The card lines differ by 10 mm, about 0.07 ns.
- Where a card or USB line changes layers there is a GND via next to it: within 1.05 mm between centres for the card,
  1.21 mm for USB.
- The clock runs on B.Cu from pin 19 of U301 to R420, with a GND via 0.60 mm from its only via. From R420 to pin 5 of
  J402 the whole SD_CLK_CARD track runs on F.Cu, 0.0994 mm above the solid In1.Cu ground.
- Longest section without GND on the nearest layer (copper geometry, not a crosstalk estimate): 0.44 mm for every card
  line, only at its via; CLK after R420 has none. The nearest switching node is SW at U402, 2.60 mm from D2, but on the
  other side of the board, behind both ground layers.
- All USB pairs are 0.15 mm wide with a 0.2 mm gap. The calculated differential impedance is about 91 Ω; it is not
  measured.
- The USB host lines of the S31 run from J102 to holes 54 and 55 only on F.Cu, about 80 % of the way as a pair. The pair
  separates at J102 and ESD102. D+ and D− differ by 0.7 or 3.1 mm, depending on which way round the plug is. The lines
  are meant for 480 Mbit/s.

### Design checks

- ERC (KiCad 10): no errors. One warning: the U202 symbol (TP4056-42-ESOP8) differs from the library, because a SOIC-8
  footprint without built-in vias was selected.
- DRC with zone refill and schematic parity: no errors, no unrouted nets, no differences from the schematic.
  7 silkscreen warnings: 5 at the board edge and the cut-out (J301, U301), 2 at J403 over the holes of the J101 pins.
  Two more messages about these holes are excluded in the project with a comment: the J101 pins enter the board by
  0.9 mm and do not come out on side B.
- All 611 pins of the KiCad netlist were compared with the board pads: no differences.
- CH32V003F4U6 pins were checked against the KiCad symbol (MCU_WCH_RiscV) and the EasyEDA footprint.
  AW88298 pins and pads come from datasheet V1.6; the pads were compared with the EasyEDA footprint.
  ESP32-S31 pads, sizes and pins were checked against the module datasheet v0.5, the position of pads 42–61
  against its figure 11-1.
- D301 TJ-S1615SW6TGLCCSRGB was checked against the [datasheet C273611](https://www.lcsc.com/datasheet/C273611.pdf),
  page 2: see [D301 orientation](#d301-orientation). The pinout of Q201 HJ8205 was checked against its datasheet,
  SRV05-4 and BAV99 against the onsemi datasheets.
- All 416 vias are filled and capped, 0.3 mm drill, at least 0.45 mm to PTH and NPTH holes, including the hole in the
  module pad. No via sits in a pad of another net.
- The 5 V tracks narrow at the VBUS pads of the USB-C connectors (0.5 mm pad pitch): to 0.4–0.6 mm at J101, to 0.25 and
  0.3 mm at J102, for 1.5 mm each. On the way to U101 there are 1.1 mm of 0.5 mm track. The resistance is a few
  milliohms; at 2–3 A the drop is a few millivolts. The charger U202 is fed by 11 mm of 0.4 mm track, which carries only
  the charging current, 0.36 A.
- Calculated copper resistance of the supplies: +3V3 from U203 to the part pins at most 13 mΩ, VBUS_HOST from U204 to
  J102 75 mΩ, LED_5V from D502 to J303 42 mΩ.
- The board with all parts was placed in the [housing model](../Enclosure/README.md). On the lower slot lips the
  board edge intersects the loudspeaker (2.39 mm³) and the housing (0.44 mm³); pressed against the upper lips, the
  loudspeaker by 0.37 mm³. No part collides when the board is inserted and pulled out, and the lid closes. Some
  housing dimensions in the model, including the slot lips and the lid catches, are estimates from photos.

### 3D models

- J303, SW301 and the buttons S1 and S2 are drawn from the manufacturer drawings. J303 is about 0.35 mm from the housing.
- U304 uses an [envelope model of QFN-20](Board.3dshapes/QFN-20_3x3mm_P0.4mm_envelope.step), 3 x 3 x 0.9 mm with a
  pin 1 mark, not a manufacturer model.
- USB-C J101 and J102 use a simple model from the datasheet drawing.
- DNP parts are not in the STEP and the renders.
- Four footprints point to models that KiCad 10 does not have, so the board file assigns similar models of the same
  size: U403, U404 – Knowles SPH0645LM4H-6; U202 – SOIC-8 with a 3.81 mm pad; J201 (JST ZH) – the simple model from
  `Board.3dshapes/`. If the footprints are updated from the library with the 3D models reset, these parts, J303 and
  SW301 lose their models.
- The STEP is exported without DNP parts, with substituted models and with the origin at (100, 50) mm, so it fits the
  [housing model](../Enclosure/README.md).

## Hand-soldered parts

The 20 parts of side B: U301, U305, U502, L501, D301, D501, D503, J303, J403, SW302, SW303, C409, C502–C506, C509,
R504, R505. Solder U301 before J403: there is 0.8 mm between them. Also by hand: R111 and R112 for the ESP32-S3, J102 if a
USB host is needed, J301 if a wired bell push is used, the wires
of the touch buttons, and the cable of the microphone strip after it is broken off.

Shopping list for five boards, all with the ESP32-S31:
[ESP32S3_Board_r09_hand_solder_bom.csv](ESP32S3_Board_r09_hand_solder_bom.csv). DigiKey had everything in stock in
December 2026. L501, D301 and the buttons were compared with the board pads using their drawings; the other
substitutes come in the same standard packages.

[ESP32S3_Board_r09_digikey_order.csv](ESP32S3_Board_r09_digikey_order.csv) is the same list for Upload a List on the
DigiKey site, [ESP32S3_Board_r09_digikey_order.txt](ESP32S3_Board_r09_digikey_order.txt) for pasting as text. Part numbers
with CT are cut tape, not a Digi-Reel.

For a board with the ESP32-S3 take the ESP32-S3-WROOM-1-N8R2 instead of the S31, and two jumpers Yageo
RC0402JR-070RL for R111 and R112.

- **ESP32-S31 supply.** In December 2026 DigiKey had the module in stock, Mouser had none, and LCSC did not list it.
- **U305.** Two pieces, for two boards: the others work without the sensor.
- **C505, C506, C509.** At least 20 µF is needed at 5 V; the TPS565201 allows 20–68 µF at its output. The
  GRM219R61C226ME15L loses 62 % at 5 V, so three of them leave 25 µF, or 20 µF with the −20 % tolerance. Two are not
  enough.
- **L501.** The HPAL1V0630-3R3-R saturates at 9.5 A and has 19 mΩ; by its drawing it fits the pads of the FXL0630. If it
  is sold out, use the Vishay IHLP2525CZER3R3M01. Do not use the INPAQ AIP0630GX: its 5 mm wide terminals would lie on
  other tracks.
- **R504, R505.** 0.1 % in the schematic; TI allows 1 %.
- **J302.** Two pairs, for two boards. The 5-pin header goes on pads 2–6 (TXD0, RXD0, EN, IO0, GND); pad 1 (3.3 V) stays
  free. The 6-pin GRPB061VWTC-RC does not fit: its leads are bent to the opposite sides. Solder the wires of the UART
  adapter to the socket. The connector has no key, so mark the GND contact.

### D301 orientation

- TJ-S1615SW6TGLCCSRGB (LCSC C273611, the footprint part): common cathode on pin 4. Symbol pins 1, 2, 3, 4 (R, G, B, K)
  are package pins 3, 1, 2, 4. Looking at side B with the USB connectors down, the mark on the body is on the right,
  the cathode at the silkscreen dot at the bottom right.
- Kingbright APTF1616LSEKJ3ZGKQBC (shopping list): common cathode on pin 1. Looking at side B with the USB connectors
  down, put pin 1 at the bottom right, at the dot on the board; the mark on the body is then on the left. Red stays in
  place, green and blue swap: LED_G (U304 pin 19) lights blue, LED_B (pin 20) lights green. Take this into account in
  the U304 firmware.

### Cables

The wire colours of the ready-made cables do not match the nets: check each wire with a meter, see
[microphone strip](../Mic_Strip/README.md) and [clock ring](../RGB_Clock/README.md). The wire gauge of the
Adafruit 3894 is not stated. It decides the hole in the grille, Ø2 or Ø3 mm: see [Enclosure](../Enclosure/README.md).

### Optional parts

- J301: Phoenix Contact 1803277 (LCSC C480537), 3.81 mm, 2 pins, right angle; two Ø1.2 mm holes on the board. Solder
  its pins from side B. If there is no mating plug, add the screw plug 1803578 (LCSC C480504).
- R206: 10 kΩ 0402, only if the cell has no NTC.

## Checks before power-up

1. Jumpers match the module. ESP32-S31: R111 and R112 empty. ESP32-S3: R111 and R112 fitted.
2. ESP32-S31: D+ and D− of the host port are not shorted to each other, to GND or to PD_RAW. Measure on the empty places
   R111 and R112, see [Soldering the ESP32-S31](#soldering-the-esp32-s31).
3. Cell protection: U201, Q201, R201, R202 and C201 fitted, **R218 empty**. Check the polarity of the cell plug against
   J201 (1 – BAT+, 2 – NTC, 3 – minus), and whether the cell has an NTC and which one (resistance between the yellow
   and black wires). Without an NTC fit R206.
4. The speaker plug fits J401 (JST PH, 2 mm pitch).
5. D301 is turned as described in [D301 orientation](#d301-orientation).
6. Nothing is plugged into J403 while the microphone strip is attached.
7. J303 pin 1 carries 5 V: connect the clock ring pin for pin.
8. A wired bell push on J301 is a dry contact only, never an old bell transformer.
9. First power from a PC port on J101: it powers and programs the board without a cell. On a 500 mA port keep
   MAX_LOAD = 1 and the ring dark. A blank ESP32-S31 keeps MAX_LOAD = 1 (charging and J102 off). With the ESP32-S3
   charging is enabled right after reset (R208).
10. Program U304 right after the module. Until then the LED and the ring are not controlled and the voltages cannot be
    read.

## Open items

Nothing on this board has been tested on hardware. The firmware for the module and for U304 is not written.

- ESP32-S31: the datasheets are preliminary; check newer versions. Soldering the six pads under the module through
  their holes has not been tried.
- Touch buttons J304: size of the electrodes, threshold, interference from the clock ring, wake-up from sleep.
- Motion sensor U305: soldering by hand, wake-up through U304 and the current in sleep.
- Power: start-up, overshoot, heating of U502, D501 and U202, and the voltages at J102 and at the far pixel of the
  ring at full load in the closed housing. D501 loses about 0.44 W at 0.4 V. The SW overshoot of U502 is not measured.
  Check C502 at 12 V and its ripple current rating (about 2.2 A RMS). Check a sudden loss of PD with the ring at full
  white.
- 3.3 V: the L201 current is up to 1.2 A by calculation (logic 0.753 A and clock 100 mA at VSYS 3.0 V), 1.4 A with a
  20 % margin. The current limit of U203 is 1.6–2 A, close to the saturation of the inductor. At full load measure
  the heating of L201 and U203 and the droop of +3V3 when the ring turns on during Wi-Fi and sound.
- Current: the module with BLE in light sleep, U304 in sleep, the board with the ring off.
- Amplifier: volume and power on the loudspeaker, the VSYS droop from the cell on loud passages, heating. The HAGC and
  AVTH settings are a calculation.
- microSD: edges at J402, read and write at 20 and 40 MHz with the ring, the microphones and the amplifier running,
  the value of R420.
- USB: both ports in both plug orientations, U102 switching between J101 and J102, the ESP32-S3 as USB host on J102.
  The impedance of the USB pairs is calculated, not measured. If the host at 480 Mbit/s has errors, try to limit it to
  12 Mbit/s.
- Y301 start-up and its frequency; C305 and C306 may need other values.
- Microphones: noise of the amplifier and clock ring converters in the recordings (U302 and L301 are about 18 mm from
  U404); a tone at 4.5 kHz from the [LED PWM of the clock ring](../RGB_Clock/README.md) on battery; which microphone
  ESP-IDF calls left; Wi-Fi and L501 noise after the strip is mounted in the housing.
- Wi-Fi with the antenna over the cut-out.
- Clock ring: no flashes at power-up, the quiescent current, the waveform at the first LED, the fit of the real J303
  plug and the cable bend.
- Housing: check the outline with a rigid 1.6 mm template (the speaker frame beside the cut-out must not lift the
  board). Check the clearance of the 1.6 mm microphone strip to S1 and S2. The lid windows, microphone holes, seals and
  the trims of the rib and the slot lip at the module are in the housing model and have to be made by hand. Then check
  that the board holds in the slot: on the right it enters the slot only for about 8 mm at the stop.
- The USB-C MC-121-L100 footprint follows the datasheet drawing, but the body size (8.94 x 3.16 mm) is not stated
  directly. It was derived from the total height of 3.26 mm and the usual USB-C dimensions. The lid windows depend
  on it.

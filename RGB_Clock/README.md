# RGB clock ring for the IKEA KALLSUP

**[Interactive simulator](KALLSUP-RGB.html)** · [Animation of the rollover at 12](KALLSUP-RGB.gif) ·
[1:1 fitting template](KALLSUP-RGB-1to1.pdf)

Open the downloaded HTML file in a browser. It works offline and needs no server or other files.
Choose the speaker or board view, set the time, press "Now", change the speed, brightness and seconds trail.
Hours are an amber dot on the inner ring, minutes a blue dot on the outer ring, seconds red. When minutes
and seconds coincide, the dot is white. In "Battery" mode press "Button S2" or "Bell push": the clock shows
for 10 real seconds after the last press, regardless of clock speed and pause. On USB power the clock is always on.

Clock ring rev 0.2. The board is routed in KiCad 10 but not made yet. The simulator shows the display,
not electrical behaviour. Firmware pending. [Main board rev 0.9](../ESP32S3_Board/README.md).

| Front side, 60 + 12 LEDs | Back side, J1 pads next to the 12 mark |
| --- | --- |
| ![Clock face](RGB_Clock_F.png) | ![Connection pads](RGB_Clock_B.png) |

[KiCad project](RGB_Clock.kicad_pro) · [Schematic PDF](RGB_Clock.pdf) · [KiCad schematic](RGB_Clock.kicad_sch) ·
[PCB](RGB_Clock.kicad_pcb) · [STEP assembly](RGB_Clock.step)

## Connection

**Connect only to J303 of the main board, with a JST PH cable.** Do not connect the ring to the J302 debug pads,
USB or the battery directly.

![J303 of the main board to J1 of the clock ring](J303.png)

| Clock ring | Label | Main board | Function |
| --- | --- | --- | --- |
| J1.1 | +5 | J303.1 | LED_5V after D501 or D502 |
| J1.2 | GND | J303.2 | Ground |
| J1.3 | DI | J303.3 | 5 V data through U303 and R311 (100 Ω) to the input of D1 |

Looking at the back of the ring with the 12 at the top, the pads are **+5, GND, DI** from left to right.
Pad 1 is square. On the main board J303 is a horizontal JST PH S3B-PH-SM4-TB, 2 mm pitch, on side B facing
the keys. Mating parts: PHR-3 housing, SPH-002T-P0.5S or SPH-004T-P0.5S contacts.

Wire: about 100 mm, insulation **no thicker than Ø0.9 mm** (AWG28). Ready-made cables are usually thicker, see
[Cables](../Enclosure/README.md#cables-to-j403-and-j303).
Before soldering, check the cable by pin numbers, not by colours. JST rates PH at 2 A with AWG24 wire.
Full white draws 1.1 A: with AWG28, check the heating.

## Power and display

The ring carries only D1–D72, a 100 nF capacitor at each pixel and C73 (10 µF) at the input. The boost converter, the
data buffer and the power switch are on the main board, see
[Clock ring output](../ESP32S3_Board/README.md#clock-ring-output). The order of switching on and off is in its
[Firmware notes](../ESP32S3_Board/README.md#firmware-notes).

- Unlit but powered pixels draw about **22 mA**: 72 × 0.3 mA, the typical datasheet value of the LED C2909055. With the
  C3014684 it would be 18 mA (72 × 0.25 mA at 4.5 V).
- **Full white only from the IKEA SJÖSS 20 W charger (PD 12 V / 1.67 A)**, with charging and J102 off and after checking
  the heating and the voltage at D72. Estimate: 72 × (15 + 0.3) mA = 1.102 A, about 5 W.
- On battery the limit is **100 mA**. This is a limit for the brightness control, not a hardware cut-off.
- On USB the time shows all the time. On battery the clock turns on for 10 s after S2 or a bell press; a new event
  restarts the countdown.
- Data format at the ring input: GRB, MSB first, 800 kbit/s. 72 × 24 bits take 2.16 ms, then keep DI low for at least
  300 µs.
- D1–D60 on Ø62 mm: minutes and running seconds. D1 is at the 56-minute mark, then clockwise,
  D5 at the top, D60 at the 55 mark. D61–D72 on Ø54 mm: hours. D61 is at 11 o'clock, then counter-clockwise,
  D72 at the top. Its DOUT output is not connected.
- To check on the prototype: the inrush current, the 3.3 V droop while Wi-Fi and the amplifier run, the heating of U203
  on the main board, flashes at reset, phantom powering through the data line, the signal quality at D1 and the
  [noise in the microphones](#led-pwm-and-microphones).

### LED PWM and microphones

The PWM frequency of the C2909055 is **4.5 kHz** (typical, OPSCO datasheet rev. A/1). The eye does not see this flicker,
but the frequency is audible and lies in the recording band of the microphones: up to 8 kHz at a 16 kHz sample rate.

The microphones are digital, so this noise can reach them only through their 3.3 V supply, and only on battery: there
U302 feeds the ring from the same 3.3 V rail. On USB power the ring takes its 5 V before the 3.3 V converter.

| On battery, **calculated, not measured** | Noise, dB SPL(A) |
| --- | ---: |
| Normal clock display | 8–15 |
| Ring at the 100 mA limit, pixels out of step | 15–16 |
| The same, all pixels in step | 31–35 |
| For comparison: own noise of a microphone | 28 |

The calculation assumes 5 mA per colour, the +3V3 dip from the TPS63001 datasheet plot (100 mV for a 400 mA step) and the
60 dB supply rejection of the MSM261DDB019. The board does not need a change for this.

**Check on the prototype:** on battery, record silence with the ring on and off and compare the spectrum around 4.5 kHz.
If the tone is there:

- dim the ring or turn it off during a call on battery;
- on the [microphone strip](../ESP32S3_Board/README.md#microphone-strip) fit 1 µF (C52923, 0402) as C416 and C417
  instead of 100 nF: by calculation 8 dB quieter.

## Mounting on the housing

Outer diameter 68 mm, cut-out 48 mm, ring width 10 mm. The centre is the middle of the 70 × 70 mm face. The through holes
of the grille stay inside the cut-out.

Print the [template](KALLSUP-RGB-1to1.pdf) on A4 at 100 % scale and check the 50 mm scale bar. Point the 12 towards the
keys. The hole for the wires, the way of the cable and the order of assembly are in
[Cables](../Enclosure/README.md#cables-to-j403-and-j303) of the housing.

![Plug in J303, loop in the housing and the wires soldered to the ring](../Enclosure/cables/ring_plug.png)

## Production files and parts

Files of **clock ring r02**: [Gerber and drill files](production/RGB_Clock_r02_Gerber.zip) ·
[BOM](production/RGB_Clock_r02_BOM.csv) · [CPL](production/RGB_Clock_r02_CPL.csv).

- FR-4, 2 layers, 1.6 mm, 1 oz copper, white solder mask, black silkscreen.
- All 145 parts are on the front, meant for factory assembly. Only the wires to the three J1 pads on the back are
  soldered by hand; these pads have no paste openings.
- LED pins: 1 VDD, 2 DOUT, 3 GND, 4 DIN. In the outer row pin 1 faces **the centre**, in the inner row it faces
  **away from the centre**. The pin 1 mark ("+") is on the board.

| References | Part | Qty per board | LCSC |
| --- | --- | ---: | --- |
| D1–D72 | SK6805-EC14, 1.4 × 1.4 mm | 72 | C2909055 (OPSCO) or C3014684 (NORMAND) |
| C1–C72 | 100 nF, 0402 | 72 | C1525 |
| C73 | 10 µF, 10 V, 0603 | 1 | C19702 |

The BOM file lists the C3014684. The currents and the PWM frequency on this page are for the C2909055.

## Checks

ERC and DRC of rev 0.2 report no violations, no unrouted connections and no differences from the schematic.
The board has 153 tented vias, 0.55/0.30 mm, no via-in-pad. The smallest gap from a drill edge to a pad is
0.365 mm. Epoxy via filling is not needed. LED_5V reaches J1.1 through five parallel vias and 0.8 mm tracks on B.Cu:
at full white, 1.1 A, one via carries up to 0.25 A. The link from D60 to D61 runs on B.Cu, so the +5 V pour on F.Cu is
a closed ring and the current spreads both ways. By a copper resistance calculation the pour drops up to 7 mV.

Open [RGB_Clock.kicad_pro](RGB_Clock.kicad_pro) together with the local libraries in this folder
(`Clock.kicad_sym`, `Clock.pretty`). The board pictures inside the simulator illustrate the display only;
the current layout is in the KiCad files.

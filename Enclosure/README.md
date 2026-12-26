# IKEA KALLSUP housing: 3D model

FreeCAD model of the IKEA KALLSUP speaker housing and the parts inside it, with the new boards in place:
the [main board](../ESP32S3_Board/README.md) rev 0.9 in the slots of the original board, the
[microphone strip](#microphone-strip) on the top wall and the [clock ring](../RGB_Clock/README.md) rev 0.2 on the
front face, with [both cables](#cables-to-j403-and-j303). The model was used to draw the outline of the main board
and to find where its parts come close to the housing.

Most outside dimensions are measured with a caliper or ruler. The slot lips, the ribs, the inside of the lid and
the speaker depth are estimated from photos and are good to about 0.3 mm.

![Housing model: from the front, from the back without the lid, lid pulled back, section at X = 35](kallsup_preview.png)

## Files

| File | Contents |
| --- | --- |
| [kallsup.FCStd](kallsup.FCStd) | FreeCAD 1.1 document: the housing and its original parts with colours, and a `Parameters` sheet with every dimension and its source (M measured, P from photos) |
| [kallsup.step](kallsup.step) | The same model in STEP, one body per part |
| [kallsup_drawing.pdf](kallsup_drawing.pdf) ([sheet 1](kallsup_drawing.png), [sheet 2](kallsup_drawing_2.png)) | Dimension drawing of the housing from kallsup.FCStd, two sheets: sections with the sizes that matter for a board in the slots; the lid from inside, the ribs and the speaker. Black: measured, red: estimated from photos |
| [kallsup_board.FCStd](kallsup_board.FCStd) | The housing with the main board rev 0.9 and all its parts. Lid with the USB-C windows, microphone holes in the top wall, rib and slot lip trimmed at the module |
| [mic_strip/kallsup_mic_strip.FCStd](mic_strip/kallsup_mic_strip.FCStd) | The same with the microphone strip, its cable, the key frame and the lid catches |
| [mic_strip/mic_strip.png](mic_strip/mic_strip.png) | Pictures of the microphone strip in the housing |
| [cables/kallsup_cables.FCStd](cables/kallsup_cables.FCStd) | Both cables with their plugs in the closed housing, the clock ring outside |
| [cables/mic_plug.png](cables/mic_plug.png), [cables/ring_plug.png](cables/ring_plug.png) | Pictures of the plugs in J403 and J303 |

The boards in the model come from [ESP32S3_Board.step](../ESP32S3_Board/ESP32S3_Board.step),
[Mic_Strip.step](../Mic_Strip/Mic_Strip.step) and [RGB_Clock.step](../RGB_Clock/RGB_Clock.step).

## Axes

Millimetres. The origin is the front bottom left outer corner of the cube, looking at the grille.
X runs from left to right, Y from the grille to the lid, Z from the feet up.
The main board documentation uses the same axes; in its KiCad files they are shifted by (100, 50) mm.

## Parts of the model

- `shell`: the housing. 70 mm cube, 2 mm walls, two Ø12 button holes and the light pipe hole in the top wall.
  The front grille is a hole in the middle and eight rings of holes: the inner six go through the wall, the outer two
  are blind. The back opening tapers over 3.6 mm of depth (about 5°). All ribs inside start at the front wall:
  under the top wall two long ribs beside the light pipe and two short ones near the edges, a row on each side wall,
  two on the bottom, and the supports of the battery holder. Also inside: the board slots, a ring for the speaker
  frame and three bosses for its lugs. The bottom has holes for the lid screws above the back feet.
- `feet`: four feet, Ø8.3, 3.3 high, recessed at the end. The lid screws go through the two back feet.
- `keys`: rubber keys in the button holes, with pads under the top wall.
- `light_pipe`: from the hole in the top wall down to the LED on the board.
- `lid`: 66.6 x 66.6, 2 thick, flush with the back edge, its edges tapered like the opening. Inside: the USB-C
  window with a frame round the rubber gasket, two pairs of lugs that hold the back edge of the board (a wedge
  below, a hook above; X 13.35 and 56.65), two supports for the battery holder, two screw bosses on the axes of the
  back feet, a box open at the bottom between the supports, stiffening ribs and two clips at the top.
- `lid_pads`: foam in the supports of the lid, presses the battery holder.
- `lid_seal`: black seal along the edge of the lid, inside the opening.
- `ikea_board`: the original board, 51 x 35.8 x 1.5, against the stops of the slots (only in kallsup.FCStd): 6 x 6
  buttons with the LED between them, USB-C in a rubber gasket on the lower side, two 470 µF capacitors, the speaker
  connector (2 mm pitch) and the battery connector.
- `speaker`: 4 Ω 3 W. Soft gasket, steel frame Ø46.61, basket with windows, cone and magnet Ø29.7. Three lugs at
  30°, 150° and 270° are screwed to the bosses of the front wall. About 29.2 from the gasket to the back of the magnet.
- `battery_holder`: holder of the 14500 cell, a tube with a flat plate behind it.

Not modelled: the draft of the moulding, the rim inside the edge of the lid, two low bosses on the bottom at the back
edge, screws and wires. The key frame and the lid catches on the top wall are only in the microphone strip model.

## Main dimensions

Measured:

| Dimension | mm |
| --- | --- |
| Housing | 70 x 70 x 70, walls 2. At the back edge 69.8 wide (X) and 69.4 high (Z); the model uses 70 |
| Feet | Ø8.3, 3.3 high |
| Lid | 66.6 x 66.6, 2 thick, flush with the back edge; the opening tapers over 3.6 of depth |
| USB-C window of the original lid | 9 x 3.2, centre at Z 55.1 |
| Button holes | Ø12, centres at X 20 and 50, Y 35 (35 from the front face) |
| Stop of the slots | 38.7 from the back edge (Y 31.3) |
| End of the slot shelves | 14.1 from the back edge (Y 55.9) |
| Original board | 50.98 x 35.8 x 1.5 |
| Ribs | 0.8 thick. Under the top wall: 51.4 between the inner sides of the two short ribs, 14.6 across the shelves of the two long ribs at their back ends |
| Lid catches on the top wall | each 10.1 wide, 20.0 apart (X 14.9–25.0 and 45.0–55.1) |
| Edge of the key rubber | 17.1 from the back edge (Y 52.9) |
| Speaker | frame Ø46.61, magnet Ø29.7 |

The `Parameters` sheet in kallsup.FCStd lists all dimensions, the estimated ones included. The
[dimension drawing](kallsup_drawing.pdf) shows them in sections under the same letters, the estimated ones in red.

## Board slots

The board lies in two slots on the side walls, under the top wall with the buttons. In section a slot is a rib from
the wall, a shelf across its end and two lips on the shelf, 2.05 mm apart. The board rests on the lower lips, its
bottom at Z 57.0.

- The shelf with the lips runs from the front wall to 14.1 mm from the back edge (Y 55.9); the rib runs almost
  through the housing.
- The board edge goes between the lips up to a stop inside the slot, 38.7 mm from the back edge (Y 31.3).
- The upper lip gets wider towards the stop: at the entrance it covers 0.5 mm of the board, at the stop about 3 mm.
- In front of the stop the lips turn into the wall. There the board must be at least 3.5 mm narrower than the
  original board on each side. The main board is 3.7 mm narrower (X 13.2–56.8).
- Below the board the lower lip reaches in to X 10.15 (Y up to 55.9, Z 56.05–57.0). Keep part bodies on the lower
  side at least 1.7 mm from the side edges of the board, as on the original board.

## Main board in the housing

The main board with all its parts sits where the original board was: on the lower lips of the same slots, side F
down to the speaker, side B up to the top wall. Its bottom is at Z 57.0, its top at Z 58.6, 0.1 mm higher than the
original board (1.6 mm instead of 1.5 mm). The model takes the board without the microphone strip; the remains of
the bridges, 1.6 mm in front of the front edge, are included.

On side B: the buttons S1 and S2, the LED under the light pipe, the ESP32 module, the motion sensor U305, the 5 V
converter, J303 for the clock ring and J403 for the microphone strip.

The model was checked for parts of the board that enter the housing: in place on the lower lips, pressed up to the
upper lips, while the board slides into the slots and while the lid closes. The check is only as good as the model.

- No part on the board touches the housing, in place or during assembly. The front edge of the board itself meets
  the speaker and the housing (2.39 and 0.44 mm³ in the model); see "Front edge and speaker".
- Smallest gaps: USB-C in the lid windows 0.2 mm (by design), J303 to the shelf of a long rib 0.35 mm, J201 to the
  lower slot lip 0.36 mm, D503 to a rib 0.45 mm, SW301 to the speaker 0.47 mm. U305 has more than 1 mm around it.

The plugs and the card also have room on the board:

| Connector | Nearest part |
| --- | --- |
| J303, clock ring | D501, 1.2 mm behind the plug while it enters the connector; nothing at the sides |
| J403, microphone strip | nothing within 3 mm |
| J402, microSD card | R406, 0.95 mm beside the card |
| J201, cell | Q201, 1.0 mm from the connector and lower than it (1.55 mm) |
| J401, speaker | Q201, 0.85 mm from the connector and lower than it |
| J101 and J102, USB-C | 3.6 mm between the two plugs at the widest plug the standard allows, 12.35 mm |

**Board thickness.** 1.6 mm nominal. The original 1.5 mm board is a little loose in the slots. The six layers of the
main board add up to 1.54 mm, 1.38 to 1.69 mm with the tolerance. The thickest still fits: 2.05 mm between the slot lips,
1.9 mm between the lid lugs at the board edge.

**Front edge and speaker.** The front edge has a 13 x 5.5 mm cut-out over the speaker frame (X 28.5–41.5,
Y 6–11.5). A 1:1 paper template of the board was tried in a real housing: the first, 1 mm shallower cut-out just
touched the speaker frame, the rest of the outline fitted. One place the paper may not show: the frame is round,
and beside the cut-out it is 0.4 mm above the board bottom in the model, its soft gasket 0.9 mm (the gasket reaches
under the board at X 26–44). Pressed up to the upper lips, the board rises by 0.45 mm and then meets only the gasket.
To clear the steel frame, the cut-out would have to be about 17 mm wide.

**Ribs over the board.**

- The two long ribs under the top wall (X 30.2 and 39.8) come down to Z 59.1, behind Y 44.9 to Z 59.7. The board
  on the lower lips has 0.5 mm below them; pressed up, it touches them. Side B has no parts under them except
  the module.
- The rib at X 39.8 (right of the middle seen from the grille) runs over the module, whose top is at Z 61.8. This rib
  with its shelf is cut away over 28 mm from its back end: at Y 37.9–50.5 up to Z 62.5, further back completely.
  0.75 mm remains to the module.
- The upper slot lip on the same side is cut back at the module to X 59.1 at Y 38.9–48.9 (up to 1.1 mm removed).
  Otherwise the antenna end of the module runs into it. The lip does not hold the board there: the board is cut out
  under the antenna.
- Both trims are in kallsup_board.FCStd (part `shell_esp32s3`). In the real housing, make them with a knife or burr.

**Antenna cut-out.** The board is cut out under the module antenna (X 52.1–60.5, Y 39.25–57.9). The right edge of
the board sits in its slot only at Y 31.3–39.25, the left edge up to the end of the slot (Y 55.9). The lid lugs hold
the back edge.

**Buttons.** S1 (BOOT) and S2 are 6 x 6 mm, 7.5 mm high, like the original buttons. Because of the thicker board
their top is 9.1 mm above the board bottom instead of 9.0 mm. Centres at X 20 and 50, Y 35. Rated travel
0.20 ± 0.10 mm.

**microSD.** On side F, opening towards the front cut-out. An inserted card stands 4.35 mm out of the holder; its end
is at Y 11.2, 0.3 mm past the edge of the cut-out and 1 mm from the speaker. Change the card with the board out of the
housing.

**Lid windows.**

- J101 (X 35, USB-C power input, where the original USB-C was) and J102 (X 19.05, the optional USB-C host port, fitted
  only if needed) go through the lid. Their faces stand 0.17 mm out of the outer lid surface.
- The windows follow the connector shell with 0.2 mm clearance: 9.34 x 3.56 mm, centre at Z 55.32. Widen the
  original window (9 x 3.2 mm, Z 55.1) for J101; cut a new one for J102 only if J102 is fitted.
- Mark the windows from the original USB window: the paper template sat against the lid in the same way as the
  original board.
- The bell push terminals J301 are not fitted (DNP). If they are fitted, they need a window X 44.0–54.1, Z 48.9–57.3:
  0.5 mm wider than the terminals at the sides and bottom, at the top 0.3 mm above the board bottom. The terminals go
  through the lid, their end is flush with its outer surface (Y 70), and the plug goes in from outside.
- kallsup_board.FCStd (part `lid_esp32s3`) has the windows for J101 and J102.

## Microphone strip

![Microphone strip in the housing](mic_strip/mic_strip.png)

Both microphones sit on a strip 47.4 x 6.5 mm. It hangs on two bridges at the front edge of the main board and is
[broken off after bring-up](../ESP32S3_Board/README.md). Then it is glued inside to the top wall, between the key
frame and the lid catches, and connected to J403 with a cable. Sound comes in from above, **not through the speaker
grille**. A [separate 0.8 mm strip](../Mic_Strip/README.md) is the fallback if the 1.6 mm strip is too thick.

From the microphone to the air: 3.1 mm in the model (strip 0.6, tape 0.5, wall 2), **about 3.8 mm** with the
broken-off strip (1.6 + 0.15 + 2).

Positions in housing axes, mm:

| Item | Position |
| --- | --- |
| Strip | X 11.3–58.7, Y 54.0–60.5; 0.6 thick in the model |
| Holes in the top wall | Ø1.5, centres at X 14 and 56, Y 58 (12 from the back edge of the housing) |
| Holes in the tape | Ø2, same centres |
| Tape | double-sided, over the whole strip: 0.15 for the broken-off 1.6 mm strip, 0.3 for the separate 0.8 mm strip; 0.5 in the model |
| J403 on the main board | X 35, Y 61.5, side B, opening towards the lid |

Gaps in the model, mm:

| Between | Gap |
| --- | --- |
| Strip and key rubber | 1.10 |
| Strip and key frame | 1.60 |
| Strip and lid catches | 1.30 |
| Strip and the buttons of the main board while it slides in | 0.72; 0.27 with the board pressed up |
| Wires and lid, key frame, J403, module | 0.27; 0.38; 0.49; 0.35 |
| J403 and housing | 1.40 |

The edge of the key rubber is 17.1 mm from the back edge of the housing (Y 52.9); the key frame starts 0.5 mm further
in. The lid catches take Y 61.8–68.1 (from a photo, about ±0.3 mm). That leaves a free band of 8.9 mm on the wall, and
the 6.5 mm strip sits in it at Y 54.0–60.5.

**These gaps are for a strip 1.1 mm high with its tape**: 0.6 + 0.5 mm in the model, or the separate strip
0.8 + 0.3 mm. The broken-off strip with 0.15 mm tape hangs 0.65 mm lower. The wires still fit, but only about
0.07 mm is left to the buttons of the main board, and if the board is pressed up they touch the strip. So slide the
board in while pressing it down. If it still touches, file the strip down to 0.4 mm on its side F over the buttons,
at X 17.5–22.5 and 47.5–52.5; there is no copper in that layer there.

Assembly:

1. Undo the two screws, take off the lid and slide the original board out. The keys, the speaker and the cell stay in
   the housing; cover the speaker against chips. Mark two holes on the top wall, 12 mm from the back edge and 14 mm
   from the side faces. Drill Ø1.5, remove burrs and chips. Inside the lid, cut away 5 mm of the thin middle rib
   opposite J403 (Z 59–64): the wires turn there.
2. Punch two Ø2 holes in the tape. Stick it to the clean side of the strip so that the sound holes stay open.
3. Break the strip off the main board if not done yet, and solder the cable to it while it is outside. Glue the strip
   in, looking at it from outside the housing: the Ø0.5 hole of the strip must be seen in the middle of the hole in
   the wall. Press it along its whole length. **Do not push anything into the holes**: the microphone membranes are
   behind them.
4. Lead the cable end back and slide the main board in under the strip.
5. Plug the cable into J403, turn the wires up at once and tuck the spare wire forward between the ribs. Close the
   lid.
6. If wanted, stick an acoustic mesh over the holes outside against dust, with glue only at the edges.

Checks on the assembled unit:

- Sealing. With the speaker off and a fixed gain without AGC, record white noise from a source 0.5 m away for more
  than 10 s. Then close the inlet **from outside**, without pressing anything into the channel, and record again.
  Target for each microphone: more than 25 dB attenuation in the 100 Hz–8 kHz band, better 30 dB. With open inlets
  the two microphones differ by less than 3 dB. The requirements are in the
  [Espressif microphone design guidelines](https://docs.espressif.com/projects/esp-sr/en/latest/esp32/audio_front_end/Espressif_Microphone_Design_Guidelines.html).
- Wi-Fi level with and without the strip: the module antenna is about 7 mm below the right microphone.
- Converter noise in the recording: the coil L501 is under the left microphone, about 4 mm away.

## Cables to J403 and J303

How the plugs go into J403 and J303 and whether the wires have room with the lid closed. In the model **both
cables fit, and the main board needs no change**. This is not yet checked in a real housing, and the ribs of the
housing and the lid are taken from photos.

![Microphone cable plug in J403](cables/mic_plug.png)

![Clock ring cable plug in J303](cables/ring_plug.png)

| | J403, microphone strip | J303, clock ring |
| --- | --- | --- |
| Plug | JST SHR-04V-S, 5 x 5 x 2.8 mm | JST PHR-3, 7.8 x 6.9 x 4.5 mm |
| Plug stands out of the connector | 2.0 mm | 2.0 mm |
| Free space behind the plug | 2.0 mm, then the lid | 6 mm to D501 (2.3 mm high), 14 mm to button S1 |
| Wire in the model | Ø0.9 mm | Ø0.9 mm |
| Length from the plug to the solder joint | 54 mm, cut to about 6 cm | 85–89 mm, cut to about 10 cm |
| Smallest gaps of the wires | lid 0.27, key frame 0.38, module 0.35, J403 0.49 mm | hole in the wall 0.16, J303 0.18, its plug 0.21, leads of J401 0.74, keys 0.95, D501 0.98 mm |

**Microphone strip cable.** Behind the plug there is little room. The wires turn up at once and run forward over
J403, with an inner bend radius of 0.75 mm. **Cut away 5 mm of the thin middle rib of the lid opposite J403
(Z 59–64)**: otherwise it presses on the two middle wires by 0.4 mm. Wire thinner than Ø0.9 mm is easier to lay; the
SH contacts take insulation of Ø0.4–0.8 mm.

**Clock ring cable.** J303 sits on side B in front of the buttons, left of the front cut-out (centre X 22.4,
Y 11.6), opening towards the lid. Pulling the plug out takes 5 mm; D501 is 6 mm behind it. The spare wire lies in a loop
of one and a half turns between J303 and button S1.
The ring sits outside on the front face, centred at X 35, Z 35, its back 1.5 mm from the grille. Its Ø48 mm centre
cut-out leaves 1.93 mm radial margin to the through holes of the grille.

1. Drill Ø2 mm through the grille at X 23.47, Z 60.25 (from the left and bottom edges, looking at the grille), in one of the
   blind holes near 11 o'clock. The ring covers it. Less than 1 mm is left to the main board: check the way through, the
   ribs and the cable bend on the open housing before drilling.
2. Solder three wires of 100 mm to J1 of the ring and relieve the strain on the joints. Push them from outside through the
   hole. Stick the ring on with a narrow strip of foam double-sided tape all round its edge, 2–4 mm wide and 1.5 mm thick,
   like the gap in the model. The solder joints and the wires stay inside the strip.
3. Lead the wires out through the open back of the housing and fit the PHR-3 plug on them: the finished plug does not pass
   through the hole. Plug it into J303 while the board is outside, slide the board in and lay the loop.

With a ready-made cable that already has its plug, work the other way round: plug it into J303 while the board is
outside, pull the free ends from the inside out, slide the board in, solder the ends to J1 and stick the ring on.

To take the board out later, unplug J403 and draw the board out by 52 mm: the J303 plug then comes to the edge of the
housing and can be pulled off. This needs 78 mm of wire; the loop holds 80 mm.

The leads of the speaker connector J401 stand 1.8 mm out on side B, and the loop passes over them. Cut them shorter
or cover them with tape.

Three equal round wires need a hole of at least 2.155 times the diameter of one insulated wire: Ø2 mm is enough for
Ø0.9 mm. Ready-made PH cables usually have AWG26 wire, Ø1.3 mm. They need a Ø3 mm hole and a 2 mm gap behind the ring instead
of 1.5 mm. Such a loop also fits in the model, but its turns touch each other and the plug.

J303 and both plugs are drawn from the JST [SH](https://www.jst-mfg.com/product/pdf/eng/eSH.pdf) and
[PH](https://www.jst-mfg.com/product/pdf/eng/ePH.pdf) catalogues. The STEP of the main board has the same J303.

## Open items

- Board height in the slots. Photos give 9.5–9.7 mm from the inside of the top wall to the top of the original
  board, and the model uses that. One caliper reading gave 8.6 mm, which the slot lips do not allow. The height
  matters for the trim of the rib over the module, the gap between the buttons and the microphone strip and the room
  above the speaker frame.
- Front edge and speaker: before ordering, check with a rigid 1.6 mm template (card) that the speaker frame and
  gasket do not lift the board beside the cut-out.
- Antenna cut-out: check in the real housing that the right edge of the board is held well enough (in the slot only
  at Y 31.3–39.25).
- Before gluing the microphone strip, measure in the housing: the distance from the edge of the key rubber to the
  lid catches along the wall (8.9 mm in the model, at least 7 mm needed), and how far the catches hang down from the
  wall (1.1–1.3 mm in photos; the strip with tape takes 1.1 mm). The original buttons pass under the catches, so the
  board passes under the strip if the strip is not lower than the catches. The broken-off strip with 0.15 mm tape
  takes 1.75 mm, which is lower.
- Buttons: after closing the lid, check that both keys return freely and do not press the buttons on their own,
  especially S1 (BOOT) at power-up.
- Check the lid window sizes against the real connectors and plugs.
- Both cables are checked only in the model, not yet in a real housing.

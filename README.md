# XIAO Digital Bicycle Horn with 4 Custom Sounds

![The finished bicycle horn: speaker unit and four-button pad on a handlebar](images/cover.jpg)

A rechargeable electronic horn for your handlebar. A compact speaker unit and a separate four-button pad mount on the bar, and each button plays one of your own sound files from a microSD card: a classic bell, a car horn, a voice clip, whatever you like. Inside, a Seeed Studio XIAO SAMD21 drives a DFPlayer Mini MP3 module and a 2 inch speaker. A 1200 mAh LiPo charges over USB-C, a red and a blue light on the back show charging and full, and a small switch turns it off. Check your local rules for bicycle bells and horns before you rely on it as your only warning device.

Remix of [Digital Bicycle Horn With Customizable Sound](https://www.instructables.com/Digital-Bicycle-Horn-With-Customizable-Sound/) by gokux, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in this repository: the sketch `digital-bicycle-horn.ino` in `source/upstream/code-from-step-05/` (saved as a file from step 5 of the original article), and the print files in `print-files/`.

A rechargeable electronic horn for a bicycle handlebar. The speaker unit holds a Seeed Studio XIAO SAMD21, a DFPlayer
Mini MP3 module, a 2 inch speaker, a 1200 mAh LiPo, a USB-C charger and a 5 V boost converter. A separate pad with four
buttons sits by your thumb; each button plays one sound file from the microSD card. Two small lights on the back show
charging (red) and full (blue), and a slide switch turns it off.

Check your local rules for bicycle bells and horns. In many places a bell is required and a loud horn is restricted;
use this as an extra, not as your only required warning device.

Design: Digital Bicycle Horn With Customizable Sound by gokux, CC BY-NC-SA 4.0 —
https://www.instructables.com/Digital-Bicycle-Horn-With-Customizable-Sound/ . The sketch is the one shown in step 5 of
that article (same licence), saved as a file in the GitHub repository. This guide and parts list were written by
Hawkridge; the print files and the sketch are unchanged. This remix has not been built and tested by Hawkridge yet.

### What you need

The Bill of Material lists every part with a link. In short:

- Seeed Studio XIAO SAMD21 (the sketch is for the SAMD21 core, not the ESP32-C3 or RP2040 XIAO).
- DFPlayer Mini MP3 module (MP3-TF-16P) and a microSD card of 32 GB or less.
- MT3608 boost converter module and a TP4056 USB-C charger module with battery protection (6 pads).
- A 3.7 V 1200 mAh LiPo cell, 703048 size (about 7 x 30 x 48 mm), with its own protection board.
- A 2 inch 4 ohm 3 W speaker with a 52 mm square frame (corner holes 42 mm apart).
- An SS12D07 mini slide switch (3 pins, 2.0 mm pitch), four 6 x 6 x 9 mm tactile buttons, one red and one blue
  2 x 5 x 7 mm rectangular LED.
- 5-core 26 AWG cable (about 30 cm), 26 AWG hookup wire, M3 countersunk screws (4 x 12 mm, 2 x 16 mm, 3 x 20 mm),
  3 M3 nuts and PLA+ filament.
- Tools: a 3D printer, a soldering iron, a desoldering pump or wick, a multimeter, a hot glue gun and side cutters.

### 1. Upload the sketch first

Program the XIAO before it goes into the case.

1. Install the Arduino IDE (version 2.x).
2. In File > Preferences > Additional boards manager URLs, add
   `https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json`. Then install **Seeed SAMD Boards** in
   Boards Manager.
3. In Library Manager, install **DFRobotDFPlayerMini**. SoftwareSerial comes with the Seeed SAMD core.
4. Open `digital-bicycle-horn.ino` from the GitHub repository (folder `source/upstream/code-from-step-05/`).
5. Select **Seeeduino XIAO** and its port, then upload. If the port disappears, double-tap the tiny RST pads with
   tweezers to enter the bootloader and upload again.

What the sketch does:

- It talks to the DFPlayer at 9600 baud on a software serial port: the XIAO receives on **D6** and sends on **D7**.
- It sets the volume to 30 (the maximum). Change `myDFPlayer.volume(30)` to a lower number (0-30) if it is too loud.
- Buttons on **D0, D1, D2, D3** use the internal pull-ups; pressing one connects the pin to GND and plays track 1, 2,
  3 or 4. After each press it waits 0.5 s.
- If the DFPlayer does not answer at start (no card, or the data wires swapped) it stops and prints "Unable to begin"
  on the serial monitor.

### 2. Print the parts

Upstream printed everything in PLA+ at 0.2 mm layers and 100 % infill, in black and orange. Print the handlebar mount
first and check it fits your bar.

Speaker unit: `MAIN BODY.stl`, `FRONT COVER.stl`, `SPEAKER GRILL.stl`, `cycle mount.stl`.

Button pad: `BUTTON PAD MAIN BODY.stl`, `BUTTON SUPPORT.stl`, `BUTTON MOUNT.stl`, `BUTTON CAP.stl` (print 4).

`cycle bell v1.step` is the full assembly, for editing in a CAD program. You do not need to print it.

### 3. Set the boost converter to 5.0 V

Do this before you wire anything else, because a new MT3608 can put out much more than 5 V.

1. Connect the battery (or a 3-4 V bench supply) to the MT3608 VIN+ and VIN-.
2. Measure OUT+ to OUT- with a multimeter. Turn the small potentiometer anticlockwise (a new module can need 20 turns
   or more before the output starts to change) until it reads 5.0 V.
3. Disconnect the input.

### 4. Prepare the modules

1. **DFPlayer:** desolder the header pins it came with; the module sits flat in its slot. Take care not to lift the
   pads.
2. **Charger lights:** desolder the two small SMD LEDs on the TP4056 board. On each footprint, find the pad that joins
   the other LED (the shared + side, check with the multimeter's continuity mode). Solder a wire from that shared pad
   to the long legs (anodes) of both 2 x 5 x 7 mm LEDs. Solder a wire from the other pad of the old red LED to the short
   leg of the red LED, and from the other pad of the old blue LED to the short leg of the blue LED. The resistors on the
   board stay as they are.

### 5. Wiring

Speaker unit power path: battery -> charger -> switch -> boost converter -> XIAO and DFPlayer.

| From | To | Note |
|---|---|---|
| Battery + (red) | Charger B+ | cut the plug off, solder |
| Battery - (black) | Charger B- | |
| Charger OUT+ | Switch, middle pin | |
| Switch, outer pin | MT3608 VIN+ | switch on = power on |
| Charger OUT- | MT3608 VIN- | |
| MT3608 OUT+ | XIAO 5V pin | set to 5.0 V first (step 3) |
| MT3608 OUT- | XIAO GND | |
| XIAO 5V pin | DFPlayer VCC (pin 1) | |
| XIAO GND | DFPlayer GND (pin 7) | |
| XIAO D7 | DFPlayer RX (pin 2) | XIAO sends |
| XIAO D6 | DFPlayer TX (pin 3) | XIAO receives |
| DFPlayer SPK_1 (pin 6) | Speaker + | |
| DFPlayer SPK_2 (pin 8) | Speaker - | |

Pin numbers follow the DFPlayer Mini pinout: pins 1-8 (VCC, RX, TX, DAC_R, DAC_L, SPK_1, GND, SPK_2) on one side, pins
9-16 on the other. Check the labels printed on your board.

Note: the upstream wiring picture draws D6 to RX and D7 to TX. The sketch itself sets D6 as the XIAO's receive pin and
D7 as its send pin, so this guide wires D7 to the DFPlayer RX and D6 to the DFPlayer TX. If you get "Unable to begin",
swap these two wires.

Upstream switches the negative line; this guide puts the switch in the positive line, which does the same job.

Button pad (through the 5-core cable):

| Cable core | XIAO pin | Button pad |
|---|---|---|
| core 1 | GND | one leg of every button (shared) |
| core 2 | D0 | button 1, other leg |
| core 3 | D1 | button 2, other leg |
| core 4 | D2 | button 3, other leg |
| core 5 | D3 | button 4, other leg |

A 6 x 6 mm button has 4 legs in two joined pairs. Use two legs that sit diagonally opposite: they are always on
different sides of the switch.

### 6. Assemble the speaker unit

1. Push the charger board and the two LEDs into their slots in the back wall, with the USB-C socket at its opening and
   the LEDs in the two 2 x 5 mm holes. Do not crush the LEDs.
2. Solder the battery to B+ and B-, then lay the cell in its slot.
3. Solder two wires to the slide switch and press it into its pocket in the back wall.
4. Wire the charger, switch and MT3608 as in the table, then press the MT3608 into its slot.
5. Strip about 20 mm of the outer sheath from one end of the 5-core cable, pass it through the cable hole in the main
   body and solder it to GND, D0, D1, D2 and D3 on the XIAO. Solder short power wires to the XIAO 5V and GND pins.
6. Press the XIAO and the cable into their slot and fix both with hot glue (strain relief for the cable).
7. Wire the XIAO to the MT3608 output and to the DFPlayer, and solder two wires from SPK_1 and SPK_2 for the speaker.
   Glue the DFPlayer into its slot with its microSD slot reachable.
8. Solder the speaker wires, set the speaker into the main body and line up its corner holes.
9. Put the speaker grille into the front cover, then fix the front cover to the main body with 4 M3 x 12 mm
   countersunk screws (they pass through the speaker's corner holes).
10. Put an M3 nut in the nut slot of the mount point, then fix the handlebar mount to the speaker unit with an M3 x 20 mm
    screws. Put an M3 nut in the slot of the handlebar mount.

### 7. Assemble the button pad

1. Press the four buttons into the button support and push a button cap onto each.
2. Pass the 5-core cable through the hole in the button pad body. Cut it so about 25 cm runs between the units.
3. Solder the shared GND core to one leg of every button, and each of the other cores to its own button (table above).
4. Put the support assembly into the pad body, put an M3 nut in the button mount, and close the pad with 2 M3 x 16 mm
   countersunk screws.

### 8. Load the sounds

1. Format the microSD card as FAT32 on a computer.
2. Name your four files `0001.mp3`, `0002.mp3`, `0003.mp3` and `0004.mp3` (WAV also works) and copy them to the card
   root one at a time, in that order. The DFPlayer plays files in the order they were copied, so copy them in order onto
   an empty card.
3. Use sound files you made yourself, or ones whose licence allows this use (royalty-free sound effect libraries).
4. Put the card into the DFPlayer.

### 9. First run

1. Charge the battery: plug a USB-C cable into the charger. Red means charging, blue means full.
2. Slide the switch on. Press each button: it should play its own sound.
3. Clamp the mounts around the handlebar and tighten their screws. Route the cable so it does not catch when you
   steer.

Turn the switch off before you plug a USB cable into the XIAO (for example to reprogram it), so the boost converter
and the computer do not both feed the 5 V line.

### Troubleshooting

- **Nothing plays, serial monitor shows "Unable to begin".** The card is missing or not FAT32, or the DFPlayer data
  wires are swapped: swap the wires on D6 and D7.
- **A button plays the wrong sound.** The DFPlayer uses copy order. Format the card and copy the files again one by one
  in order.
- **A button plays all the time.** Its wire touches GND, or you used two joined legs of the button. Use diagonal legs.
- **Sound is distorted or the XIAO resets on loud sounds.** Lower the volume in the sketch (for example 22) or charge the
  battery. Check the MT3608 still gives 5.0 V.
- **No charge light.** Check the LED polarity (long leg to the shared pad).
- **It does not switch off.** Check that one switch wire is on the middle pin and the other on an outer pin, and that
  the switch sits between charger OUT+ and MT3608 VIN+ with no other path between them.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-xiao-digital-bicycle-horn/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=xiao-digital-bicycle-horn)
- [Bill of Material (PDF)](docs/XIAO%20Digital%20Bicycle%20Horn%20with%204%20Custom%20Sounds%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/XIAO%20Digital%20Bicycle%20Horn%20with%204%20Custom%20Sounds%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 8 print files (STL) and the full STEP assembly, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`ENDSKG6LPVH1IJG, modified 2026-01-05`): the STL and STEP files in `files/`, the author's photos in `images/`, and the sketch from step 5 of the article saved as `code-from-step-05/digital-bicycle-horn.ino` (code unchanged, with a header comment naming its source and licence).
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: gokux, Digital Bicycle Horn With Customizable Sound - https://www.instructables.com/Digital-Bicycle-Horn-With-Customizable-Sound/ (Instructable `ENDSKG6LPVH1IJG, modified 2026-01-05`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, the sketch shown in the article and the photos were published by gokux under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: a new build guide (upload first, printing, boost converter setting, charger light rework, serial wiring that matches the sketch, assembly, sound files, first run and troubleshooting), a Bill of Material with current parts and the battery size the case takes, and the sketch from step 5 saved as a file. Print files and sketch unchanged.

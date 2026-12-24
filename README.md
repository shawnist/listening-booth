# Listening Booth

## The groove is the recording.

Press a virtual record from your LUNA session or an audio file. The cutter turns your mix into the shape of a vinyl groove. Drop the needle and the simulated stylus traces that groove as the platter spins. Its motion produces the sound you hear.

[![Watch the Listening Booth film (40 seconds)](listening-booth-film.jpg)](https://youtu.be/rzIOUROmGgA)

**Master for the cut.** Press your mix clean or choose a UAD mastering chain: Studio Tape, 1960s Tube, or 1970s Tape. Each chain shows the plug-ins it uses, such as the Ampex ATR-102, Pultec EQP-1A, and Fairchild 670, with controls for drive, EQ, and compression. Choose a 7″ single, 12″ LP, or 12″ maxi, then set the cut level and mono bass before you press.

![Press a record dialog showing the 1960s Tube chain with Ampex ATR-102, Pultec EQP-1A, and Fairchild 670 controls, record formats, cut level, and mono bass](listening-booth-press-dialog.png)

**Play it like a deck.** The console runs along the bottom of the window: Start, Stop, and Lift keys; 33, 45, and 78 rpm; 7″, 10″, and 12″ record sizes; pitch; and volume. You hear the deck's mechanism as well as the record, including the start lever, the speed change, and the needle drop. Switch between **Vinyl** and **Raw** at the same point in the song to compare the pressing with your original mix.

![Record playing with the console of transport keys, speed, size, pitch, Vinyl and Raw, output meter, and volume](listening-booth-vinyl-raw.png)

**Set up the record and the arm.** Open **Setup** to adjust record wear, off-centre, and warp. You can also choose the cartridge and its conical or elliptical stylus, and set tracking force, anti-skate, and cable load. Each setting changes how the stylus follows the groove and what you hear.

![Setup tray with record wear, off-centre, and warp, cartridge and stylus choice, and tracking, anti-skate, and cable load](listening-booth-setup.png)

**Look under the platter.** Choose the Seated, Top, or Stylus view. Turn on **X-ray** to watch the idler drive, cam, and tonearm linkages work as you operate the deck.

![X-ray view revealing the drive and linkages beneath the platter](listening-booth-x-ray.png)

![Stylus view of the tonearm and headshell over the record, with the illuminated strobe](listening-booth-stylus.png)

## Install

Download the `.lunaaddon` file from the latest [release](https://github.com/shawnist/listening-booth/releases/latest) and double-click
it; LUNA asks to add it. Open it from **Add Ons > Windows > Listening Booth**.

## Requirements

- LUNA 3.1.1 or later, on **macOS**.
- **Windows support is in beta.** If something fails there, please
  [report it](https://github.com/shawnist/listening-booth/issues) with the message on the record card.
- Imported WAV, MP3, AIFF, FLAC, and M4A files press clean. Use a LUNA session to apply the mastering presets.
- Studio Tape uses the factory Sweeten preset in Vibe Analog Machines Essentials from UAD Explore FREE.
- 1960s Tube and 1970s Tape both use Ampex ATR-102 and Pultec EQP-1A. 1960s Tube also uses Fairchild 670. These paid plug-ins are available in UAD Spark Studio. Install and authorize the plug-ins for the preset you want to use.

## What it does to your session

Rendering bounces the mix into the session's own folder, next to its `.luna` package. A mastered
cut also adds a temporary track named "Listening Booth cut", masters the mix on it,
bounces a second file and deletes the track; the imported audio stays in the session's audio pool
and the steps show in LUNA's undo history. Audio processing takes place on your Mac.

## Licences

Includes the [LUNA Builder SDK](https://github.com/uaudio-labs/luna-builder-sdk) (`addons/luna/vendor/LICENSE` and `NOTICE`) and [three.js](https://threejs.org) (MIT licence, `vendor/three/LICENSE`).

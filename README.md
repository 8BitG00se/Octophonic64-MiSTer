# Octophonic 64 for the MiSTer

A C64 core with eight SID chips, a sample chip and a 256 colour graphics chip, plus easy programs to make your own music, pictures and demos.

![The blue KERNAL screen](pictures/kernal.png)

The KERNAL on my own MiSTer. It is not in the download, because it is built on the C64's own ROM. The download starts with this screen:

![The start screen](pictures/start.png)

> **First release. Let me know if it works.**
> It has only been tested on my own MiSTer. If it works on yours, or if it doesn't, please tell me in [Issues](../../issues). Say what you did and what you saw, and send a photo if you can.

## Download

Get these from [Releases](../../releases/latest):

| File | What it is |
|---|---|
| `Octophonic64-261227.zip` | The core, the programs, four tunes and the instructions. **Start here.** |
| `Octophonic64-demos-261227.zip` | Nine demos: two you can fly or steer, and seven maths demos |
| `Octophonic64-JUMP-PACK-JACK-261229.zip` | JUMP PACK JACK, a playable first level demo |
| `Octophonic64-core-source-261227.zip` | The source code of the core. You don't need it to play. |

## Put it on your MiSTer

You need a MiSTer with an SDRAM board, and a keyboard or a controller.

1. Copy everything in the first zip to the top of your SD card. If you are asked about folders that are there already: yes, merge them.
2. On the MiSTer press F12, choose **Scripts**, then **Octophonic_64_install**. You do this once.
3. In the MiSTer menu choose **Octophonic 64**, then **0 - START HERE**.

For the demos and JUMP PACK JACK, copy their zips to the card the same way. You find them under **DEMOS** on the start screen.

To come back to the start screen from a demo, a game or a program, hold START on the controller, or RUN STOP (the Esc key), for two seconds. In a tune, RUN STOP goes back to the list of tunes.

The guide with pictures is `HOW TO USE IT.html` in the first zip.

## JUMP PACK JACK, a playable first level demo

![JUMP PACK JACK](pictures/jump-pack.png)

[Watch the video on YouTube](https://www.youtube.com/watch?v=YOl0lBtxZ8o) (the computer is playing)

This is not a full game yet, only the first level. You are Jack. Find the ore gun, dig out the ore, build a tractor dish at your rocket and pull down the ore you can't reach. The stalactites keep growing while you play. How to play is in the read me file in its zip.

## Is it all FPGA?

**Yes. The core is all FPGA. It is not a hybrid core.** The C64, the graphics chip, the eight SIDs and the sample chip all run in the FPGA. The MiSTer's ARM processor does not draw the graphics, make the sound or run the C64's programs.

There is also a small helper, a Python script that runs in the background on the MiSTer's Linux side. It is there because a C64 program cannot look through the folders on your SD card or work with PNG files by itself. The helper:

- lists your tunes, demos and games, and starts the one you choose
- gets new tunes ready for OCTOPLAY, once, before they play
- opens and saves your pictures, jams and code, and puts together the demos you make in DEMO MAKER
- joins your own C64 ROM files into the one file the core loads
- takes you back to the start screen when you hold START or RUN STOP

While a demo or a game runs, it only waits: for a request, for that held button, or for new files on the card.

If you don't want it, take the Octophonic 64 lines out of `linux/user-startup.sh` and restart. You can then load the core from the **Computer** menu and open files with F12, as with other cores. START HERE, the OCTOPLAY lists, and saving in PAINT, OCTOJAM and DEMO MAKER need the helper. (I have not tested running without it yet.)

## C64 games need your own C64 ROM

The programs, tunes and demos work straight away. C64 games, BASIC, and saving in SMD WEAVER and OCTOCODE need the C64's own ROM files, which are not in this download. Put yours in `games/C64/ROMS` on the SD card, once. The note in that folder says which files.

## What it looks like

| | |
|---|---|
| ![DISTOPIA](pictures/distopia.png) DISTOPIA | ![THE DEEP](pictures/the-deep.png) THE DEEP |
| ![EVERYTHING AT ONCE](pictures/everything-at-once.png) EVERYTHING AT ONCE | ![OCTOPLAY](pictures/octoplay.png) OCTOPLAY |
| ![PAINT](pictures/paint.png) PAINT | |

## Issues

Something doesn't work, looks wrong or sounds wrong? **[Report a problem](../../issues/new?template=1-problem.yml)**. One problem per report, please.

[See all reported problems](../../issues?q=is%3Aissue+label%3Abug)

Known so far:

- I have only tested it on my own MiSTer.
- A new tune you add can take about a minute to get ready the first time. After that it starts straight away.
- Some disk games may not start with quick loading. If one doesn't, press F7 on the game in the list: it loads slower, as a real C64 does.

## Suggestions

Want something new, or something made better? **[Suggest an idea](../../issues/new?template=2-idea.yml)**. If your idea is already there, give it a thumbs up.

[See all suggestions](../../issues?q=is%3Aissue+label%3Aenhancement)

**Requests for programs and demos are welcome.** Many of them can be made without touching the core. Some requests need a change to the core itself, and that can be a lot of work. The core is also almost full: it uses 93% of the FPGA's logic and 89% of its memory blocks. So something new may only fit if something else gets smaller or comes out, and some ideas may not be possible.

Suggested so far:

- An option for the usual multi-SID addresses ($D440, $DE00, $DF00 and so on), so that multi-SID tunes from HVSC play without the helper ([issue 1](../../issues/1))

These two lists are what I work from to fix and improve the core.

Please keep it clean and friendly: no bad language, and follow the [house rules](CODE_OF_CONDUCT.md).

## My setup

This is what the core is made and tested on. If yours behaves differently, compare it with this and tell me what is different in your report.

**MiSTer**

| | |
|---|---|
| Board | MiSTer Multisystem (DE10-Nano) with 128 MB SDRAM |
| MiSTer Linux | 260912 |
| `MiSTer.ini` | None. Everything is on the MiSTer's default settings. |
| Core options | As the installer sets them: PAL, original aspect ratio, normal scale, no scandoubler effect, eight SIDs, all 8580 |
| Outputs | HDMI to a TV, and VGA to a CRT through a VGA to 5 BNC cable |
| Controls | Keyrah V3, 8BitDo Arcade Stick, Xbox controller |

**Screens**

| | |
|---|---|
| Flat screen | Panasonic TH-65LFE8, 65 inch, 1080p at 60 Hz |
| CRT | JVC TM-H150CG, 14 inch, shadow mask |

The core runs at the C64's PAL speed, about 50 pictures a second. On a 60 Hz screen you may see a slight judder when things scroll.

**PC (for making the core, the programs and the demos)**

| | |
|---|---|
| Processor | Intel Core i7-8700K |
| Motherboard | Gigabyte Z370 AORUS Gaming 7 |
| Memory | 32 GB DDR4 |
| Graphics | NVIDIA GeForce RTX 5070 Ti |
| Drives | 1 TB and 500 GB SSD |
| System | Windows 11 Pro |
| Video capture | Elgato 4K S |
| Core built with | Quartus Prime Lite 17.0.2 |

## Thank you

This core is built on the MiSTer C64 core, which is based on FPGA64 by Peter Wendrich, with later work by Sorgelig (Alexey Melnikov) and many more people. All names and licences are in `CREDITS.txt`.

There is no Commodore code in this download. This is not made, supported or approved by Commodore or by the MiSTer project.

(c) 2026 Mong00se. The core's source code is under the GNU GPL; some parts have their own licences, listed in `CREDITS.txt`.

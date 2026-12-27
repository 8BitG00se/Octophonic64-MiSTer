# Octophonic 64 for the MiSTer

A C64 core with eight SID chips, a sample chip and a 256 colour graphics chip, plus easy programs to make your own music, pictures and demos.

![The start screen](pictures/start.png)

> **First release. Let me know if it works.**
> It has only been tested on my own MiSTer. If it works on yours, or if it doesn't, please tell me in [Issues](../../issues). Say what you did and what you saw, and send a photo if you can.

## Download

Get these from [Releases](../../releases/latest):

| File | What it is |
|---|---|
| `Octophonic64-261227.zip` | The core, the programs, four tunes and the instructions. **Start here.** |
| `Octophonic64-demos-261227.zip` | Nine demos: two you can fly or steer, and seven maths demos |
| `Octophonic64-core-source-261227.zip` | The source code of the core. You don't need it to play. |

## Put it on your MiSTer

You need a MiSTer with an SDRAM board, and a keyboard or a controller.

1. Copy everything in the first zip to the top of your SD card. If you are asked about folders that are there already: yes, merge them.
2. On the MiSTer press F12, choose **Scripts**, then **Octophonic_64_install**. You do this once.
3. In the MiSTer menu choose **Octophonic 64**, then **0 - START HERE**.

For the demos, copy the second zip to the card the same way.

To come back to the start screen from a demo, a game or a program, hold START on the controller, or RUN STOP (the Esc key), for two seconds. In a tune, RUN STOP goes back to the list of tunes.

The guide with pictures is `HOW TO USE IT.html` in the first zip.

## C64 games need your own C64 ROM

The programs, tunes and demos work straight away. C64 games, BASIC, and saving in SMD WEAVER and OCTOCODE need the C64's own ROM files, which are not in this download. Put yours in `games/C64/ROMS` on the SD card, once. The note in that folder says which files.

## What it looks like

| | |
|---|---|
| ![DISTOPIA](pictures/distopia.png) DISTOPIA | ![THE DEEP](pictures/the-deep.png) THE DEEP |
| ![EVERYTHING AT ONCE](pictures/everything-at-once.png) EVERYTHING AT ONCE | ![OCTOPLAY](pictures/octoplay.png) OCTOPLAY |
| ![PAINT](pictures/paint.png) PAINT | |

## Thank you

This core is built on the MiSTer C64 core, which is based on FPGA64 by Peter Wendrich, with later work by Sorgelig (Alexey Melnikov) and many more people. All names and licences are in `CREDITS.txt`.

There is no Commodore code in this download. This is not made, supported or approved by Commodore or by the MiSTer project.

(c) 2026 Mong00se. The core's source code is under the GNU GPL; some parts have their own licences, listed in `CREDITS.txt`.

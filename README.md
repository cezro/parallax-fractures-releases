# Parallax Fractures

![Title screen](pictures/title.jpg)

A 2.5D fighting game with short motions, free chains and air dashes. Corz, Daimon and Phantasma, three variations each, on
three stages, and a boss: Zero.

**[Download the latest version](https://github.com/cezro/parallax-fractures-releases/releases/latest)** for Windows 10 and 11
or Linux.

[![Teaser video](pictures/teaser.jpg)](https://github.com/cezro/parallax-fractures-releases/releases/download/v0.3.0/Parallax-Fractures-Zero-teaser.mp4)

**[Teaser video](https://github.com/cezro/parallax-fractures-releases/releases/download/v0.3.0/Parallax-Fractures-Zero-teaser.mp4)**: 45 seconds of game footage with sound (MP4, 156 MB, downloads when clicked). Contains flashing lights.

This is an early playtest version, now 0.3.0. Balance, hit boxes and animation are still changing. If something feels wrong or breaks,
please [write it down here](https://github.com/cezro/parallax-fractures-releases/issues): who you played, what you
pressed and what happened.

| | |
|---|---|
| ![The fight against Zero](pictures/zero.jpg) | ![Zero cuts the picture in two](pictures/last_stand.jpg) |
| ![Overseer cuts Phantom](pictures/corz.jpg) | ![Recreator cuts Eliminator](pictures/daimon.jpg) |
| ![Urban Legend kicks Recreator](pictures/phantasma.jpg) | ![A lesson of the tutorial](pictures/tutorial.jpg) |

![All nine variations, and Zero on the right](pictures/fighters.jpg)

## Start

Unpack the whole download first and keep the `assets` folder next to the game.

- **Windows:** open `ParallaxFractures.exe`. The game is not signed, so Windows may ask first: "More info", then "Run anyway".
- **Linux:** run `./ParallaxFractures`. It needs a Vulkan driver and glibc 2.28 or newer.

## What it needs

| | Minimum, 1280x720 at 60 | Recommended, 1920x1080 at 60 |
|---|---|---|
| System | Windows 10 or 11 (64 bit), or 64-bit Linux with glibc 2.28 | the same |
| Processor | Core i5-3470 or Ryzen 3 1200 | Core i5-6500 or Ryzen 5 1600 |
| Memory | 8 GB | 8 GB |
| Graphics card | GeForce GTX 750 Ti or Radeon RX 560 | GeForce GTX 1650, GTX 1060 or Radeon RX 580 |

Measured on two computers under Linux and worked out from those for the other cards.

## Play

New here? The **Tutorial** on the main menu teaches everything in short lessons, with a chapter for each fighter.

| Action | Player 1 | Player 2 | Pad |
|---|---|---|---|
| Move, crouch, jump | `W` `A` `S` `D` | Arrows | Cross or left stick |
| A, light | `J` | `Num 1` | X |
| B, medium | `K` | `Num 2` | Y |
| C, heavy | `L` | `Num 3` | B |
| D, character button | `;` | `Num 0` | A |
| Throw (A+D) | `U` | `Num 4` | LB |
| Repel (A+B) | `I` | `Num 5` | RB |
| Break, Burst (A+B+C) | `O` | `Num 6` | RT |
| All four (A+B+C+D) | `P` | `Num +` | LT |
| Taunt | `T` | `Num .` | View |
| Pause | `Esc` | `Num Enter` | Menu |

Hold back to block, down-back to block low. Tap forward twice to run, back twice to dash away. Any attack that touches goes on
into another A, B or C, then into a special, then into a super. Every key can be changed under Controls, and all moves are in
the game under Move list and in `Moves.md`. In Training, `F10` switches a fighter's install on.

**Boss** on the main menu is the fight against Zero, whom only the computer plays. While the red ring stands around him strikes
glance off: throw him, or wait until it is gone. When little is left of him he gets ready to cut everything in two, the
screen included. You have three seconds to run up and stop him.

## Credits

Stages, effects and sounds are built from packs on itch.io. All authors and licences are in `CREDITS.md` and
`assets/licenses` in the download.

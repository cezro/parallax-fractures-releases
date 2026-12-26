# Parallax Fractures

![Title screen](pictures/title.jpg)

A 2.5D fighting game with short motions, free chains and air dashes. Corz, Daimon and Phantasma, three variations each, on
three stages.

**[Download the latest version](https://github.com/cezro/parallax-fractures-releases/releases/latest)** for Windows 10 and 11
or Linux.

[![Teaser video](pictures/teaser.jpg)](https://github.com/cezro/parallax-fractures-releases/releases/download/v0.1.0/Parallax-Fractures-teaser.mp4)

**[Teaser video](https://github.com/cezro/parallax-fractures-releases/releases/download/v0.1.0/Parallax-Fractures-teaser.mp4)**: 66 seconds of game footage with sound (MP4, 225 MB, downloads when clicked). Contains flashing lights.

This is a first playtest version. Balance, hit boxes and animation are still changing. If something feels wrong or breaks,
please [write it down here](https://github.com/cezro/parallax-fractures-releases/issues): who you played, what you
pressed and what happened.

| | |
|---|---|
| ![Overseer cuts Phantom](pictures/corz.jpg) | ![Puppeteer strikes Overseer](pictures/daimon.jpg) |
| ![Urban Legend kicks Recreator](pictures/phantasma.jpg) | ![Choosing a fighter](pictures/select.jpg) |

## Start

Unpack the whole download first and keep the `assets` folder next to the game.

- **Windows:** open `ParallaxFractures.exe`. The game is not signed, so Windows may ask first: "More info", then "Run anyway".
- **Linux:** run `./ParallaxFractures`. It needs a Vulkan driver and glibc 2.28 or newer.

## Play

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

## Credits

Stages, effects and sounds are built from packs on itch.io. All authors and licences are in `CREDITS.md` and
`assets/licenses` in the download.

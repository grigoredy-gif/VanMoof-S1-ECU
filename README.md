# ECU S1: a new main controller for the VanMoof S1

I'm Edy Grigore, an Electrical Engineering student at the University of Twente
and a freelance electrical engineer for Segreto E-Bikes NL, a two-person e-bike
start-up. This is my second VanMoof board. The first one, [ECU
S2](https://github.com/grigoredy-gif/VanMoof-S2-ECU), brought a VanMoof S2 back
to life. This one does the same job for the older S1: a new main controller for
the bike's original display, lights, buttons and lock, working with a standard
e-bike motor controller.

| The board as it arrived | Next to the ECU S2 |
|---|---|
| <img src="images/board-in-hand.jpg" width="380" alt="An assembled ECU S1 board held in a hand, parts side up"> | <img src="images/s1-next-to-s2.jpg" width="380" alt="The ECU S1 board on the left and the ECU S2 board on the right, on a wooden table"> |

*Left: one of the first boards, with the factory's break-off strips still on its
sides. Right: the S1 board (left) next to the S2 board (right). The S1 boards are
here, and they work on the bench.*

> **This repository is a showcase, not an open-source project.** It shows what
> I designed, how I worked and what I learned. The schematic, the board and
> production files, the firmware and the details of the bike's interfaces
> belong to the Segreto E-Bikes NL project and stay private. All rights
> reserved, see [LICENSE](LICENSE). I'm happy to walk through the design in
> detail in an interview.

More detail: [making it fit](docs/making-it-fit.md) · [the design
choices](docs/design-choices.md) · [how warm it
gets](docs/heat-simulation.md) · [our own motor
controller](docs/motor-controller.md) · [pictures](#pictures)

**The VanMoof boards:** [ECU S2](https://github.com/grigoredy-gif/VanMoof-S2-ECU) (built, in the bike) ·
ECU S1 (this one: built, works on the bench) ·
[S1 BMS](https://github.com/grigoredy-gif/VanMoof-S1-BMS) (designed, not ordered) ·
[motor controller](docs/motor-controller.md) (in the design phase)

## Where the project stands (December 2026)

| Part | State |
|---|---|
| Original board | taken out, photographed, measured and understood well enough to replace |
| New board | 5 boards ordered at JLCPCB in December 2026 and assembled there. They are here, and they work on the bench |
| Fit | a 3D-printed model with every part on it fits the original housing, with the bike's real wires |
| Heat | simulated for the bench, the closed box and a hot day ([heat simulation](docs/heat-simulation.md)); not measured yet |
| Not proven yet | the board in its closed box and in the bike. The figures on these pages are calculated, or measured on the S2 board where the circuit is the same |
| Next | the closed box with a thermometer in it, then the bike; updates will follow here |

## Why this board exists

VanMoof went bankrupt in 2023. When the electronics of one of its bikes fail,
there are no spare parts and no documentation. Segreto E-Bikes NL gives these
bikes a second life with a new battery, a standard motor controller and my board
in place of VanMoof's main board. (For the new battery I also designed a
[battery management board](https://github.com/grigoredy-gif/VanMoof-S1-BMS), and
decided not to order it.)

The S1 is an older bike than the S2, and almost nothing inside is the same. Its
main board sits in its own sealed plastic box. It carries a 2G modem with a SIM
card and a large lithium cell. The display has no microcontroller of its own and
touches the board through spring contacts. So the S2 board couldn't simply be
copied. What I could reuse was everything it had taught me.

| VanMoof's original, opened | My replacement, the same way up |
|---|---|
| ![VanMoof's original S1 main board in its housing, with a large lithium cell](images/original-parts-side.jpg) | ![The new board from the same side, 3D view](images/render-parts-side.jpg) |

*The same outline, the same screw points, the same plugs. The modem and the
lithium cell are gone, and the micro-USB socket from the old board moves over to
the new one.*

## What the board does

```mermaid
flowchart LR
    BAT["36 V battery"] --> PWR["Supplies"]
    USB["USB power bank"] -->|"when the battery is dead"| PWR
    PWR --> ECU["ESP32-S3"]
    BAT --> MC["Motor controller"]
    ECU -->|"on/off, commands"| MC
    MC -->|"speed, current, battery"| ECU
    MC --> MOT["Hub motor"]
    ECU <--> DSP["Original display,<br/>its button and light sensor"]
    ECU --> LAMP["Front lamp"]
    ECU --> REAR["Rear light"]
    BTN["Frame and boost buttons"] --> ECU
    ECU --> LSUP["The lock's own supply"]
    LSUP --> LOCK["Lock"]
    APP["Phone, Wi-Fi app"] <--> ECU
```

- **Keeps what the rider knows:** the display, the lights, the buttons and the
  lock are the bike's own.
- **Talks to a standard motor controller:** it switches the controller on and
  off, sends the assist level, and gets speed, current and battery level back.
- **Opens the lock with a dead battery:** designed so that a decent power bank on
  the USB socket is enough to run the board, the Wi-Fi and the lock.
- **Goes back in the original box,** on the original screws and plugs.

## Key numbers

| | |
|---|---|
| Board | 109 × 39 mm plus a small tab, 2 layers |
| Parts | 57, all placed by JLCPCB on one side; the first version had 86 |
| Time | ten days from opening the cartridge to finished production files |
| Printed test models | 2: the bare outline first, then the whole board with its parts |
| Netlist check | 0 differences between the intended circuit and the exported one |
| Placement check | all 57 parts right in the assembler's preview |
| Decision log | 33 entries, each with a date and a reason |

## How it went

| When (2026) | What happened |
|---|---|
| 4 December | Took the cartridge apart and followed every cable: what it carries, where it goes, and whether the new bike still needs it. |
| 5 December | Opened the main board's box. Measured the outline, the holes and the display contacts with a ruler and from photos, and drew a first model. |
| 7 December | Printed the outline as a 1.6 mm plate. It fits the housing, and the original micro-USB board stands in its slots ([how I measured it](docs/making-it-fit.md)). |
| 8 December | Went through every requirement again against my paper notes, before drawing a single part. |
| 10 December | First complete schematic and placement: 86 parts. |
| 11 December | Too many. Cut it to 57 without losing a function, routed it, had it checked independently and fixed three things. |
| 13 December | A second independent check found nothing that would stop it working. The printed model with all its parts fits in the housing. |
| 14 December | Checked the assembler's placement preview part by part: all right. The boards are ordered. |
| 24 December | While waiting for the boards: the first plans for [our own motor controller](docs/motor-controller.md), one for the S1 and the S2. |
| 26 and 27 December | Simulated how warm the board gets, on the bench and in its closed box ([the heat maps](docs/heat-simulation.md)). |
| By 29 December | The boards are here, and they work on the bench. |

The S2 took about seven weeks from the first teardown to an order. Most of the
difference is what the S2 left behind: proven circuits, scripts that draw the
board, and a list of mistakes I didn't need to make again.

## Engineering highlights

### A dead battery must not lock you out

With the lock closed, the electronics can't come out of the frame. If the
battery is then empty, the only way in is the USB socket. So I made it a hard
requirement: a power bank alone has to run the board, bring up the Wi-Fi and
fire the lock. That one sentence decided more of the circuit than anything else
on the board. [How it
works](docs/design-choices.md#a-dead-battery-must-not-lock-you-out)

### Measuring a board I didn't design

The new board has to land on the original's screws, plugs, socket opening and
spring contacts, and there is no drawing of any of them. I worked from a ruler,
photos and a printed plate. Along the way a photo fooled me by 20 %, because I
took the scale from something that was closer to the camera than the board. [The
full story](docs/making-it-fit.md)

### 86 parts, then 57

My first version had everything: spare readings, filters on every input, a
choice of jumpers. It was correct, and it was too much. I went through it part
by part with one question, "which requirement needs you?", and 29 parts had no
answer. [What went and what stayed](docs/design-choices.md#86-parts-then-57)

### Cooling a box without air

The original board ran warm in its sealed box. Copper can't remove heat from a
closed box, it can only spread it, so the heat has to stay small at the source
and away from the processor. [What the layout does about
it](docs/design-choices.md#heat-in-a-sealed-box)

To see how far that goes, the whole board went through a heat simulation: the real
copper, every part as a small heater, and then the box and the frame around it.
There is one hot spot, the supply of the front lamp, and the closed box alone adds
almost 20 °C with the lights on. These are simulations. The thermometer comes next.
[All the heat maps, and how far to trust them](docs/heat-simulation.md)

<img src="images/heat-maps.png" width="640" alt="Six simulated temperature maps of the ECU S1 board: on the bench, in the bike on a mild day and on a hot day, each with the lights off and on">

### The same wire colour, two meanings

One of the bike's cables is reused to reach the new motor controller. Both sides
use some of the same wire colours, but not for the same signals. Joining them
colour to colour looks perfectly tidy and is wrong. It showed up when I wrote
both sides into one table, and not as smoke in the bike. The rule on this
project is now: splice by a measured table, check again, and do the first
power-up from a current-limited supply.

## Next: our own motor controller

Both of my boards work with a standard motor controller that we buy. The next step
is our own: one board that fits the S1 and the S2. It is still in the design phase
and nothing has been built, but there is a first rough layout, and a first rough
heat simulation of it.

| The first layout | The same view in simulated temperatures |
|---|---|
| <img src="images/motor-controller-top.jpg" width="380" alt="3D view of the motor controller concept"> | <img src="images/motor-controller-heat-3d.jpg" width="380" alt="The same 3D view, coloured by simulated temperature"> |

[The story so far](docs/motor-controller.md)

## How I work

- **Requirements first.** The specification was finished, measured and checked
  before the first part was placed. It records what is measured, what is
  assumed and what is not known, with a fallback for every unknown.
- **The board is generated by code.** Python scripts on KiCad 10's own API write
  the schematic, the placement and the power routing; Freerouting does the small
  signals. The S2's scripts carried over, which is a large part of why this board
  took days.
- **Print before you pay.** Plastic is cheaper than a wrong board. I printed the
  outline before the design started and the complete board before the order.
- **Independent checks.** Two rounds looked at the circuit, the layout and the
  production files. The first one found a converter whose ground pin reached the
  rest of the ground through a single via. It might have worked; now it
  has a proper path.
- **A way out on the board.** The data link to the motor controller has swap
  jumpers again, because they saved the S2 board.
- **Calculated is not measured.** Every number says which one it is. Now that the
  boards are here, the calculations turn into measurements, or into lessons.

## What I learned

- **A second board is where good habits pay off.** The decision log and the
  scripts cost time on the S2. On the S1 they gave it all back.
- **Take a photo's scale from the surface you are measuring,** never from
  something in front of it.
- **Removing a part is a design decision too.** It deserves the same reasoning as
  adding one, and it is harder to do to your own work.
- **One clear requirement beats ten features.** "It must open on USB alone"
  settled the supplies, the capacitors and the choice of converter.
- **Reuse what already fits.** Moving the original sealed micro-USB board over
  solved the seal, the alignment and the opening in the cover at once.
- **In a closed box, the way out for the heat counts as much as the electronics.**
  The heat simulations say so for all three boards: the S1, the S2 and the motor
  controller.

## Pictures

| The other side, where the display touches the board | The same side, as I designed it |
|---|---|
| <img src="images/board-display-side.jpg" width="380" alt="The display side of an assembled ECU S1 board, held in a hand"> | <img src="images/render-top.jpg" width="380" alt="3D view of the display side"> |

*Left: the real board. Right: the 3D view from before the order. The silkscreen
again has a few words of its own.*

| 3D view of the parts side | The processor end |
|---|---|
| ![3D view of the ECU S1 board, parts side up](images/render-angle.jpg) | ![3D view from the processor end](images/render-esp32-end.jpg) |

*3D views from KiCad. Pin and test-pad names are left off on purpose. The five
plug sockets are simple look-alikes, and the micro-USB board that goes into the
two slots is not drawn.*

| The original: a 2G modem and a SIM card | The printed plate with the original micro-USB board |
|---|---|
| ![The other side of VanMoof's original board, with a modem and SIM card holder](images/original-modem.jpg) | ![A black 3D-printed plate with the micro-USB board standing in its slots](images/fit-plate.jpg) |

*Serial numbers and contact names are covered in the photos.*

## Tools and skills

- **Design:** KiCad 10 driven by Python scripts (pcbnew API), Freerouting,
  3D-printed fit models.
- **Measuring:** ruler, multimeter, continuity tester, and photos measured in
  Python.
- **Simulation:** heat maps of the whole board in Python (NumPy, SciPy), checked
  against cases with a known answer.
- **Production:** JLCPCB assembly; production files and the assembler's
  placement checked part by part.
- **Skills:** reverse engineering, requirements writing, power electronics at
  36 V, mixed-signal PCB design, design for assembly, mechanical fit.

## Credits

- Built for and with Segreto E-Bikes NL. Julius Faber's name is on the board next
  to mine.
- VanMoof is a trademark of its owner. This is an independent project, not made,
  endorsed or supported by VanMoof, and the board says so on its silkscreen. No
  VanMoof code is used.

## License

Copyright © 2026 Edy Grigore. All rights reserved. See [LICENSE](LICENSE).

Edy Grigore

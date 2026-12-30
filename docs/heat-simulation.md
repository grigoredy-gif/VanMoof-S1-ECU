# How warm does it get? A heat simulation of the S1 board

[Back to the overview](../README.md)

> **These are simulations. No temperature on this page has been measured yet.**
> The box, the frame and the front lamp are estimates, so read every number as
> "about".

The S1 board works in a sealed plastic box inside the frame. No air moves through
it, there is no metal to lean on, and the original board ran warm in there. Before
the new one goes in, I wanted to know two things: which part gets warm first, and
how much of that comes from the box.

## The heat maps

![Six simulated temperature maps of the ECU S1 board: on the bench, in the bike on a mild day and in the bike on a hot day, each with the lights off and on](../images/heat-maps.png)

*The parts side of the board. Light is cool, dark is hot, and a colour means the
same temperature in every map.*

- **There is one hot spot, and only with the lights on:** the supply of the front
  lamp. With the lights off, no part gets above 50 °C on the bench.
- **The box counts.** With the lights on, the same board doing the same work ends
  up 18 to 19 °C warmer in the closed box than on the bench.
- **A hot day adds another 23 to 24 °C.** That is the sun on the frame, which
  stands at 50 °C before the board adds anything.
- **The processor is in the right place.** It sits at the far end, away from the
  lamp supply, and stays about 20 °C cooler.

## A short test isn't enough

![Simulated warm-up of the ECU S1 board on a hot day with the lights on: after 1, 5, 10, 20 and 40 minutes, and the final state](../images/heat-warm-up.png)

On the bench the board reaches its final temperature in about ten minutes. In the
bike the box and the frame have to warm up too, and that takes much longer. On a
hot day with the lights on, the lamp supply is at 88 °C after five minutes and at
106 °C after forty.

That was worth knowing before the first test in the closed box: five minutes would
have proved nothing.

## How the simulation works

It is a Python program made for these boards.

- **It uses the real board.** The copper of both layers comes straight from the
  KiCad files, in squares of 0.25 mm, with every plated hole.
- **Every part is a small heater.** How much heat it gives off follows from its
  data sheet, the circuit, and what the firmware is doing at that moment.
- **The air stands still.** Both sides of the board lose heat to still air and by
  radiation. In the bike, the box and the frame come around it.

## How far to trust it

The program had to earn that first:

- 26 test cases with a known answer, all passed.
- The heat that goes in comes out again, to within 0.002 %.
- A grid twice as fine gives the same temperatures to within 0.4 °C.
- A second, simpler model, written separately, agrees to within about 5 °C at the
  hottest parts.
- A review of the program found a real mistake: narrow gaps in the copper let 4.6
  times too much heat through. It was repaired, and everything was run again.

The larger doubt is in what goes into it. Nobody has measured how much the S1's
front lamp draws, or how well the box passes its heat on to the frame. So the real
temperatures can end up well below or well above these maps, and the lamp is the
first thing to measure.

## What it changes

- **On a next version of the board:** a more efficient supply for the lamp. On a
  hot day that would make the hot spot about 17 °C cooler.
- **In the box:** a better path for the heat to the frame. For the processor that
  is worth about as much as new electronics.
- **In the firmware:** the Wi-Fi off while riding would keep the processor about
  9 °C cooler.
- **On the bench:** thermometers on the lamp supply and the processor, the box
  closed, the lights on, for at least forty minutes. I'll put the readings here,
  next to the maps.

The S2 board went through the same simulation: [its heat
maps](https://github.com/grigoredy-gif/VanMoof-S2-ECU/blob/main/docs/heat-simulation.md).

[Back to the overview](../README.md)

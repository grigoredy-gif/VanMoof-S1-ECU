# The design choices

[Back to the overview](../README.md)

The circuit started from my [ECU
S2](https://github.com/grigoredy-gif/VanMoof-S2-ECU), which works in a bike.
These are the places where the S1 needed its own answer. The first boards work on
the bench, but the figures on this page are still the calculated ones, unless I
say otherwise.

## A dead battery must not lock you out

**The problem.** The electronics sit inside the frame, and with the lock closed
they can't come out. If the main battery is empty at that moment, the bike is
stuck. VanMoof's original board had its own lithium cell inside.

**Why I didn't copy that.** A cell needs a charger, a holder and space, and it
ages in a warm, closed box whether you use it or not. The bike already has a USB
socket you can reach from outside, and a power bank is easy to borrow.

**What it takes.** A power bank sounds like plenty, until you follow the
voltage. Some is lost in the cable, some in the diode that keeps USB and the
battery supply apart, and the lock pulls its current exactly when the Wi-Fi is
also talking. Three choices came out of that:

- **The lock has its own small supply.** It is off until the moment it is needed,
  and a resistor holds it off while the processor starts. The lock's pulse can't
  pull down the processor's supply.
- **The processor gets a switching converter** instead of the linear regulator
  the S2 uses. A linear regulator would give up just when the cable sags.
- **One large capacitor** carries the first instant of the pulse.

With a poor cable, the calculation still leaves about 0.2 V to spare. That isn't
much, so it is one of the first things to measure. Below that point it should
fail gently: the lock gets a little less voltage while the processor keeps
running.

Power alone opens nothing. The phone app still has to send the command, the same
as with a full battery.

## 86 parts, then 57

The first complete version had 86 parts. Every one had a reason, and the circuit
passed its checks. But I had been here before: the first S2 design was a
four-layer board with about 200 parts that was never built, and the one that
works in the bike has about 40.

So I went through the S1 part by part, with the working S2 next to it, and asked
which requirement each part served. 29 parts went, such as:

| Removed | Why it could go |
|---|---|
| Battery-voltage reading | the motor controller already reports the battery level |
| Filters on the button inputs | the S2's buttons work without them |
| Doubled resistors and capacitors | one is enough for what they do here |
| Jumpers for options I'd never use | the circuit works without choosing |

The first row stung a little. After the S2 I wrote "next time: a battery-voltage
sense". I put it in, and then had to admit that the bike doesn't need it.

Some parts stayed precisely because the S2 had taught me why they matter: the
swap jumpers on the motor-controller link, the resistor that holds the lock's
supply off, and coils rated for the full battery voltage.

## Heat in a sealed box

The S1 board sits in a closed plastic box with no metal to lean on, and the
original ran warm in there. The layout can't remove heat, so it does three other
things:

- **It spreads it.** The two converters that run from the battery each stand on
  20 small vias that carry their heat to a copper area on the other side. No
  trace crosses that area, so it stays in one piece.
- **It keeps its distance.** The processor is at the far end of the board, away
  from both.
- **It switches things off.** The lamp's converter only runs with the lamp on,
  and the firmware can put the Wi-Fi and the processor to sleep when the bike is
  parked.

A [heat simulation](heat-simulation.md) of the whole board shows where the heat
goes. How warm it really gets depends on how much the front lamp draws, and nobody
has measured that yet. It's still on the list.

## The test list

1. A current-limited supply, nothing plugged in: do the supplies come up, and
   does anything get warm?
2. USB alone: processor, Wi-Fi, then the lock with a good cable and with a bad
   one.
3. The motor-controller link, with the test method that found the swapped lines
   on the S2.
4. The display, then the lights and the buttons.
5. The closed box with the lamp on, for as long as a real ride. By the simulation
   that means at least forty minutes, because the box warms up slowly.
6. The bike.

The boards work on the bench. The closed box and the bike come next. I'll add the
results here, including the ones that prove me wrong.

[Back to the overview](../README.md)

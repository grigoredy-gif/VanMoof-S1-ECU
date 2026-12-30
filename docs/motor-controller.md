# Next: our own motor controller

[Back to the overview](../README.md)

> **This board is still being designed.** Nothing has been built, ordered or
> measured. The pictures are 3D views of a first, rough layout, and every
> temperature is simulated. As with the other boards, the design files and the
> technical details stay with Segreto E-Bikes NL.

![3D view of the motor controller concept: a long, narrow board with five large capacitors, three plug sockets and five thick wires](../images/motor-controller-top.jpg)

*The first rough layout, made on 29 December 2026: one board for both bikes. The
parts are simple look-alikes, no copper tracks are drawn yet, and the plugs can
still change.*

## Why

My two ECU boards run the display, the lights, the buttons and the lock. The motor
itself is driven by a standard controller that we buy. Since 24 December 2026 we
are designing our own to take its place, with four wishes:

- **One board for both bikes.** It has to fit the S1 and the S2, so the tighter of
  the two spaces sets its size.
- **It fails towards "off".** Whatever breaks, the motor must stop helping and the
  bike must stay a bicycle. The most important stops work without any firmware.
- **It stays cool without a fan.** It lives in a closed tube, so its heat has to
  leave through the bike's own metal.
- **It listens to our own boards.** The ECU and the motor controller become one
  system, with settings we can change ourselves.

## Three ways to build it

Before drawing anything, three versions were compared on paper:

| Version | In favour | Against |
|---|---|---|
| Standard power transistors, pressed onto the bike's own metal | simple, proven, all other parts on one side | makes the most heat of the three |
| Power transistors soldered flat onto the board | a little less heat | the board has to carry the heat away; parts on both sides |
| GaN transistors, a newer and faster kind | less than half the heat of the first version when cruising | still needs metal against it in a closed tube, and more protection around every chip |

GaN looked best on paper. But even the most efficient version couldn't do without
the metal, and for a first board of our own, simple wins. We chose the first one
on 29 December.

## The underside, where the heat leaves

![3D view of the underside: six power transistors lie flat between the board and a long metal bar](../images/motor-controller-underside.jpg)

*The underside. Six power transistors lie flat against a metal bar, which passes
their heat on to the frame. This is how it sits in the S1; the empty row of holes
is for the S2.*

## The first heat simulation

Heat decides how much a motor controller can do, so the first rough layout went
straight into a simulation: the board, the transistors, the metal of each bike,
the screws, the frame and the air outside.

![The same 3D view, coloured by simulated temperature](../images/motor-controller-heat-3d.jpg)

*The view from the top of this page, coloured by temperature, on a long, steep
climb.*

![Six simulated temperature maps of the motor controller: in the S1 and in the S2, cruising on the flat, on a light climb and on a long, steep climb](../images/motor-controller-heat-maps.png)

*The same board in both bikes, with a full battery. A colour means the same
temperature in every map.*

- **The power transistors are not the problem.** They lie on the bike's metal and
  stay the coolest of the three. The warmest part is the small chip that switches
  them.
- **The board itself is the limit.** It makes heat in its own copper and has
  little more than still air to lose it to.
- **Screws matter.** How well the metal touches the frame makes more difference
  than any change on the board.
- **It has to look after itself.** On a long, steep climb the controller eases the
  motor off by itself when the board gets warm. The bottom row shows where that
  settles.

How far to trust it? The program passes its 58 checks, and those checks caught all
18 mistakes that were planted in it on purpose. A second model, built in a
different way, shows the same pattern: within about 3 °C at an easy pace, and up to
about 10 °C warmer when the board works hard. The metal and its screws are
assumptions until somebody measures them in the bikes.

## What comes next

1. Measure both bikes: the plugs, and how well the metal passes heat to the frame.
2. The schematic.
3. The motor control on development boards, with the real motor, before anything
   is ordered.
4. The layout with real copper, and then the heat simulation once more.

[Back to the overview](../README.md)

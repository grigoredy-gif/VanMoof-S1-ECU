# Making it fit: measuring a board I didn't design

[Back to the overview](../README.md)

A replacement board has no freedom. The screws, the plugs, the USB opening and
the display's spring contacts are where VanMoof put them, and there is no
drawing. Before I could design anything, I had to find out what shape the empty
space was.

## 1. What was in the box

![VanMoof's original main board, opened, with the sealed micro-USB board standing upright](../images/original-opened.jpg)

The S1's main board sits in a sealed plastic box inside the cartridge. Opening
it was a small surprise: one side is dominated by a large lithium cell, and the
other carries a 2G modem and a SIM card. This bike could phone home.

The new board needs neither. Taking them out freed the room for a Wi-Fi module
and everything else.

One thing was too good to throw away: the little upright board with the sealed
micro-USB socket. It already fits the opening in the cover and it already has
its seal. So the new board has slots for it, and it moves over from the old
board.

## 2. Ruler, photos and some geometry

![The display contacts of the original board next to a ruler](../images/measuring.jpg)

*The round gold pads are where the display's spring contacts press. Their names
are removed from this photo.*

The outline was the easy part: a ruler, and a second reading wherever two
numbers didn't agree. The display contacts were harder. They are small round
pads around a hole, and the springs in the housing decide where they have to be.

I took a straight-on photo, used the known width of the board as the scale, and
looked for the simplest pattern that explained all the pads. They turned out to
lie on two circles around the centre of the hole. A second photo with a ruler
next to the board gave the same circles to within about 1 %.

## 3. The photo that lied by 20 %

For the plug sockets I tried the same trick and got it wrong. I took the scale
from the lithium cell, because its size is a standard. But the cell is thick,
and its top sits almost two centimetres closer to the camera than the board. In
a close-up that makes everything on the board come out about 20 % off, which was
enough to point at the wrong family of sockets.

A ruler on the real part settled it. The rule I kept: in a close-up, take the
scale only from something that lies in the same plane as what you are measuring.

## 4. A plate before a board

![The 3D-printed plate with the original micro-USB board in its slots](../images/fit-plate.jpg)

Before designing the circuit I printed the outline as a plate of the same
thickness as a real circuit board, with its holes, its slots and a small post on
every display contact. It went into the housing and fitted, and the original
micro-USB board stood in its slots as it did in the old one.

With the housing closed, the socket sits right in its opening:

![The closed housing with the micro-USB socket in its opening](../images/fit-housing.jpg)

That plate cost almost nothing, and it turned a page of ruler readings into
something I could trust.

## 5. A mistake caught on paper

The slots in that plate are slightly wider than the micro-USB board needs, to
absorb the uncertainty of a ruler. Writing everything down for the design, I
noticed what that meant: one slot would cut a third of a millimetre into two of
the solder pads next to it.

The slots had just been proven, so they stayed. The pads moved. On paper that is
a small correction. On a finished board it would have been two bad solder
joints.

## 6. The whole board in plastic

The last test before production was a print of the complete board with every
part as a box at its real height. The tall capacitors only fit in the middle of
the housing, and the two largest coils come within a millimetre of the edge, so
this was the test that mattered. I put it in the housing with the bike's real
wires. Everything fits.

[Back to the overview](../README.md)

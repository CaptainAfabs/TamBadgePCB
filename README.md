# Queen's O Week Tam Badge

A through hole PCB shaped like a tam, with a ring of blinking LEDs. It has one chip, no programming, and runs from a CR2032 coin cell. The pom pom at the top is a key ring hole, so it hangs from a bag or keys.

![3D render](images/3d_front_angle.png)

## Why I built it

I made this for my FREC creative piece at Queen's. The brief was a small project that shows what I can do, so I built a badge shaped like a tam, the Queen's tradition most first years wear. The pom pom is a key ring hole so you can carry it around.

It also had to be cheap and buildable by a first year student: through hole parts only, one chip you do not need to program, and a coin cell.

## Build photos

![The finished badge](images/finished_badge.jpg)

The finished badge, powered from the coin cell.

![Parts laid out before the build](images/parts_laid_out.jpg)

The bare boards came back purple, as ordered.

![Bare board](images/bare_board.jpg)

## How it works

A 74HC4060 counter has its own oscillator, set to about 85 Hz by two resistors and a capacitor. Each counter output flips at half the speed of the one before it. Each LED sits on a different output through its own 330 ohm resistor, so eight LEDs blink at eight different speeds and the pattern takes a long time to repeat.

Blink speeds are calculated from the datasheet formula. The board has not been measured on a scope.

## Specs

| | |
|---|---|
| Board | 2 layer, about 96 x 78 mm, tam shaped outline, purple solder mask |
| Chip | 74HC4060 (CD74HC4060E, DIP 16 in a socket) |
| LEDs | 8 x 5 mm, red and yellow (a 3 V cell cannot light blue or white) |
| Resistors | 8 x 330 ohm, 1 x 47k, 1 x 100k |
| Capacitor | 1 x 100 nF, 5.08 mm lead spacing |
| Power | CR2032 in a Keystone 106 holder on the back, no switch |
| Cost | Under 15 CAD in parts, plus board fabrication |

## Files

* `hardware/`: KiCad 7 project (`.kicad_pcb`, `.kicad_sch`, `.kicad_pro`)
* `gerber/`: fabrication files, ready for JLCPCB (order with a purple solder mask and white silkscreen)
* `bom/`: parts lists (`BOM.csv`, `BOM_digikey.csv`)
* `images/`: renders, schematic and build photos

## Build notes

1. Solder in this order: resistors, socket, capacitor, LEDs, then the battery holder on the back.
2. LEDs: the flat side or short leg goes in the square pad.
3. The 47k and 100k resistors set the clock speed, so keep them in the right spots.
4. Check the polarity and solder the battery holder.
5. Insert the chip last, notch facing the left side of the board, then drop in the cell.

Tweak the speed by changing the capacitor (bigger is slower) or the 47k resistor.

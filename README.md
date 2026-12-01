# Tree spinner gears

A one-page simulator for the gear train of a motorised Christmas-tree turntable:

- the motor sits off-centre (177.5 mm from the centre on a 520 mm base)
- the output gear sits on a plate that rides on a microwave wheel ring (Ø210)
- an idler (spare gear between them) connects the motor gear to the output gear

Open `index.html` in any browser. No build step and no dependencies.

## What it does

- Draws the top view to scale, with involute gear teeth, and animates the mesh.
- Solves the idler position from the tooth counts. The idler must touch both gears, so its spot is fixed.
- Checks, live:
  - output speed is not slower than the motor
  - gear tips stay inside the base edge
  - the neck of the output stack clears the idler and motor gear (the stack is three parts: plate + neck, output gear, hex)
  - the idler post and motor hub stand outside the output plate
  - the motor gear and output gear don't touch
  - the hex collar clears the gears
  - ball transfer units clear every gear
  - tooth counts aren't low enough to undercut
  - height clearances survive the wheel ring wobbling up and down
- Reports these heights: gap at the rim, motor hub, hex, total output part and ball units.

Inputs are saved in the browser (localStorage), so they survive a reload.

## Default layout

| Part | Teeth | Pitch Ø (mm) |
| --- | --- | --- |
| Motor gear | 48 | 120 |
| Idler | 56 | 140 |
| Output gear | 48 | 120 |

Module 2.5 (tooth size), 20° pressure angle (tooth shape) and 1:1 overall. The idler post stands about 130 mm from the centre, roughly 47° off the motor line.

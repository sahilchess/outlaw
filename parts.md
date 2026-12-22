# parts from the blot

from the [blot assembly guide](https://github.com/hackclub/blot/blob/main/docs/assembly/ASSEMBLY.md) and its [bom](https://github.com/hackclub/blot/blob/main/docs/BOM.toml). "in a blot" is what one full kit comes with, not what i counted. mine will be short on some screws.

## used on the car

| part | in a blot | car needs | job |
|---|---|---|---|
| stepper motor, 42 x 42 x 38mm | 2 | 2 | one for each back wheel |
| stepper cable | 2 | 2 | motors to control board |
| servo and arm | 1 | 1 | steering |
| control board | 1 | 1 | runs both motors and the servo |
| power board | 1 | 1 | asks the power bank for 9v |
| a4988 motor driver | 2 | 2 | one per motor |
| pcb mount | 1 | 1 | holds the control board on a rail |
| aluminum extrusion, 20 x 20 x 250mm | 2 | 2 | left and right frame rails |
| m5x10 screw | 14 | ~14 | bolts brackets and plates to the rails |
| m5 t-nut | 14 | ~14 | slides in the rail, m5x10 screws into it |
| m3x10 screw | 8 | 8 | 4 per motor |
| flanged bearing, 5 x 16 x 5mm | 10 | 4 | 2 in each front wheel |
| m5x35 screw | 8 | 2 | front axles |
| m5x25 screw | 8 | 2 | steering pivots |
| m5 nut | 17 | ~6 | axles and pivots |
| 1mm spacer | 5 | 4 | stops the bearings rubbing |
| usb-c cable | 2 | 1 | power bank to power board |
| allen keys and 10mm wrench | 1 set | 1 set | building it |

## if i'm short

* **m5x10 and t-nuts** are the ones to count, since the car uses about as many as one blot has. 2 per joint is fine if i run out.
* **everything else** has plenty of spare in one kit
* any m5 or m3 screw of about the right length works. it doesn't have to be the blot one

## not used

| part | could be |
|---|---|
| xiao rp2040 | desk testing, then the brain of a handheld controller |
| carriage plate, 1/8 in aluminum | front bumper or skid plate |
| v-wheels | wheelie bar |
| rubber feet | bumpers |
| timing belt and pulleys | belt drive, if i ever want gearing |
| carriage, tool head, printed rail, belt clip, eccentric spacers | spares |
| usb-c charger | charging the power bank |

## the second blot

only spares for now. if it has two working motors, a control board and drivers, it could make the car four wheel drive later.

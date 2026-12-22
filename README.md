# outlaw: my rc car made from a blot

a small phone controlled rc car built out of parts from a [hack club blot](https://github.com/hackclub/blot/blob/main/docs/assembly/ASSEMBLY.md), a drawing machine kit

two stepper motors drive the back wheels, the servo steers the front, and the aluminum extrusions are the frame.

![top view](images/design.svg)

## do i need to design a pcb?

not to get it driving. the blot control board already runs two stepper motors and a servo, which is everything this car has. two things are missing:

| missing | why | fix without a pcb |
|---|---|---|
| radio | the blot's xiao rp2040 has no wifi or bluetooth | my esp32 devkit v1, with jumper wires into the xiao's socket |
| 5v on battery | the board only gets 5v from the xiao's usb cable | a small 9v to 5v regulator plugged into the spare header |

a custom pcb is version 2: one board with the regulator built in and room for lights and sensors. plan is [below](#version-2-my-own-pcb).

## what i already have

full list with what each part does is in [parts.md](parts.md). these are the ones the car can't run without, so check them first:

- [ ] 2 stepper motors and their cables
- [ ] control board
- [ ] power board (the small one with usb-c)
- [ ] 2 a4988 motor drivers (red boards)
- [ ] servo with its arm
- [ ] 2 aluminum extrusions, 250mm
- [ ] usb-c to usb-c cable
- [ ] esp32 devkit v1 (not from the blot)

one full set is enough. i have two blots, so the second only has to fill gaps.

## what to buy

prices checked december 2026, before shipping

| part | link | cost | why |
|---|---|---|---|
| male to female jumper wires, 20 | [adafruit 1954](https://www.adafruit.com/product/1954) | $1.95 | esp32 to the blot board. needs 9 |
| 5v 1a regulator | [pololu 2831](https://www.pololu.com/product/2831) | $13.95 | powers the esp32 and servo from the battery |
| 5mm wheel hubs, m3, pair | [pololu 1998](https://www.pololu.com/product/1998) | $11.49 | clamps the back wheels to the motor shafts |
| 4 m3x10 screws | any hardware shop | ~$1 | wheels to hubs. the blot's 8 all go on the motors |
| 1n5817 diode | any electronics shop | ~$1 | stops usb power flowing back into the regulator |
| usb-c power bank | any with **9v** pd output, 20w or more | ~$25 | the battery. skip if i already own one |
| **total** | | **~$55** | ~$30 if i own a power bank. filament not counted |

the power bank has to list 9v on its usb-c port. the motor drivers need at least 8v, so a 5v only one won't work.

## what to 3d print

- 2 motor brackets. this is the [blot leg](https://github.com/hackclub/blot/blob/main/hardware/mechanical/blot-v6/2x_Legs.stl) with the feet cut off. nothing on it can hang lower than the motor
- front plate that holds the servo
- 2 steering knuckles and the rod that joins them
- 4 wheels, 120mm. the back two bolt to the metal hubs, the front two have a 16mm pocket on each side for the bearings
- 4 tires in tpu, or strips of old bike inner tube. bare plastic just spins
- case. see [case](#case)
- deck for the power bank. the control board uses the blot's own pcb mount

## wheel size

![side view](images/side.svg)

the wheel has to be taller than whatever holds the motor, or the car sits on its belly.

* **blot leg as it is:** its feet reach 73mm below the motor shaft. wheels would have to be bigger than 146mm, so it can't be used uncut
* **feet cut off:** the lowest thing is the motor, 21mm below the shaft. a 120mm wheel leaves 39mm of clearance

this [parametric wheel and tire](https://www.printables.com/model/389463-parametric-wheel-with-tire) is a good start for the rims. print one and test it on a motor before making all four.

## case

* 30mm gap between each front wheel and anything next to it. a 120mm wheel swings in about 25mm when it steers
* nothing lower than the bottom of the motors
* holes for the power switch, the usb ports and air over the motor drivers
* room for the esp32 and its wires, about 52 x 28mm. measure mine first
* no metal near the esp32's antenna (the silver module's end with the zigzag line)

## wiring

![wiring](images/wiring.svg)

| from | to |
|---|---|
| power bank usb-c | power board usb-c |
| left motor | CN1 |
| right motor | CN2 |
| servo | 3 pin header, brown wire on the GND side |
| regulator VIN and GND | + and - pads of C1 (after the power switch, so the switch turns everything off) |
| regulator VOUT, through the diode | +5V on the spare 7 pin header (H4). stripe on the diode faces the header |
| regulator GND | GND on the same header |

take the xiao out of its socket. the esp32 connects to the empty socket with 9 jumper wires. before pulling it, mark which end its usb port is on. the holes, looking down with that end at the top:

| left side | right side |
|---|---|
| D0 | 5V |
| D1 | GND |
| D2 | 3V3 |
| D3 | D10 |
| D4 | D9 |
| D5 | D8 |
| D6 | D7 |

which wire goes where:

| xiao socket hole | esp32 pin | job |
|---|---|---|
| 5V | VIN | power for the esp32 |
| GND | GND | ground |
| 3V3 | 3V3 | power for the motor drivers' logic. they do nothing without it |
| D1 | gpio 25 | motors on or off (low is on) |
| D10 | gpio 26 | CN1 motor step |
| D9 | gpio 27 | CN1 motor direction |
| D8 | gpio 32 | CN2 motor step |
| D7 | gpio 33 | CN2 motor direction |
| D6 | gpio 13 | servo |

spare for lights and sensors: gpio 16, 17, 18, 19, 21, 22, 23. battery voltage: gpio 34.

## build order

1. **test the electronics on the desk.** use the blot as it is, with its own xiao and firmware. both motors and the servo should move.
2. **swap the xiao** for the esp32 and its 9 wires. drive the motors from a phone, with the esp32 still on usb.
3. **add the regulator** with the esp32's wires unplugged. measure about 5v on H4 before connecting it.
4. **build the frame.** extrusions, brackets, motors, deck.
5. **add the steering.** center the servo in code before screwing the arm on.
6. **drive it with the wheels off the ground,** then on the floor.

## don't break it

* never plug in or unplug a motor while the power is on. it can kill the driver
* switch the car's power off before plugging a usb cable into the esp32, so two 5v supplies never fight
* the car should stop by itself if the phone disconnects
* never put 5v on the 3V3 pin. check that wire twice, it kills the esp32
* glue or tape the jumper wires down before driving. they shake loose

## version 2: my own pcb

design this after version 1 drives, when i know what i actually want on it.

* same hole positions as the blot board, so it fits the same mount
* sockets for my esp32 and the a4988 boards, so nothing gets wasted and there are no loose wires
* 5v regulator and diode built in
* battery voltage on a free pin
* headers for headlights, brake lights and a distance sensor
* screw terminal for power, so it can use a different battery later

## status

planning. nothing is built or tested yet.

the petrol go kart this repo used to be is still in the git history.

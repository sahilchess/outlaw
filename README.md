# outlaw: my rc car made from a blot

a small phone controlled rc car built out of parts from a [hack club blot](https://github.com/hackclub/blot/blob/main/docs/assembly/ASSEMBLY.md), a drawing machine kit

two stepper motors drive the back wheels, the servo steers the front, and the aluminum extrusions are the frame.

![top view](images/design.svg)

## do i need to design a pcb?

not to get it driving. the blot control board already runs two stepper motors and a servo, which is everything this car has. two things are missing:

| missing | why | fix without a pcb |
|---|---|---|
| radio | the blot's xiao rp2040 has no wifi or bluetooth | swap in a xiao esp32s3. same shape, same pin positions |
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

one full set is enough. i have two blots, so the second only has to fill gaps.

## what to buy

prices checked december 2026, before shipping

| part | link | cost | why |
|---|---|---|---|
| xiao esp32s3, pre-soldered | [seeed](https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32S3-Pre-Soldered-p-6334.html) | $8.49 | the radio. get the pre-soldered one so it plugs straight in. comes with an antenna |
| 5v 1a regulator | [pololu 2831](https://www.pololu.com/product/2831) | $13.95 | powers the xiao and servo from the battery |
| 5mm wheel hubs, m3, pair | [pololu 1998](https://www.pololu.com/product/1998) | $11.49 | clamps the back wheels to the motor shafts |
| 90mm wheels, 2 pairs | [pololu 1435](https://www.pololu.com/product/1435) | $18.98 | or 3d print them and skip this. don't go smaller, see [wheel size](#wheel-size) |
| 4 m3x10 screws | any hardware shop | ~$1 | wheels to hubs. the blot's 8 all go on the motors |
| 1n5817 diode | any electronics shop | ~$1 | protects the xiao when usb is plugged in too |
| usb-c power bank | any with **9v** pd output, 20w or more | ~$25 | the battery. skip if i already own one |
| **total** | | **~$80** | ~$36 if i print the wheels and own a power bank |

the power bank has to list 9v on its usb-c port. the motor drivers need at least 8v, so a 5v only one won't work.

## what to 3d print

- 2 motor brackets. this is the [blot leg](https://github.com/hackclub/blot/blob/main/hardware/mechanical/blot-v6/2x_Legs.stl) with the feet cut off. nothing on it can hang lower than the motor
- front plate that holds the servo
- 2 steering knuckles and the rod that joins them
- 2 front wheel hubs that hold the bearings
- deck for the power bank. the control board uses the blot's own pcb mount

## wheel size

![side view](images/side.svg)

the wheel has to be taller than whatever holds the motor, or the car sits on its belly.

* **blot leg as it is:** its feet reach 73mm below the motor shaft. wheels would have to be bigger than 146mm, so it can't be used uncut
* **feet cut off:** the lowest thing is the motor, 21mm below the shaft. a 90mm wheel leaves 24mm of clearance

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

pins, taken from the blot firmware:

| xiao pin | job | on the esp32s3 |
|---|---|---|
| D1 | motors on or off (low is on) | gpio 2 |
| D10, D9 | CN1 motor step, direction | gpio 9, 8 |
| D8, D7 | CN2 motor step, direction | gpio 7, 44 |
| D6 | servo | gpio 43 |
| D0, D2, D3, D4, D5 | free, on H4 | gpio 1, 3, 4, 5, 6 |

## build order

1. **test the electronics on the desk.** use the blot as it is, with its own xiao and firmware. both motors and the servo should move.
2. **swap the xiao** for the esp32s3 and drive the motors from a phone, still on usb power.
3. **add the regulator** with the xiao unplugged. measure 5v on H4 before plugging the xiao back in.
4. **build the frame.** extrusions, brackets, motors, deck.
5. **add the steering.** center the servo in code before screwing the arm on.
6. **drive it with the wheels off the ground,** then on the floor.

## don't break it

* never plug in or unplug a motor while the power is on. it can kill the driver
* switch the car's power off before plugging a usb cable into the xiao, so two 5v supplies never fight
* the car should stop by itself if the phone disconnects
* the servo might twitch when it turns on, because its pin is also the esp32s3's boot message pin. keep fingers clear

## version 2: my own pcb

design this after version 1 drives, when i know what i actually want on it.

* same size (50 x 70mm) and hole positions as the blot board, so it fits the same mount
* sockets for the same xiao and a4988 boards, so nothing gets wasted
* 5v regulator and diode built in
* battery voltage on a free pin
* headers for headlights, brake lights and a distance sensor
* screw terminal for power, so it can use a different battery later

## status

planning. nothing is built or tested yet.

the petrol go kart this repo used to be is still in the git history.

# rc car research

numbers marked "estimate" are math, not measurements. test before trusting them.

## what the blot board can do

read from the [schematic and firmware](https://github.com/hackclub/blot/tree/main/hardware/motor-control-board)

* 2 a4988 stepper drivers, fixed at 1/16 microsteps, so 3200 steps per turn
* 1 servo header
* 5 free pins on a 7 pin header, next to 5v and ground
* 9v from the power board goes only to the motors. 5v comes only from the xiao's usb. that's why the car needs a regulator
* the power board asks for 9v at 1a, so about 9w for the whole car

## motors

* **the blot's steppers:** free, strong at low speed, easy to control exactly. heavy and slow.
* **geared dc motors:** faster and lighter, but need different drivers. a reason to do a pcb later.

steppers lose strength as they speed up, and 9v is low for them. about 3 turns per second is a sensible first target (estimate):

$$v = \pi \times 0.12 \times 3 \approx 1.1 \text{ m/s} \approx 2.5 \text{ mph}$$

that's walking pace. it's a crawler, not a racer.

at 3200 steps per turn that is 9600 steps per second for each motor, so use a library that makes steps in hardware, like [FastAccelStepper](https://github.com/gin66/FastAccelStepper).

always ramp the speed up. a stepper asked to jump to full speed just buzzes.

## steering

* **servo on the front wheels:** steers like a real car and uses the blot's servo. picked this.
* **tank steering:** run the back wheels at different speeds with a caster in front. fewer parts, so it's the backup if the front end fights me.

each back wheel has its own motor, so code has to slow the inside wheel in a turn. with wheelbase $L$, track width $W$ and steering angle $\delta$:

$$R = \frac{L}{\tan\delta} \qquad \frac{v_{out}}{v_{in}} = \frac{R + W/2}{R - W/2}$$

with $L = 245$ mm, $W = 135$ mm and $\delta = 25°$, the radius is about 525 mm and the outside wheel turns about 1.3 times faster.

## power

* **usb-c power bank:** the blot power board already talks to it, and it has its own protection. picked this.
* **3s lipo:** lighter and more punch, but needs a proper charger, a fuse and low voltage cutoff.
* **2s lipo:** 7.4v is under the drivers' 8v minimum, so no.

## radio

* **esp32 devkit v1:** i already have it. wifi and bluetooth, and a phone is the remote. too big for the xiao's socket, so it uses jumper wires. picked this.
* **xiao esp32s3:** $8.49 and plugs straight in. the fallback if the wires get annoying.
* **rc transmitter and receiver:** best feel and range, costs more.

## rough size

* about 365mm long. about 200mm wide at the front, 155mm at the back
* 120mm wheels put the axles 60mm up, which leaves 39mm below the motors. they are a third faster than 90mm ones but push 25% less. indoor floors and pavement only

check these in cad before printing anything

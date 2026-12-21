# go kart research

## drive
* **direct chain with centrifugal clutch:** clutch engages as revs rise. simple and cheap.
* **torque converter:** belt and pulleys that change ratio. better hill starts, costs more.
* **belt with idler clutch:** tightening the belt engages drive. quiet but it can slip.
* **manual gearbox:** motorcycle style gears. fast and complex.
* **electric:** motor and controller, often with no clutch.

## rear axle
* **live axle:** both wheels locked to one shaft. simple, but the tires scrub in turns.
* **one wheel drive:** turns easier, less grip.
* **differential:** wheels spin at different speeds. heavier and pricier.

## steering
* **direct linkage:** column arm pushes two tie rods. light and common.
* **rack and pinion:** precise, more parts.
* **chain or cable:** flexible layout but can develop slack.

with Ackermann geometry the inner wheel turns more than the outer:

$$\cot\delta_o - \cot\delta_i = \frac{W}{L}$$

## brakes
* **disc:** strongest and easy to service.
* **drum:** enclosed, can fade when hot.
* **band:** cheap and weak.

## frame and suspension
* **ladder frame:** two rails with crossmembers. easiest to weld.
* **tube cage:** adds rollover protection and weight.
* **no suspension:** frame flex and tires absorb bumps.
* **swing arm or wishbones:** better off road, much more work.

## simple design
ladder frame, live rear axle, centrifugal clutch, direct steering, one rear disc, no suspension

![top view](images/design.svg)

* wheelbase $L = 1.1$ m and track width $W = 0.8$ m
* 35° inner steering angle gives about 25° outer
* 12 tooth clutch and 60 tooth sprocket, a $5:1$ ratio
* 11 inch rear tires at 3600 rpm give about 24 mph

$$v = \frac{3600}{5} \times \pi \times 11 \times \frac{60}{63360} \approx 23.6 \text{ mph}$$

adjust dimensions to fit the driver before cutting steel

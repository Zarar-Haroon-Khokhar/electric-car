# Single-Seat Electric Car

A driveable electric car built from raw steel and salvaged parts: a welded frame, a rickshaw rear axle, a 1500 W motor and a 48 V battery pack.

<p align="center"><img src="images/finished-frame.jpg" width="55%" alt="The car's welded steel frame with seat, steering wheel and four wheels fitted"></p>

| Spec | Value |
|---|---|
| Top speed | 32 km/h |
| Runtime | About 1 hour |
| Motor | 1500 W, chain drive |
| Battery | 48 V (4 × 12 V car batteries in series) |
| Controls | Steering wheel, throttle pedal, forward/neutral/reverse switch |

**My role:** build lead for the chassis, powertrain and electrical system

## Power and control

```mermaid
flowchart LR
    B[4 × 12 V batteries<br/>48 V] --> K[Key ignition] --> C[Motor controller]
    T[Throttle pedal] --> C
    D[Direction switch] --> C
    C --> M[1500 W motor] --> X[Chain drive] --> W[Rear wheels]
```

- **Throttle:** the pedal is a potentiometer. The controller reads its voltage and switches battery power on and off quickly to set the motor speed.
- **Direction:** the switch reverses the motor's polarity. Neutral disconnects it, whatever the pedal is doing.
- **Drive:** a small sprocket on the motor turns a larger one on the axle, trading speed for the torque needed to pull away.
- **Steering:** fully mechanical, through a column and linkage.

### Why 48 V?

At rated power, the motor draws about **31 A** (1500 W ÷ 48 V). At 24 V it would draw twice that, and heat loss in the wiring rises with the square of the current. Starting from rest draws much more for a moment, so the main cables need to be thick and short, with a fuse near the battery.

## The build

| | |
|---|---|
| <img src="images/chassis.jpg" alt="Bare steel ladder frame after welding"><br>**1. Frame:** square steel tube, cut and welded in a metal workshop | <img src="images/rear-axle.jpg" alt="Rickshaw rear axle and wheels on the frame"><br>**2. Rear axle:** salvaged from a rickshaw |
| <img src="images/chain-drive.jpg" alt="Motor connected to the axle sprocket by a chain"><br>**3. Drivetrain:** motor, chain and axle laid out before mounting | <img src="images/battery-controller.jpg" alt="Car battery wired to a metal control box"><br>**4. Electrical:** testing with one of the four batteries |

## What I learned

Each part worked on its own. Making them work together was the real job: current paths, mounting points and chain alignment. A loose high-current connection or a misaligned sprocket shows up immediately in a moving vehicle.

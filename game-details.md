---
layout: default
title: Game Details
section: overview
help: Explore shared game mechanics and research.
---

# Game Details

This page explains mechanics shared across the game. Individual rival pages list the values that apply to each rival.

## Parts and drive torque

Some parts tables show a change to the **drive-torque coefficient**. The port's recovered engine calculation multiplies this value into the torque sent through the drivetrain, alongside the selected gear ratio and engine response. It is a coefficient change from the single-part stock baseline, not an increase in engine horsepower or a percentage increase in wheel torque. A differential changes this coefficient by multiplying the stock value by its part factor; the tables show the resulting change and label this field `0x308`. The drive calculation then multiplies the coefficient, gear ratio and engine response together and divides by a value based on the driven wheel diameter.

## Parts and turning response

Some parts also change a **yaw response coefficient**, labelled with its source offset `0x2E8`. The port's recovered calculations use this value when working out how the car rotates from tyre forces and collisions. The number shown is a coefficient change from the single-part stock baseline; it is not a percentage change in steering or grip. The same value is adjusted for automatically controlled actors, as described below. A body-weight change also scales the coefficient by the modified weight divided by the original weight.

## Parts and initial brake and grip inputs

Some suspension parts list front and rear brake and grip **inputs** in their additional attributes. These are changes to values used to calculate the initial braking and grip coefficients; they are not percentage changes to braking distance or cornering grip. The separate grip column shows the calculated coefficient change for the single-part stock baseline. For each of the four inputs, the game multiplies the input by a fixed scale and adds a fixed baseline to obtain the starting coefficient. The front and rear braking factors use a separate scale and baseline.

<details class="technical-details" markdown="1">
<summary>Show the calculation</summary>

Each of the four initial brake and grip coefficients is approximately **1.7 + 0.0298387073 × its input**. The two separate front and rear brake factors are approximately **0.375 + 0.0120967738 × their input**. The game uses these as inputs to its physics; other factors also affect the result.

</details>

## Car condition during a drive

A car's performance can change during a long outing. The game tracks a distance-related value for the active car and uses it to gradually reduce engine torque and the inputs used for braking and tyre grip. The effect depends on the car's configuration and is limited by the game's minimum and maximum values. It is not a direct percentage reduction in top speed, braking distance or cornering speed.

For a stock car, the recovered calculation caps the torque reduction at **9%**. Modified cars can have a different limit. The torque reduction reaches its cap when the internal distance counter reaches 30,000; the counter's real-world units have not yet been independently verified.

In the port, returning to the garage and starting another Quest outing creates a fresh driving state, so this condition starts again at zero. The car's purchased parts and settings remain fitted. The original game's fresh actor also starts with a zero counter, and its Quest startup creates a new player actor; the complete original garage-to-road transition has not yet been independently verified in a running original game. This evidence points to a reset for a new outing rather than permanent degradation.

<details class="technical-details" markdown="1">
<summary>Show technical details</summary>

For the supported US T40211N V1.002 release, the active actor's distance counter at `+0x6F4` feeds the condition update at `0x8C021A40`. On the ordinary path, the torque reduction rises proportionally to the counter until 30,000, then remains at the configured maximum. The engine stage at `0x8C01E3C0` multiplies its calculated torque by `1 - reduction`.

The four current braking and grip inputs are calculated from their configured base values minus a configured wear slope multiplied by the counter and divided by 10,000. Each is clamped to a minimum of approximately 1.7. Automatic-control flags can override the current coefficients with twice their configured bases, as described below. This does not imply that final braking force or cornering grip doubles.

For example, at a counter value of 15,000 a stock car has reached half of its 9% maximum torque reduction: calculated torque is multiplied by 0.955. Each brake and grip input is its base value minus its wear slope × counter ÷ 10,000, with a minimum of approximately 1.7. Component checks cover these calculations; the complete garage-return and second-outing sequence has not been separately measured in a player run.

</details>

## Shared multipliers

Rivals receive an automatic-control adjustment to the grip values used by the physics. The game doubles the configured front and rear grip coefficients for those actors; that does not mean their cornering speed or final tyre force simply doubles.

When an automatic rival is following another car, its target speed can also change according to their position and the rival’s priority. This is separate from engine power and from the multiplier used for CP rewards. The exact conditions and values are below.

## Automatic-control grip multiplier

Rivals and traffic use **twice their configured front and rear grip coefficients** while the game controls them automatically. The same adjustment can temporarily apply to the player’s car during automatic control, such as a rolling start. It is a shared rule, rather than a part fitted to a particular rival.

The game also adjusts related braking coefficients. These values feed into the physics calculation; they do not mean that a car’s cornering speed or final tyre force is always doubled. The game recalculates the adjustment from the configured values, so it does not keep doubling them every frame.

<details class="technical-details" markdown="1">
<summary>Show technical details</summary>

The source-recovered actor condition update sets all four current grip and brake-input coefficients to **2.00× their configured base values** when actor flags contain any of `0xE0` or `0x04`. A normal rival has category flag `0x20`, and traffic uses `0x40`. It also doubles the configured field at source offset `0x310`. The manual path can apply wear before the automatic override, so the comparison is to the configured base, not necessarily to a worn manual value.

This follows the actor update around `01D0AA` and condition calculation `021A40`; the project's original-data contact test checks configured grip and the automatic/manual transition.

</details>

## Traffic appearance cycles

In the US Dreamcast release (T40211N V1.002), each newly created traffic car starts at style 0. A successful relocation of that car advances its own style counter. When the counter reaches the end marker in that model’s style table, it wraps to 0. The [YXS10 taxi]({{ "/cars/132.html#rare-traffic-spoiler" | relative_url }}) has 99 style entries. Only entry 98 uses the rear spoiler.

Flycast debugger checks observed two newly created taxis at style 0. The in-memory replay snapshot copies the traffic task and can restore its counter during the same session. The recovered normal VMU game-save path has no identified traffic-counter field.

The port’s C1 Inner Free Run test followed a single taxi from style 0 through 98 and verified a primary-view draw command for the spoiler. The test establishes a natural spawn in the port. A GPU screenshot of the spoiler and a matched comparison of relocation frequency remain outstanding. [Source and verification notes](https://github.com/tofuman0/TXR2-Port/blob/b695bf6e/docs/build292-feedback.md#natural-taxi-observation-checkpoint)

## Battle CP rewards

The supported US game's result calculation combines a rival component, a remaining-SP component and a distance component, then applies the rival's reward-type multiplier. The rival component for a win changes with encounter history: the source uses a factor of 5 for a rival not previously encountered, 4 for one encountered but not yet defeated, and 2 after a previous defeat. Individual rival pages show the resulting rival component, including that rival's reward-type multiplier.

Remaining SP and distance can increase the final award, so the amounts listed on rival pages are not fixed total payouts. The source also has an optional 1.5× adjustment to the SP component. It rounds intermediate values, so rounding a combined percentage afterward can produce a different result. A loss or draw has no rival win component in the recovered calculation.

These rules are based on the port's source-recovered `090420` result calculation and its battle-award tests. Their reward-type multiplier affects CP, not the rival's car statistics. The port's optional traffic challenges use a separate custom award calculation.

## Rival speed and rubber-banding

The original automatic driver can adjust a non-player rival’s **target speed** while using its following curve. The adjustment uses the followed actor’s signed relation to the rival, multiplied by 0.3125, and the low four bits of the rival’s source priority. It requires a valid relation and does not run for the player or when the actor follows itself. The two comparisons are strict: at either boundary, this distance adjustment leaves the target unchanged.

| Source category | Scaled signed distance below | Target factor | Scaled signed distance above | Target factor |
| ---: | ---: | ---: | ---: | ---: |
| 0 | -20 | 1.20× | 20 | 0.90× |
| 1 | -20 | 1.20× | 25 | 0.90× |
| 2 | -20 | 1.20× | 30 | 0.90× |
| 3 | -20 | 1.20× | 35 | 0.90× |
| 4 | -20 | 1.20× | 40 | 0.90× |
| 5 | -20 | 1.20× | 45 | 0.90× |
| 6 | -20 | 1.25× | 50 | 0.90× |
| 7 | -20 | 1.25× | 55 | 0.90× |
| 8 | -20 | 1.25× | 60 | 0.90× |
| 9 | -20 | 1.25× | 65 | 0.90× |
| 10 | -20 | 1.25× | 70 | 0.90× |
| 11 | -20 | 1.30× | 75 | 0.90× |
| 12 | -20 | 1.30× | 80 | 0.90× |
| 13 | -20 | 1.30× | 85 | 0.90× |
| 14 | -20 | 1.35× | 90 | 0.90× |
| 15 | -20 | 1.35× | 95 | 0.90× |

The selected rival’s source flag 0x02 can apply an additional 0.90× target-speed factor when the runtime actor’s flag 0x04 is also set. This is applied in the following-curve branch and can combine with the distance factor. Individual rival pages show their category-specific values and whether their source flag enables the additional condition. These values change an AI speed target, not engine horsepower, and do not describe every AI speed rule.

The implementation follows the source-recovered `085EA0` relation adjustment and `084E38` flag-gated factor for US T40211N V1.002. The project has source-comparison and boundary tests; full gameplay effects depend on the active driving state.


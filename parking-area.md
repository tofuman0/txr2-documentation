---
layout: default
title: Parking Area
section: port
help: Explore the PA, challenges and shop.
---

# Parking Area

The Parking Area (PA) is a feature of the native port, not an original Dreamcast game mode. The details below describe the current development build; challenge balance and availability can change.

## Unlock and enter

In Quest, defeat every member of a team, including its leader. Once the requirement is met, the eligible Komatugawa exit shows a blue PA barrier instead of the ordinary exit barrier. Drive into it to enter. Until then the normal yellow barrier remains. PA Points (PA) are separate from CP and are shown at the top right; the wallet holds up to 99,999 PA.

## Meet visitors

Use Left and Right to move the camera between occupied parking bays. Select a car and press A to talk; A advances the dialogue and B closes it. Some visitors have a separate requirements page. Visitors you have defeated may offer challenges after their dialogue. The selection changes between outings; Tofuman remains the host. A defeated Wanderer who still needs a challenge win is prioritised for a visitor slot.

PA challenge progress and points are retained when starting a Keep Garage game.

Press B at the bays to open the PA menu. It provides access to the shop, return to the course or garage, and back to the bays. A challenge result can offer Retry or Return to PA. Challenge availability depends on rival, progress, area and car eligibility; do not expect every challenge from every visitor.

## Challenge types

Each eligible rival is offered up to three or four challenges, including a team or Endurance event where applicable; route and conditions appear in the details. A beaten challenge shows COMPLETE. Challenges do not award ordinary Quest CP or advance the rival's Quest defeat record.

| Challenge | Objective |
| --- | --- |
| Time | Win the SP battle within the displayed time. |
| Grip | Win with reduced grip. |
| Power | Win with reduced engine power. |
| Clean | Win without colliding with other vehicles. |
| SP | Win with at least the displayed percentage of SP remaining. |
| Underdog | Win with a lower effective power-to-weight ratio than the rival. The offer depends on the current car. |
| Speed | Reach the displayed speed and win the battle. |
| Borrowed | Drive the rival's car from a 60 mph rolling start and beat its ghost to a finish 2–4 km ahead. |

Ordinary rival challenge settings are tiered by rival priority. The following values are development settings; the in-game description is authoritative.

| Tier | Time | Grip / power | SP remaining | Speed and win | First / repeat win |
| --- | --- | --- | --- | --- | --- |
| Early | 60 seconds | 80% | 50% | 140 mph | 25 / 5 PA |
| Middle | 50 seconds | 70% | 60% | 170 mph | 50 / 10 PA |
| Late | 40 seconds | 60% | 70% | 200 mph | 100 / 20 PA |

Purchased PA Fuel and Grip boosts are suspended during challenges and become active again on the course. The wear penalty is also suspended during PA attempts; mileage still increases, and normal wear calculations resume afterward.

### Speed gates

Talk to Tofuman to find speed gates for your car's class. Cross the gate at the target speed; traffic is present and the approach begins after the rolling-start countdown. Lower bands pay a partial award, but only the full target completes the gate.

| Class | Route | 25% / 50% / full target |
| --- | --- | --- |
| C | C1 Outer | 120 / 130 / 140 mph |
| B | Wangan Down | 180 / 190 / 200 mph |
| A | Wangan Down | 220 / 230 / 240 mph |

The prototype full award is 100 PA on the first completion and 25 PA for later completions. Partial rewards pay only the improvement toward the first full award; repeating the same partial band does not pay again. After completion, qualifying full-speed repeats pay the repeat award.

### Team gauntlet and Endurance

Eligible team leaders can offer a team gauntlet: defeat the team in sequence, carrying SP between battles. A loss or abandonment ends the attempt; the payout comes after the whole team is beaten. Normal, Hard and Expert increase the difficulty and reward; the displayed offer gives the current amount.

Endurance is a rolling-start race with traffic and no SP battle. Tofuman offers a field of defeated rivals; a team offer uses the eligible defeated team in team order. The player starts at the back. Available routes include C1 Inner and Outer, Wangan straights in both directions, and combined Wangan + C1 circuits when their prerequisites are met. C1 offers two- and five-lap events; other routes have their own finish. PA is awarded for first place, with rewards scaled to distance and a smaller repeat award. Place and lap progress appear on the HUD.

<details><summary>Tofuman's Wangan sprint — spoiler</summary>

Win at least one PA challenge against each Wanderer to qualify. Tofuman's sprint is a dedicated Wangan race to the finish rather than an SP battle. His first-win package includes PA, a garage-slot discount and an engine-swap labour voucher; a secret achievement also tracks the victory. His race balance can change in development builds.

</details>

## PA shop

Open **Visit shop** from the B menu. Fuel increases engine power and Grip increases tyre grip until you return to the garage. Normal switches a boost off; the highest type already purchased in the current outing can be re-enabled without paying again. Upgrading charges the difference between the purchased and selected type; switching off gives no refund, and lower purchased types cannot be selected.

| Type | Effect | Total cost per category | Unlock |
| --- | --- | --- | --- |
| 1 | +5% | 100 PA | Available initially |
| 2 | +10% | 250 PA | Win a challenge against 10 distinct rivals |
| 3 | +15% | 500 PA | Win a challenge against 40 distinct rivals |

Locked types are hidden. Fuel previews update the car's power graph. A HUD indicator shows active boosts on the course.

Entering the PA with a full garage unlocks the Garage shop category permanently. Each purchase adds one space, up to 100 cars. The first costs 1,000 PA and each later price increases by 5%, compounded and rounded up. Tofuman's first-win package unlocks a discount; legacy 100-car awards remain honoured.

## Further reading

- [Achievements]({{ '/achievements.html' | relative_url }})
- [Auras]({{ '/auras.html' | relative_url }})
- [Engine swaps]({{ '/engine-swaps.html' | relative_url }})

Challenge and replay support remains under development. Endurance replays are not planned. See the [port source](https://github.com/tofuman0/TXR2-Port) for current implementation and release notes for the build you are playing.

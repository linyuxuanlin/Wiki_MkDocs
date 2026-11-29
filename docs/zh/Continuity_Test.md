---
description: "Learn how semiconductor ATE checks signal-pin continuity and VDD-to-ground shorts, with force-current and force-voltage test methods."
---

# Continuity Test

> This post was originally written in English.

In semiconductor automated test equipment (ATE), a continuity test checks whether the tester makes electrical contact with the device under test (DUT) and whether any pins are shorted. The signal-pin open/short test forces a small current through a protection diode and measures the voltage. The power-pin short test applies a small voltage to VDD and measures the current before normal power-up.

## Open/Short Continuity Test

Open/short continuity test is to confirm the electronical contact between tester and DUT, and whether if short-circuit existed to other pins or to ground.

### Test Method

Open/short continuity test is performed with testing the protection diodes (diodes to VDD and to GND). Usually use PPMU with VBT code (also can be tested using PE and functional pattern).

#### Test through GND protection diode

![](https://media.wiki-power.com/img/20220909003924.png)

1. Force 0V to all other pins that are not tested (include power pin).
2. Force a small negative current (-100uA) on the Pin Under Test (with voltage clamp).
3. Meaure voltage on the Pin Under Test：
   - **Higher than max spec(>-0.2V)**: FAIL (Short)
   - **Midband(-1.5V~-0.2V**): PASS
   - **Lower than min spec(<-1.5V)**: FAIL (Open)

#### Test through VDD protection diode

![](https://media.wiki-power.com/img/20220909004139.png)

1. Force 0V to all other pins that are not tested (include power pin).
2. Force a small positive current (+100uA) on the Pin Under Test (with voltage clamp).
3. Meaure voltage on the Pin Under Test：
   - **Higher than max spec(>1.5V)**: FAIL (Short)
   - **Midband(0.2V~1.5V)**: PASS
   - **Lower than min spec(<0.2V)**: FAIL (Open)

## Power Pin Short Test

Power pin short test is to check if there is a short-circuit from VDD to GND pin, which will cause damagement to DUT or tester. Power pin short test always run immediately after open/short continuity test, and when it fails, device power will be shut off and the DUT will be rejected.

### Test Method

Power Pin Short Test is performed by applying a small voltage to VDD, and measure the current into it, to check if a short-circuit existed. Usually use DCVI with VBT code.

![](https://media.wiki-power.com/img/20220910155805.png)

1. Apply a small voltage to VDD (100mV) (with current clamp).
2. Force all other pins to 0V with PPMU.
3. Measure current flowing into VDD pin:
   - **Higher than max spec(>20uA)**: FAIL (Short)
   - **Midband(-1uA~20uA)**: PASS
   - **Lower than min spec(<-1uA)**: FAIL

## References & Acknowledgements

- _The Fundamentals Of Digital Semiconductor Testing_
- _Fundamentals of Testing Using ATE_

> Original: <https://wiki-power.com/>  
> This post is protected by [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by/4.0/deed.en) agreement, should be reproduced with attribution.

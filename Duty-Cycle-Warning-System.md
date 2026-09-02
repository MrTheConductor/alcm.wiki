# Duty Cycle Warning System

## Overview

The LCM continuously monitors the VESC's motor duty cycle while riding. Duty cycle is a measure of how hard the motor controller is working relative to its available headroom — as it climbs toward 100%, the controller is running out of room to deliver more power, which is the condition that precedes a sudden power cutout ("nosedive"). The status bar LEDs give the rider a progressive, at-a-glance warning as duty cycle rises, so there's time to react before it becomes a hard cutout.

This indicator only appears when it's relevant — below the warning threshold, the status bar behaves normally (showing battery level, or going dark while cruising).

## What the rider will observe

| Duty cycle | Status bar LEDs | Sound |
|---|---|---|
| Below 70% | Normal riding display (battery level or off) | None |
| 70% – 89% | **Green** bar, proportional to duty cycle | None |
| 90% and above | **Red** bar | Continuous alarm |

The green/red bar works like a fuel gauge: it fills from left to right as duty cycle increases, one LED per 10%. For example, 70% duty cycle lights 7 LEDs, 80% lights 8, 90% lights 9 (and turns red), and 100% lights all 10.

The bar updates live and tracks duty cycle in real time — it's not a one-time alert. If you ease off and duty cycle drops back below 70%, the bar clears and the normal display returns immediately. If it climbs further, more LEDs light up (and past 90%, the alarm starts).

## What it means

- **Green bar (70–89%):** The motor controller is working hard — typically from accelerating hard, climbing a hill, or riding at high speed. This is a heads-up, not an emergency: it's telling you that you're approaching the point where the system has less power in reserve.
- **Red bar + alarm (90%+):** The controller is close to its limit. Continuing to demand more power at this point risks the motor controller being unable to keep up, which can result in a sudden loss of power ("cutout" or "nosedive"). This is the same condition the audible alarm has always warned about — it hasn't changed, only the LEDs now show *how close* you are to it as it happens, instead of just a single fixed warning point.

## What action should be taken

- **On green:** Ease off the throttle slightly, or expect that hard acceleration/climbing will have less headroom than usual (e.g., riding double weight, heavy cargo, low battery, or a steep hill). No need to panic — just be aware you're pushing the system.
- **On red + alarm:** Reduce speed/power immediately. Lean back and let off the throttle until the alarm stops and the bar clears. Continuing to push at this point is the highest-risk condition for an unexpected power cutout.

## Notes

- The warning is based on duty cycle in the forward/accelerating direction only — hard braking does not trigger the gauge or alarm.
- The gauge temporarily takes over the status bar while active; once duty cycle drops back under 70%, whatever the status bar would normally be showing (battery level, ride animation, etc.) resumes automatically.

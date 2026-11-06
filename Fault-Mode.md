# Fault Mode

Fault mode means something has gone wrong, either in the motor controller or in ALCM itself. The board flashes its status bar and sounds an alarm to get your attention.

ALCM can't tell how serious a fault is, so it treats every fault as potentially dangerous. If your board goes into fault mode, please be safe and don't ignore it.

## What to do

1. **Stop riding as soon as you safely can.**
2. Check the color of the flashing status bar, using the table below.
3. Follow the steps for that color.

> [!CAUTION]
> **During a fault, one press of the power button turns the whole board off immediately, including the motor.** Never press it while riding. Stop and step off first.

## Types of faults

| What you see | Type | Does it clear on its own? |
| --- | --- | --- |
| 🔴🔴🔴 Whole bar flashing red, with an alarm | Motor controller fault | Yes ✅ |
| 🟣🟣🟣 Whole bar flashing purple, with a different alarm and flashing headlights | Internal fault | No ❌ |

> [!WARNING]
> You won't get these warnings if you've turned them off. A [muted beeper](Everyday-Use#muting-the-beeper) silences the alarm, and with the [lights off](Everyday-Use#turning-the-lights-on-or-off), the status bar stays dark.

### 🔴 Motor controller fault

Your motor controller (the VESC) detected a problem and reported it to ALCM. Causes include too much voltage or an overheating controller. I've personally seen these when riding very aggressively.

When the problem goes away, the fault clears itself: the alarm stops and the board returns to its normal parked display. If it doesn't clear, turn the board off and let it rest. If it keeps coming back, have the board checked before riding again.

Curious about the causes? Here's the [full list of motor controller faults](https://github.com/vedderb/bldc/blob/master/datatypes.h#L143). It's technical, so don't worry if it's hard to read.

### 🟣 Internal fault

ALCM detected something it can't explain, or it stopped hearing from the motor controller. Most often this means a software bug, but it could also be faulty LCM hardware.

This type doesn't clear on its own. **Stop riding and restart your board** by pressing the power button once to turn it off, then pressing it again to turn it on.

## Reporting a fault

If you can make an internal fault happen again, please [create an issue](https://github.com/MrTheConductor/alcm/issues) or tell me on Discord. Software faults shouldn't happen in theory, but bugs are always possible. It helps to tell me what you were doing, your board type and your ALCM version.

## What it looks like

This video shows a board in fault mode.

https://github.com/user-attachments/assets/6ea28f93-5631-4056-bb07-e3a7a74d95c2

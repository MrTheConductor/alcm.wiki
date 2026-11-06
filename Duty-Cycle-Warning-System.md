# Duty Cycle Warning

## What is duty cycle?

Duty cycle is how close your motor is to its limit. Think of it like a car's engine approaching redline. As it climbs toward 100%, the motor has less and less power left in reserve. If you keep demanding more when nothing is left, the board can suddenly lose its ability to keep you balanced. That's called a nosedive.

Going fast, climbing a hill, accelerating hard, carrying more weight or riding on a low battery all push duty cycle higher.

ALCM watches duty cycle while you ride and warns you as it climbs, so you have time to react.

## What you'll see and hear

| Duty cycle | Status bar | Sound |
| --- | --- | --- |
| Below 70% | Your normal riding display | None |
| 70-89% | 🟢 **Green** bar | None |
| 90% and above | 🔴 **Red** bar | Fast, repeating alarm |

The bar works like a fuel gauge, with one LED for each 10%. At 70%, 7 LEDs light up. At 80%, 8 do. At 90%, 9 light up and the bar turns red. At 100%, all 10 are lit.

The bar updates as you ride. Ease off and it shrinks. Drop below 70% and your normal display comes back.

Once the alarm starts, it keeps going until duty cycle drops below 85%. Between 85% and 89%, you may see a green bar while the alarm is still sounding. That's normal, and it means you still need to back off a little more.

## What to do

- **🟢 Green bar:** this is a heads-up, not an emergency. Ease off, and expect less power in reserve for accelerating or climbing.
- **🔴 Red bar and alarm:** **slow down right away.** Keep slowing until the alarm stops and the bar clears. This is when you're most at risk of a nosedive.

## Turning duty alerts off

Some riders get these alerts from a phone app and don't want them from the board too. To turn the gauge and alarm off or back on, **click the button 4 times**:

- 🟢 A green flash means alerts are now **on**.
- 🔴 A red flash means alerts are now **off**.

With alerts off, the status bar stays on your normal riding display at any duty cycle, and the alarm won't sound. Alerts are on by default. Your choice is [saved when the board shuts down](Everyday-Use#when-your-choices-are-saved).

If you turn alerts off while the alarm is sounding, the alarm stops the next time your speed or duty cycle changes, which should be almost immediately.

> [!CAUTION]
> Turning alerts off only removes the warning. It doesn't change what your board can do, and you can still nosedive. Only turn alerts off if you have another way to get these warnings.

> [!NOTE]
> The 4-click toggle requires a version newer than v0.1.1.

## Other things that can hide the warning

- **Muted beeper:** the [alarm is silent](Everyday-Use#muting-the-beeper), though the gauge still shows.
- **Lights off:** the [gauge doesn't show](Everyday-Use#turning-the-lights-on-or-off), though the alarm still sounds.
- **Both:** you get no duty warning at all.

## Good to know

- Fault alarms are separate. Turning duty alerts off doesn't affect them. See [Fault Mode](Fault-Mode).
- The gauge takes over the status bar while it's active, including over the low-battery display and riding animations.
- The gauge and alarm work in both directions of travel.

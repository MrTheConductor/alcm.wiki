# Lights and Sounds

Use this page to look up what your board is telling you. The **status bar** is the row of 10 colored LEDs. Some boards, like the XRV, don't have one.

## Status bar

### Warnings

| What you see | What it means | What to do |
| --- | --- | --- |
| 🟢 Green bar while riding | The motor is working hard: 70-89% of its limit | Ease off. See [Duty Cycle Warning](Duty-Cycle-Warning-System) |
| 🔴 Red bar while riding, with an alarm | The motor is close to its limit: 90% or more | Slow down right away |
| 🟠 Orange bar | Battery is low: 15% or less | Finish your ride soon. See [Battery](Battery-Information) |
| 🔴 One pulsing red LED | Battery is critically low: 5% or less | Stop riding and charge |
| 🔴 Whole bar flashing red, with an alarm | The motor controller reported a problem | Stop safely. See [Fault Mode](Fault-Mode) |
| 🟣 Whole bar flashing purple, with an alarm and flashing headlights | ALCM itself hit a problem | Stop safely and restart. See [Fault Mode](Fault-Mode) |

### Normal

| What you see | What it means |
| --- | --- |
| ⚪ White bar | Battery level. Each LED is about 10% |
| Half the bar lit in your custom color | One side of the footpad is pressed, while stopped. The bar runs alongside the footpad, so the lit half is on the same side you're pressing |
| Whole bar lit in your custom color | Both sides of the footpad are pressed, while stopped |
| Dark while riding | Normal. The bar stays dark at riding speed unless you've chosen a riding animation or there's a warning |
| Your chosen animation | See [Animations](Animations) |
| 🟣 Steady purple bar | You're in [Settings Mode](Settings-Mode) |
| 🔴 Whole bar slowly breathing red | A phone app has [locked the board](App-Support-(v0.0.14--)#locking-your-board) |

### Brief flashes after you press the button

| What you see | What it means |
| --- | --- |
| 🟢 Quick green flash | The beeper or duty alerts just turned **on** |
| 🔴 Quick red flash | The beeper or duty alerts just turned **off** |

In Settings Mode, brief flashes show which setting you're on. See [Settings Mode](Settings-Mode#the-settings).

> [!WARNING]
> If you've turned the lights off, the status bar shows nothing, including warnings. The exceptions are Settings Mode and the locked display, which always show.

## Headlights

| What you see | What it means |
| --- | --- |
| Full brightness | The board has just started, is riding, or was just parked |
| Dim | Parked for more than a few seconds (20% of your chosen brightness) |
| Slow, gentle pulsing | The board is dozing |
| Fast flashing, with repeating beeps | The board is about to shut down. Let go of the button, step on a footpad or move the wheel to stop it |
| Regular on-and-off flashing, with a flashing purple status bar and an alarm | ALCM hit a problem. See [Fault Mode](Fault-Mode) |
| Regular on-and-off flashing, with a steady purple status bar | You're changing headlight brightness in Settings Mode |
| Off when the board points up or down | Normal. See [Picking up your board](How-Your-Board-Behaves#picking-up-your-board) |
| Off while locked | A phone app has locked the board |

## Sounds

| What you hear | What it means |
| --- | --- |
| One short beep | Your command was accepted |
| Two short beeps | Your command wasn't recognized or can't be done right now. You also hear this when leaving Settings Mode or reaching the end of a brightness setting |
| A quick chirp at startup | The board has connected to the motor controller and is ready |
| A short beep that keeps repeating | The board is shutting down |
| Fast, repeating beeps while riding | The motor is close to its limit. Slow down right away |
| Fast, repeating beeps while the bar flashes red | The motor controller reported a problem. See [Fault Mode](Fault-Mode) |
| A rapid trill that keeps repeating, with a flashing purple bar | ALCM hit a problem. See [Fault Mode](Fault-Mode) |
| A steady tone while you hold the button or press a footpad | The board is locked, so your input is being ignored |

> [!WARNING]
> Muting the beeper silences all of these, including the alarms. The only exception is Settings Mode, where the beeper always works.

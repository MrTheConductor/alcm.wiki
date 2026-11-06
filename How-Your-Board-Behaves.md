# How Your Board Behaves

ALCM changes what the lights and sounds do based on what the board is doing. Most of this happens on its own.

## Starting up

When you tap the button, the headlights come on and the startup animation plays. Once ALCM connects to the motor controller (the VESC, the part that drives the motor), you'll hear a chirp and the board is ready. How long this takes depends on your board.

## Riding

Riding begins as soon as you press a footpad sensor or the wheel moves. Headlights run at your chosen brightness, and what you see on the status bar depends on your speed:

| What you're doing | What the status bar shows |
| --- | --- |
| Stopped, foot on a footpad | Which footpad sensors are pressed, in your custom color |
| Moving at about walking pace | Battery level |
| Riding faster | Nothing, or your riding animation if you've chosen one |

Walking pace here means roughly 3-4 MPH. The exact speed can vary by board.

Two things take over the status bar no matter what:

1. **[Duty gauge](Duty-Cycle-Warning-System):** when the motor is working at 70% or more of its limit, unless you've turned duty alerts off. This takes priority over everything else below.
2. **[Low battery](Battery-Information):** at 15% or less, the battery gauge stays on at riding speed.

### Changing direction

The headlights follow your direction of travel. When you reverse, the lights fade out and swap ends, so the headlight always faces the way you're going.

## Parked

The board counts as parked once the wheel has stopped and both feet are off the footpads. It then steps down in stages:

| Time after stopping | Headlights | Status bar |
| --- | --- | --- |
| First 4 seconds | Full brightness | Battery level |
| Next 2 minutes (**idle**) | Fade to 20% of your chosen brightness | Your idle animation, or battery level if you haven't chosen one |
| Next 8 minutes (**dozing**) | Pulse slowly and gently | Your dozing animation, or off if you haven't chosen one |
| After about 10 minutes | Flash quickly, with repeating beeps | Your shutdown animation |
| About 1 second later | Off | Off |

The board then turns itself off, which also saves your settings.

**To stop the shutdown or wake the board:** step on a footpad or move the wheel. You'll only have about 1 second once the shutdown flashing starts. If you step off and stop again, the countdown starts over.

Clicking the button changes your lights or beeper but doesn't restart the countdown.

The board doesn't count down while you're in [Settings Mode](Settings-Mode), or while a foot stays on a footpad sensor. A board that a phone app has [locked](App-Support-(v0.0.14--)#locking-your-board) also won't turn itself off.

## Picking up your board

When the board points steeply up or down, past about 60°, the headlights turn off so they don't shine in your eyes. This is sometimes called a "mall grab". They come back on as soon as the board levels out.

## Laying your board on its side

Tip the board past about 45° onto its side, and it goes straight to dozing, skipping the first stages above. This happens only when it's parked. Set it back upright, and it wakes up.

The 8-minute dozing countdown still applies, so a board left on its side turns itself off after about 8 minutes.

> [!NOTE]
> While the board is on its side, pressing a footpad sensor won't wake it. Set it upright first.

## Charging

ALCM has no charging display. It doesn't change the lights to show that the board is charging.

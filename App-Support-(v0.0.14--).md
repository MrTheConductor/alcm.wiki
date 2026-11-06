# Phone Apps

You don't need an app for anything on your board, since [everything can be set from the board itself](Device-First-Philosophy). If you like using one, ALCM works with apps that control lights through the Refloat package on your motor controller. There's no ALCM-specific app.

## What you need

- ALCM v0.0.14 or newer
- The Refloat package on your motor controller
- In Refloat's settings, **Specs > LED Type** set to **External Module**

## What an app can do

- Change headlight brightness
- Change status bar brightness
- Turn lights on and off
- [Lock your board](#locking-your-board)

Apps can't change animations, your custom color, the beeper or duty alerts. Use the [board's own controls](Everyday-Use) for those.

### Using the app and the board together

The most recent change wins. If you set brightness on the board, it stays that way until you actually move the slider in the app. Brightness you set in an app is saved when the board shuts down normally, just like settings on the board.

## Tested apps

Most of this rests on testing on one person's board. If you try these or another app, please let me know how it goes.

| App | Status |
| --- | --- |
| Floaty | ✅ Confirmed |
| Refloat's settings screen (CFG, LEDs section, v1.0) | ✅ Confirmed |
| Float Control | 🟡 Reported working, not independently confirmed |

### Floaty

- Press and hold the headlight button in the app to turn the headlights on or off.
- Use the brightness sliders to change brightness.
- At minimum status brightness, the status bar stays barely on.

### Refloat's settings screen

ALCM has one set of headlights and one status bar, so most of Refloat's LED settings don't apply. These do:

| Setting | What it does on ALCM |
| --- | --- |
| **General: LEDs On** | Turns the headlights and status bar on or off together |
| **General: Headlights On** | Chooses which brightness settings apply (see below). It doesn't turn the headlights on or off by itself |
| **Headlights: Headlights Brightness** | Sets headlight brightness when Headlights On is checked |
| **Front: Front Brightness** | Should set headlight brightness when Headlights On is unchecked. Not yet tested on a real board |
| **Status: Status Brightness (Headlights On)** | Sets status bar brightness when Headlights On is checked |
| **Status: Status Brightness (Headlights Off)** | Sets status bar brightness when Headlights On is unchecked |

Everything else has no effect, including all colors, modes and speeds, and the Rear and Taillights sections. ALCM always fades its lights when they change or switch direction, and it always turns the headlights off when you pick up the board, whatever these settings say.

## Locking your board

When you lock your board from an app:

- The headlights turn off.
- The status bar slowly breathes red at full brightness, even if you've turned your lights off or down.
- The button and footpad sensors stop working, and you'll hear a steady tone while you hold the button or press a footpad. A muted beeper silences this tone.

Unlocking from the app returns the board to normal, with your usual brightness.

> [!IMPORTANT]
> **A locked board stays on until you unlock it.** The button won't turn it off, and it won't turn itself off after 10 minutes, so it keeps using battery. Unlock it when you're done.

## Still unconfirmed

These haven't been independently checked. If you can test one, please let me know.

- Float Control support
- The Front Brightness behavior above
- Apps other than Floaty and Refloat's settings screen

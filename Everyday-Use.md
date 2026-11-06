# Everyday Use

Everything on this page is done with the board's power button. You don't need an app.

## Quick reference

| What you want | What to do | What happens |
| --- | --- | --- |
| **Turn the board on** | Tap the button | The startup animation plays, followed by a startup beep |
| **Turn the board off** | Press and hold for about 1.5 seconds | Headlights flash and the board beeps, then it turns off |
| **Turn the lights on or off** | Single click | Headlights and status bar turn on or off together, with a beep |
| **Turn the beeper on or off** | Double click | Status bar flashes green for on, red for off |
| **Turn duty alerts on or off** | Click 4 times | Status bar flashes green for on, red for off, with a beep |
| **Change other settings** | Click, then press and hold (board parked) | Opens [Settings Mode](Settings-Mode) |
| **Reset all settings** | See [Factory reset](#factory-reset) | All settings return to their defaults |

> [!NOTE]
> The duty alert toggle, and the green flash when the beeper turns on, require a version newer than v0.1.1. On v0.1.1, muting the beeper flashes red and turning it back on doesn't flash.

## Getting the timing right

The button tells clicks and holds apart by timing:

- **Click:** a quick tap, under about 0.2 seconds.
- **Multiple clicks:** leave no more than about 0.2 seconds between them.
- **Hold:** keep the button down for at least half a second.

A press that's too long to be a click but too short to be a hold does nothing. If a gesture isn't recognized, you'll hear a double beep. For example, 3 clicks, or 5 or more, always give a double beep. See [Lights and Sounds](Lights-and-Sounds) for what each beep means.

## Turning the board on

Tap the button and let go.

> [!WARNING]
> Don't keep holding the button while the board starts up. Holding it until startup finishes is the [factory reset](#factory-reset) gesture and erases your settings.

## Turning the board off

Press and hold the button. After about half a second the headlights start flashing and the board beeps repeatedly. Keep holding for about one more second and the board turns off.

**Changed your mind?** Let go during the flashing and beeping, and the shutdown is canceled.

> [!CAUTION]
> **Holding the button shuts the board down even while you're riding, and that cuts power to the motor.** This is deliberate, because it's the only way to turn off a board whose footpad sensor has become stuck. Never hold the button while you're riding.

The board also [turns itself off after about 10 minutes](How-Your-Board-Behaves#parked) of sitting unused.

## Turning the lights on or off

A single click turns the headlights and status bar on or off together. The change fades in or out and works while parked or riding.

To keep one on and the other off, leave the lights on and turn the unwanted one's brightness all the way down in [Settings Mode](Settings-Mode).

> [!WARNING]
> With the status bar off, you also lose the battery gauge, the duty gauge and the fault display. The board can't show you those warnings until you turn the lights back on.

## Muting the beeper

A double click turns the beeper on or off. When it turns on, you'll hear the confirmation beep. When it turns off, the flash is your only confirmation.

> [!WARNING]
> Muting silences **every** sound, including the duty alarm and fault alarms. If you mute the beeper and also turn off the lights, the board has little or no way to warn you about a problem.

The beeper always works in Settings Mode, then goes back to how you had it when you leave.

## Turning duty alerts on or off

Clicking 4 times turns the [duty cycle gauge and alarm](Duty-Cycle-Warning-System) on or off. This is meant for riders who already get these alerts from a phone app. Alerts are on by default.

## When your choices are saved

Your lights, beeper, duty alert and Settings Mode choices are saved when the board shuts down normally, either by holding the button or by turning itself off. If the board loses power suddenly, recent changes are lost.

## Factory reset

A factory reset returns every setting to its default:

| Setting | Default |
| --- | --- |
| Lights | On |
| Beeper | On |
| Duty alerts | On |
| Headlight brightness | 80% |
| Status bar brightness | 80% |
| Custom color | Light blue |
| Startup animation | Floatwheel Classic |
| All other animations | Off |

**To reset:**

1. With the board off, press the button and **keep holding it** through startup, about 5 seconds.
2. Keep holding until the board shuts itself off.
3. Let go, then turn the board on normally.

If you let go just before it shuts off, the reset still happens and the board stays on. You don't need to restart it.

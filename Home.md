# Welcome to the Advanced LCM wiki!

Advanced LCM (ALCM) is new software for the light control module (LCM) in your Floatwheel board. It controls your headlights, status bar, beeper and power button, adding features and safety checks that the original software doesn't have. Everything can be [changed from the board itself](Device-First-Philosophy), with no app or computer needed once it's installed.

## Where to start

- **New to ALCM?** Start with [Everyday Use](Everyday-Use). It's all you need if you don't want to customize anything.
- **Don't have it yet?** See [Installing ALCM](Installing-ALCM).
- **Wondering what a light or beep means?** Check [Lights and Sounds](Lights-and-Sounds).
- **Something not working?** Try [Troubleshooting](Troubleshooting).

## The basics

By default, ALCM works much like your board's factory software.

| What you want | What to do |
| --- | --- |
| Turn the board on | Tap the button |
| Turn the board off | Press and hold the button |
| Turn all lights on or off | Single click |
| Turn the beeper on or off | Double click |
| Turn the duty gauge and alarm on or off | Click 4 times (requires a version newer than v0.1.1) |
| Change other settings | Click, then press and hold (see [Settings Mode](Settings-Mode)) |

> [!CAUTION]
> Holding the button shuts the board down even while you're riding, which cuts power to the motor. Never hold the button while riding.

> [!IMPORTANT]
> All LCM hardware has a problem at low voltage where it can't detect button presses properly. If this happens, plug in the charger or wait 10 minutes for the board to turn itself off.

## Features

**Make it yours**

- Choose from 12 [animations](Animations) for startup, idle, dozing and shutdown
- "Always on" riding animation for group rides and when you want to be seen
- Separate brightness for the headlights and status bar
- Custom status color to match your board
- Settings stay saved between rides

**Stay informed and safe**

- Live [duty gauge and alarm](Duty-Cycle-Warning-System) that warn you as the motor nears its limit
- [Battery gauge](Battery-Information) that turns orange and then red as you run low
- Hundreds of extra safety checks and [fault warnings](Fault-Mode)
- Everything you'd expect: lights that follow your direction, a footpad display and more

**Smart behavior**

- [Headlights turn off](How-Your-Board-Behaves#picking-up-your-board) when you pick up the board, so they don't shine in your eyes
- [Dozes when laid on its side](How-Your-Board-Behaves#laying-your-board-on-its-side)
- [Turns itself off](How-Your-Board-Behaves#parked) after about 10 minutes of sitting unused

**Quick controls and options**

- One click for the lights, two for the beeper
- [Factory reset](Everyday-Use#factory-reset) from the board
- [Phone app support](App-Support-(v0.0.14--)) for brightness, lights and locking your board
- Optional [custom battery setup](Advanced-Battery-Setup) for a more accurate gauge

## Compatibility

At the moment, ALCM is only known to be compatible with the Floatwheel upgrade kits. ADV/ADV2 support might be possible, but I don't have one to test with.

## Help and feedback

Found a bug or have a question? Please [create an issue](https://github.com/MrTheConductor/alcm/issues) or reach out on Discord.

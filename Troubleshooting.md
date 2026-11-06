# Troubleshooting

## The button

**The button doesn't respond, and my battery is very low.**
All LCM hardware has a problem at low voltage where it can't detect button presses properly. Plug in the charger, or wait about 10 minutes for the board to turn itself off.

**I get a double beep when I press the button.**
The board didn't recognize the gesture or can't do it right now. Check your [timing](Everyday-Use#getting-the-timing-right). You can only enter Settings Mode while the board is parked.

**Nothing happens when I press the button.**
A press that's too long for a click and too short for a hold does nothing. Try a quicker tap or a longer hold. If the board is [locked](App-Support-(v0.0.14--)#locking-your-board), the status bar breathes red, and you'll need to unlock it from the app.

**I can't get into Settings Mode.**
Make sure the wheel is still and your feet are off the footpads. Then click once and immediately press and hold. It takes a little practice.

## The lights

**My headlights and status bar are off.**
You may have turned them off with a single click, and the board remembers that across restarts. Click once to turn them back on. If that doesn't work, check the brightness in [Settings Mode](Settings-Mode), which may be turned all the way down.

**My headlights went off when I picked up the board.**
[That's normal](How-Your-Board-Behaves#picking-up-your-board). They come back when the board levels out.

**My headlights dimmed while I was parked.**
[That's normal](How-Your-Board-Behaves#parked). They return to full brightness when you start riding.

**The status bar is dark while I'm riding.**
That's normal at riding speed, unless you've chosen a [riding animation](Settings-Mode#animations). Warnings still appear if your lights are on.

**My battery gauge disappeared while parked.**
An [idle animation](Settings-Mode#animations) replaces it after 4 seconds. After about 2 minutes, the board also starts dozing, and the status bar turns off unless you've chosen a dozing animation.

**The status bar is flashing or showing a color I don't recognize.**
Look it up in [Lights and Sounds](Lights-and-Sounds).

## Sounds

**The board isn't beeping.**
The beeper may be muted. Double click to turn it back on. A green flash confirms it's on.

**An alarm won't stop.**
While riding, slow down until it stops. See [Duty Cycle Warning](Duty-Cycle-Warning-System). If you've stopped and it's still going, the board is in [Fault Mode](Fault-Mode).

**I don't want the duty alarm.**
[Click 4 times](Duty-Cycle-Warning-System#turning-duty-alerts-off) to turn it off, but read the warning there first.

## Settings

**My settings didn't save.**
Settings save when the board shuts down normally. Hold the button to turn it off, or let it turn itself off. Cutting power suddenly loses recent changes.

**My settings went back to their defaults.**
This can happen for two reasons:

- You installed an update that resets settings. See [Updating](Installing-ALCM#updating-to-a-new-version).
- You held the button too long while starting the board, which is the [factory reset](Everyday-Use#factory-reset).

ALCM also resets to its defaults if it finds its saved settings are damaged.

**I want to start over.**
Use the [factory reset](Everyday-Use#factory-reset).

## Power

**My board turned itself off.**
If it was sitting unused, this is normal. It [turns itself off](How-Your-Board-Behaves#parked) after about 10 minutes, or about 8 minutes if it's lying on its side.

**My board won't turn itself off.**
It keeps counting from when you last stopped, but it won't count down if a foot stays on a footpad sensor or you're in Settings Mode. A [locked](App-Support-(v0.0.14--)#locking-your-board) board also stays on until you unlock it.

**A footpad press doesn't wake my board.**
If it's lying on its side, [set it upright first](How-Your-Board-Behaves#laying-your-board-on-its-side).

## Battery

**My gauge drops on hills and then recovers.**
[That's normal](Battery-Information#why-the-number-can-seem-off). If it bothers you, see [Advanced Battery Setup](Advanced-Battery-Setup).

**My gauge seems low compared to what I'd expect.**
The default reading can be conservative. First check that your pack is set up correctly in your motor controller. For a more accurate reading, see [Advanced Battery Setup](Advanced-Battery-Setup).

## Still stuck?

Please [create an issue](https://github.com/MrTheConductor/alcm/issues) or ask me on Discord. It helps to tell me your board type, ALCM version and what you were doing.

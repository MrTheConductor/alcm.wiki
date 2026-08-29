# Welcome to the Advanced LCM wiki!

Advanced LCM is a ground-up rewrite of the Floatwheel LED Control Module (LCM). It adds several new features, safety enhancements, and an event-driven architecture designed to be more reliable and maintainable. The project contains a built-in unit test infrastructure and many code modules are [MISRA-C](https://en.wikipedia.org/wiki/MISRA_C) compliant. All features and settings can be [changed from the board itself](https://github.com/MrTheConductor/alcm/wiki/Device-First-Philosophy), no external app or software required!

## Features

* Customizable animations for boot up, idle, and shutdown
* "Always on" animation for group rides and when you want to be seen
* Quick button to disable LEDs or mute beeper
* Independent brightness control for headlights and status LEDs
* Customizable status color to match your board's theme
* Maintains expected functionality: auto-reverse LEDs, [battery display](https://github.com/MrTheConductor/alcm/wiki/Battery-Information), footpad status, duty-cycle warning, etc.
* Hundreds of additional [safety checks and fault reporting](https://github.com/MrTheConductor/alcm/wiki/Fault-Mode)
* Auto shutdown after 10 minutes of inactivity
* Headlight dimming when the board is vertical ("mall grab")
* Auto idle/dozing when the board is rolled on its side
* Persistent settings
* [App support](https://github.com/MrTheConductor/alcm/wiki/App-Support-(v0.0.14--)) for enabling/disabling headlights, status bar, and locking board

## Compatibility

At the moment, the ALCM is only known to be compatible with the Floatwheel upgrade kits. ADV/ADV2 support might be possible, but I don't have one to test with.

## Basic Operations

By default, ALCM settings are similar to Floatwheel's factory settings. Basic operations are all you need to know if you don't want to customize anything.

* **Power on**: press button
* **Power off**: press and hold button
* **Toggle all LEDs**: single-click button
* **Toggle beeper**: double-click button (on mute status bar briefly flashes red)

> [!IMPORTANT]
All LCM hardware has a problem at low-voltage where it cannot detect button presses properly. If this happens, plug in the charger or wait 10 minutes for the auto-shutdown.

## Advanced Operations

To change additional settings like brightness, animations, etc... the board must be placed into "settings mode."  To enter settings mode, you must double-click and hold the second press.  It's not difficult but might take some practice. If you've ever turned on a DJI drone, it's a similar pattern.

* **Enter settings mode**: double-click and hold button
* **Exit settings mode**: press and hold button (or rotate wheel)

Settings mode works a bit like an old clock radio. One setting is active at a time. You can change that setting or advance to the next setting.  Upon entering the settings mode, the headlights will start flashing indicating that you are changing the headlight brightness.  You can adjust brightness up or down using the left and right footpad sensors.

* **Advance to next setting**: single-click button
* **Back to previous setting**: double-click button
* **Increase value**: press and hold button or right footpad sensor
* **Decrease value**: double-click and hold button or left footpad sensor

### Settings

Single-clicking the button will advance through the following settings in this order:

| Setting | Indication | Description | Notes |
| --- | --- | --- | --- |
| **Headlight brightness** | Flashing headlights | Headlight/tail light intensity | Off - Full Brightness |
| **Status LED brightness** | Flashing status LEDs | Status LED intensity | N/A on XRV |
| **Custom LED color** | 🔴🟢🔵 RGB Flash | Color applied to footpad indicator and certain animations | Cycle through full color spectrum |
| **Boot animation** | 🔵🔵🔵 Blue flash | Animation displayed on bootup | Displayed for ~5 seconds |
| **Idle animation** | 🟢🟢🟢 Green flash | Animation displayed after idling for several seconds | Will hide battery indicator |
| **Dozing animation** | 🟠🟠🟠 Orange flash | Animation displayed after idling for several minutes | Displayed when board is sleeping[^1] |
| **Always on animation** | ⚪⚪⚪ White flash | Animation displayed while riding | 😎 |
| **Shutdown animation** | 🔴🔴🔴 Red flash | Animation displayed while shutting down | Displayed for ~1 second |

> [!NOTE]
> If the animation selected is black (⚫⚫⚫ no LEDs) it is disabled.  For example, if you don't want a shutdown animation, leave it black.

> [!TIP]
> Some animations are affected by the custom LED color. For example, you can change the classic Floatwheel boot animation to purple or orange to match your board's aesthetic.

> [!IMPORTANT]
> If the dozing animation is disabled/blank, the status LEDs will be turned off while idle.
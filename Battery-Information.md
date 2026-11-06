# Battery

## Reading the battery gauge

The status bar shows your battery level as a row of LEDs, with each LED worth about 10%. The last LED fades in and out smoothly, so a partly lit LED means you're between two levels. At 75%, for example, the 8th LED is partly lit.

| Display | Battery level |
| --- | --- |
| ⚪⚪⚪⚪⚪⚪⚪⚪⚪⚪ | Full |
| ⚪⚪⚪⚪⚪⚪⚪⚪⚪⚫ | 90% |
| ⚪⚪⚪⚪⚪⚪⚪⚪⚫⚫ | 80% |
| ⚪⚪⚪⚪⚪⚪⚪⚫⚫⚫ | 70% |
| ⚪⚪⚪⚪⚪⚪⚫⚫⚫⚫ | 60% |
| ⚪⚪⚪⚪⚪⚫⚫⚫⚫⚫ | 50% |
| ⚪⚪⚪⚪⚫⚫⚫⚫⚫⚫ | 40% |
| ⚪⚪⚪⚫⚫⚫⚫⚫⚫⚫ | 30% |
| ⚪⚪⚫⚫⚫⚫⚫⚫⚫⚫ | 20% |
| 🟠🟠⚫⚫⚫⚫⚫⚫⚫⚫ | 15% or less: **low** |
| 🔴⚫⚫⚫⚫⚫⚫⚫⚫⚫ | 5% or less: **critically low**. This LED pulses |

## When you'll see it

| What the board is doing | What the status bar shows |
| --- | --- |
| Parked | Battery level, unless you've chosen an [idle animation](Settings-Mode#animations). The first 4 seconds always show it |
| Stopped with a foot on a footpad | Your footpad display instead |
| Moving at about walking pace | Battery level |
| Riding faster, above 15% | Nothing, or your riding animation |
| Riding faster, at 15% or less | Battery level stays on to get your attention |

The [duty gauge](Duty-Cycle-Warning-System) takes priority over the battery display when it's active. With the lights off, the battery gauge doesn't show at all.

## Low battery

- **🟠 Orange (15% or less):** finish your ride soon.
- **🔴 Pulsing red (5% or less):** stop riding and charge. If you keep riding, expect the board to push back and eventually shut down.

## Why the number can seem off

The percentage is an estimate based on your battery's voltage. Voltage drops when you ride hard and recovers when you ease off, so your gauge can dip on a hill and climb back afterward. That's normal and doesn't mean anything is wrong with your battery.

By default, ALCM uses the battery level reported by your motor controller (the VESC). You don't need to set anything up, and it works with any battery pack, as long as your pack is set up correctly in the motor controller. Many riders find this reading a bit conservative, meaning it can show less charge than you really have.

If that bothers you and you're comfortable with a computer and some extra tools, see [Advanced Battery Setup](Advanced-Battery-Setup) for a more accurate option.

# ALCM Battery Display
The ALCM displays the battery level when the board is idle or moving very slowly (~2 MPH). It is normally white LEDs that indicate the battery percentage, with a smooth drop-off curve at the upper end.  For example, if the battery is at 75%, the top-most LEDs will be partially illuminated indicating it is half-way between 70% and 80%.

When the battery level approaches 15% (considered low-battery) the indicator will turn yellow and will remain on, even while riding normally. This is intended to get the rider's attention.  Below 5%, the indicator will start flashing red, indicating the battery is reaching critically low.  Continuing to ride past the critically low threshold will cause pushback and eventual shutdown.

| Display | Battery Level |
| --- | --- |
| ⚪⚪⚪⚪⚪⚪⚪⚪⚪⚪ | Fully charged |
| ⚪⚪⚪⚪⚪⚪⚪⚪⚪⚫ | 90% |
| ⚪⚪⚪⚪⚪⚪⚪⚪⚫⚫ | 80% |
| ⚪⚪⚪⚪⚪⚪⚪⚫⚫⚫ | 70% |
| ⚪⚪⚪⚪⚪⚪⚫⚫⚫⚫ | 60% |
| ⚪⚪⚪⚪⚪⚫⚫⚫⚫⚫ | 50% |
| ⚪⚪⚪⚪⚫⚫⚫⚫⚫⚫ | 40% |
| ⚪⚪⚪⚫⚫⚫⚫⚫⚫⚫ | 30% |
| 🟡🟡⚫⚫⚫⚫⚫⚫⚫⚫ | 20% |
| 🔴⚫⚫⚫⚫⚫⚫⚫⚫⚫ | <10% |

## Battery Curves
The battery level is an estimate based on the pack's voltage. The original FW firmware used a table of voltage values to estimate the remaining battery capacity. This technique works quite well, but it has to be optimized and tailored for each battery pack. This means there are unique versions of the LCM for PintV, XRV, GTV, ADV, etc... it also means riders need a unique LCM version for non-standard size packs.

To remedy this problem, the ALCM simply uses the battery level reported by the VESC software.  The number and type of cells can be configured in VESC tool, giving users the ability to configure any pack type. This approach is also favorable because the VESC software is what ultimately determines when the battery is too low and when to trigger pushback. This can cause rider confusion when the VESC and LCM compute battery percentages independently.

### Problems With VESC Battery Percentages
Experienced riders will note the VESC battery algorithm is far from perfect. In fact, it seems to be rather conservative and report the battery level is lower than it actually is. It also doesn't seem to average the voltage much, so it may report a low battery under heavy load, then gradually recover as the voltage stabilizes. Although problematic, ALCM uses the VESC battery level because the benefits outweigh these issues. Any improvements to the battery indicator should be done in the VESC software, not worked around by the LED controller.
# Fault Mode

If the ALCM encounters an internal error, or the VESC hardware reports a fault, it will enter a fault mode with flashing LEDs and a constant audible alarm. The only way to clear the fault is stop riding and reboot the board. The ALCM cannot currently determine how severe the fault is, so the default stance is to protect the rider from injury. If your board enters fault mode, please be safe and do not ignore it.  Please see the VESC source code for a full list of [possible fault conditions](https://github.com/vedderb/bldc/blob/master/datatypes.h#L143).

## Reporting Faults

If you encounter a reproducible fault, please [create an issue](https://github.com/MrTheConductor/alcm/issues) or report it to me on Discord. In theory, software generated faults should not happen, but bugs are always possible.

## Example of Fault Mode

This video demonstrates a board in fault mode.

https://github.com/user-attachments/assets/6ea28f93-5631-4056-bb07-e3a7a74d95c2


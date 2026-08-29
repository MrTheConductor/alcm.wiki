# App Integration (Phone App / Refloat LED Control)

ALCM can be controlled from a phone app or from Refloat's own config UI, using
Refloat's "LCM" (Light Control Module) protocol — a small extension riding on
top of the standard VESC serial link (`COMM_CUSTOM_APP_DATA`). Any app or tool
that speaks this same protocol should work with ALCM; there is no ALCM-specific
app.

**Requirements:**
- ALCM built with the `ENABLE_APP_INTEGRATION` feature flag (v0.0.14+).
- Refloat's LED hardware type set to **External** (this is what the
  General ▸ "LEDs On" checkbox below actually toggles).

This page tracks what has actually been confirmed against real hardware, so
please edit it as more gets tested — right now most of it rests on one
person's board.

## Confirmation status

| App / Tool | Status |
|---|---|
| Floaty | ✅ Confirmed |
| Refloat CFG ▸ LEDs (v1.0) | ✅ Confirmed |
| Float Control | 🟡 Reported working, not independently confirmed |

If you test with any of these (or another app) and it works — or doesn't —
please update this table.

## What ALCM actually reads from the protocol

This matters for understanding *why* so many Refloat LED settings say "no
effect" below: ALCM has one headlight channel and one status-bar strip, not
the front/rear multi-strip setup Refloat's LED config is designed for. Out of
everything Refloat sends on each poll, ALCM's firmware only reads three
things:

1. **Headlight brightness** (0-100%)
2. **Status bar brightness** (0-100%)
3. **Lock state** (whether the phone app's "Lock" feature is active)

Everything else Refloat sends (duty cycle, ERPM, current, voltage, a separate
"idle brightness" channel, etc.) is not read by ALCM. This is also why all the
Front/Rear/Taillight strip settings, and per-channel mode/color/speed
settings, have no effect — Floatwheel kits don't have that hardware, so there's nothing
on this side to receive those concepts.

A brightness value only takes effect on ALCM when it *changes* from what was
last reported — a poll reply that just re-confirms the same value won't
overwrite a brightness you changed locally via the board's button.

## Floaty

Confirmed working:
- Enable/disable the headlights by press-and-holding the headlight button in
  the app
- Brightness sliders increase/decrease headlight brightness
- **Note:** at minimum status brightness, the status LEDs remain on (barely)

## Refloat CFG ▸ LEDs (v1.0)

Tested field-by-field against a real board. "No effect" means ALCM ignores
that setting entirely (see "What ALCM actually reads" above).

### General

| Setting | Effect on ALCM |
|---|---|
| **LEDs On** | Enabled: both headlights and status bar on. Disabled: both off. |
| **Headlights On** | No direct effect on the headlights themselves — but see note below. Transitions status LED brightness between the "headlights on" and "headlights off" set points (see Status section). |
| **Headlights Transition** | No effect. ALCM always fades out/in on headlight transitions regardless of this setting. |
| **Direction Transition** | No effect. ALCM always fades out/in on direction change regardless of this setting. |
| **Lights Off When Lifted** | No effect. ALCM always turns lights off when lifted. |
| **Status On Front When Lifted** | No effect. |

> **Note on "Headlights On":** per `lcm.c`, this checkbox does more than the
> name suggests. When it's on, ALCM's headlight brightness is driven by
> **Headlights ▸ Headlights Brightness**; when it's off, ALCM's headlight
> brightness is driven by **Front ▸ Front Brightness** instead (Refloat
> repurposes its "front strip" brightness as ALCM's headlight brightness in
> this state). So "Front Brightness" isn't *always* a no-op — it only takes
> over once "Headlights On" is unchecked. This is confirmed against the
> source but hasn't been independently verified on hardware yet — worth a
> quick test if anyone has the setup.

### Front / Rear / Taillights

No effect from any Front, Rear, or Taillights setting (Mode, Brightness,
Primary/Secondary Color, Speed) — ALCM doesn't have separate front/rear/tail
strips, just one headlight channel and one status bar. The one exception is
Front Brightness under the "Headlights On" condition noted above.

### Headlights

| Setting | Effect on ALCM |
|---|---|
| **Headlights Mode** | No effect |
| **Headlights Brightness** | Controls headlight max brightness (when "Headlights On" is checked — see note above) |
| **Headlights Primary Color** | No effect |
| **Headlights Secondary Color** | No effect |
| **Headlights Speed** | No effect |

### Status

| Setting | Effect on ALCM |
|---|---|
| **Status Brightness (Headlights Off)** | Sets status bar brightness when "Headlights On" is unchecked |
| **Status Brightness (Headlights On)** | Sets status bar brightness when "Headlights On" is checked |

Everything not listed above: no effect.

## Lock feature

Refloat's phone-app "Lock" feature is wired up on ALCM's side. When the app locks the board:

- Headlights are forced off
- The status bar switches to a slow red breathing animation
- Holding the power button while locked sounds a distinct "inhibited input"
  buzzer tone
- Unlocking returns the headlights to their normal brightness

## Known open questions

- Float Control has been reported as working but not independently confirmed
  by anyone who's also checked the source or a board.
- The "Headlights On" / Front Brightness interaction above needs a hardware
  check.
- Only Refloat CFG v1.0 and Floaty have been tested; other LCM-protocol apps
  are unverified.

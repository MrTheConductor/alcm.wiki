# ALCM Battery Display
The ALCM displays the battery level when the board is idle or moving very slowly (~2 MPH). It is normally white LEDs that indicate the battery percentage, with a smooth drop-off curve at the upper end. For example, if the battery is at 75%, the top-most LEDs will be partially illuminated indicating it is half-way between 70% and 80%.

When the battery level approaches 15% (considered low-battery) the indicator will turn yellow and will remain on, even while riding normally. This is intended to get the rider's attention. Below 5%, the indicator will start flashing red, indicating the battery is reaching critically low. Continuing to ride past the critically low threshold will cause pushback and eventual shutdown.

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

**By default, ALCM still uses the battery level reported by the VESC software**, exactly as before — one firmware image works for any pack, the number and type of cells is configured in VESC Tool, and nothing changes for riders who don't touch anything.

As of this branch, that's no longer the *only* option. Riders can optionally patch a chemistry-specific voltage curve — and, separately, load-sag compensation — directly into their `.hex` file before flashing, using a small Python tool. This is a post-build binary patch, not a firmware rebuild: ALCM still ships one image for everyone, patching is entirely opt-in, and an unpatched (or invalidly patched) board falls back to the VESC's own calculation automatically, with no way to brick the gauge.

### Problems With VESC Battery Percentages
Experienced riders will note the VESC battery algorithm is far from perfect. In fact, it seems to be rather conservative and report the battery level is lower than it actually is. It also doesn't seem to average the voltage much, so it may report a low battery under heavy load, then gradually recover as the voltage stabilizes.

The optional curve + load-sag compensation described below exist specifically to address these two complaints for riders willing to configure their pack — the under-reporting comes from the VESC's generic voltage curve not matching the rider's actual cells, and the load-sag comes from not correcting for voltage drop under current draw. Riders who don't configure anything keep the exact behavior described above, unchanged.

### Configuring Your Battery Pack

Located in `tools/battery_lut_patch/` in the repo. Two independent things you can configure:

**1. A voltage curve matched to your actual cells.** `examples/` ships ready-to-use curves transcribed from the original FW firmware's own tables, so if you know your board/cell pairing you likely already have what you need:

| Board | Cell | Curve file | Series count |
| --- | --- | --- | --- |
| PintV, XRV | Sony/Murata VTC6 | `examples/vtc6.json` | 15S |
| GTV | LG P42A | `examples/p42a.json` | 18S |
| ADV | LG P42A | `examples/p42a.json` | 20S |
| ADV | DG40 | `examples/dg40.json` | 20S |
| ADV2 | Samsung 50S | `examples/s50s.json` | 20S |

If your pack doesn't match one of these (different cells, a custom build, a non-standard pack), you can supply your own curve as a simple per-cell voltage/percent JSON or CSV file — see the tool's `README.md` for the format. This is the direct equivalent of what used to require a separate LCM firmware build per pack.

**2. Load-sag (IR-drop) compensation**, using your pack's approximate internal resistance, so a hard hill climb doesn't read as a sudden battery drop that "heals" once you level out. This is a second, independent, optional parameter — see the tool's `README.md` for how to estimate a starting value and how to tell if it needs adjusting up or down. Field-tested on a 15S2P P42A pack: worked very well correcting sag under hard climbs; the one known rough edge is right at the very bottom of the charge curve (see Known Limitations below).

**Steps:**
```sh
cd tools/battery_lut_patch

# Patch your pack's curve (and optionally its resistance) into the stock .hex
python battery_lut_patch.py patch --input ALCM.hex --output ALCM_patched.hex \
    --curve examples/vtc6.json --cell-count 15 --r-int-milliohms 80

# Flash it (needs pyocd - see README.md)
python battery_lut_patch.py flash --input ALCM_patched.hex

# Confirm what's patched in, any time
python battery_lut_patch.py verify --input ALCM_patched.hex

# Or revert to the stock VESC-reported behavior
python battery_lut_patch.py clear --input ALCM_patched.hex --output ALCM_default.hex
```

### Known Limitations
- Load-sag compensation uses a single constant resistance value — it won't perfectly cancel every real-world transient. This shows up most near the very bottom of the charge curve, where the voltage curve is steepest (a small residual, imperfectly-cancelled voltage bump has a much bigger effect on displayed percentage there than it would mid-pack). In practice this can look like a brief upward nudge in the gauge during hard regen braking near empty, self-correcting once the load lets up.
- The same resistance value is used for both discharge and regen braking (opposite current directions) — real packs can differ slightly between the two, which isn't modeled.
- Both the curve and the resistance value are only as good as what's patched in. A wrong cell count or made-up resistance value will produce a worse reading than the stock VESC calculation, not a better one — riders configuring their own pack should use real numbers, not guesses.

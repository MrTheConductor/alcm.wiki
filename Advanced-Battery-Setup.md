# Advanced Battery Setup

**This page is optional.** Your battery gauge works without any of it. It's for riders who want a more accurate reading and are comfortable using a command line and [flashing their board](Installing-ALCM).

## What this does

You can build two things into your copy of the ALCM software before installing it:

1. **A battery curve matched to your cells.** This fixes a gauge that reads low because the motor controller's general estimate doesn't match your actual cells.
2. **Load-sag compensation.** This reduces the gauge drop on a hard hill climb that recovers when you level out.

Each is optional, and they work independently.

## Is it worth it?

**Probably yes**, if you know your exact cells and series count, and the gauge reading bothers you.

**Probably not**, if you aren't sure what's in your pack.

> [!WARNING]
> Wrong numbers make the gauge **worse** than the default. Use your real cell type and series count, not a guess.

If the data is missing or damaged, your board automatically falls back to the default gauge.

## Supported cells

Cell data comes from independent lab-style tests (lygte-info.dk), the original Floatwheel software, or the community.

| File | Cell | Data from |
| --- | --- | --- |
| `examples/vtc6.json` | Sony/Murata VTC6 | lygte-info.dk |
| `examples/p42a.json` | Molicel P42A | lygte-info.dk |
| `examples/p28a.json` | Molicel P28A | lygte-info.dk |
| `examples/s50s.json` | Samsung 50S | Floatwheel |
| `examples/dg40.json` | DG40 | Floatwheel |
| `examples/rs50.json` | Reliance RS50 | Community (unverified) |
| `examples/p45b.json` | Molicel P45B | Community (unverified) |
| `examples/p50b.json` | Molicel P50B | Community (unverified) |

> [!NOTE]
> The P28A, P45B and P50B curves, and the updated VTC6 and P42A data, are in the tool's current version, which is newer than v0.1.1.

## Cell count

You also need your pack's series count, written like "15S". These are the pairings Floatwheel's own software has used. Check that yours matches before relying on one, since a custom pack can differ.

| Board | Cell | Series count |
| --- | --- | --- |
| Pint V, XRV | VTC6 | 15S |
| GTV | P42A | 18S |
| ADV | P42A | 20S |
| ADV | DG40 | 20S |
| ADV2 | 50S | 20S |
| Atom | RS50 | 22S |

Being listed here doesn't mean ALCM has been tested on that board. See [Compatibility](Home#compatibility).

## How to do it

Set up the tools first by following [Installing ALCM](Installing-ALCM). Then, from the `tools/battery_lut_patch` folder:

```sh
# Build your curve into the ALCM file (this example: VTC6 cells, 15S)
python battery_lut_patch.py patch --input ALCM.hex --output ALCM_patched.hex --curve examples/vtc6.json --cell-count 15

# Check what was built in
python battery_lut_patch.py verify --input ALCM_patched.hex

# Install it
python battery_lut_patch.py flash --input ALCM_patched.hex
```

To add load-sag compensation, add `--r-int-milliohms` followed by your pack's resistance to the `patch` command. To go back to the default gauge, install a standard ALCM file, or use the tool's `clear` command.

The [tool's full guide](https://github.com/MrTheConductor/alcm/tree/main/tools/battery_lut_patch) covers estimating and tuning that resistance, making a curve for other cells, and more.

Each new ALCM version is a fresh file, so you'll need to repeat these steps whenever you update.

## Known limitations

- **Near empty:** load-sag compensation uses one fixed value, so it can't cancel every change perfectly. This shows most near empty, where the gauge may nudge upward briefly during hard braking and then settle.
- **Aging:** battery resistance rises as a pack ages, so a value that worked well at first may need raising later.

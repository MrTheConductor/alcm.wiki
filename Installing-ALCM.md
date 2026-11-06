# Installing ALCM

This page covers installing ALCM on your board's light control module (LCM), and updating it later. Installing is also called "flashing".

To see the process first, watch this video guide: [Floatwheel LCM Firmware Update Guide](https://www.youtube.com/watch?v=HjifFrMBG-E) by Sandwich63. It covers Floatwheel LCMs in general, so use the ALCM file from Step 1 below. For more on opening your board and connecting to the LCM, see the [Floatwheel LCM post on pev.dev](https://pev.dev/t/floatwheel-lcm-adv-gtv-xrv-pintv/1024), which is about the community firmware but covers the same hardware.

> [!CAUTION]
> You install ALCM at your own risk. Installing replaces the software on your LCM, and you'll be working inside your board. **Flashing erases the old software first, so your board won't work until a flash succeeds.** If you aren't comfortable with that, ask someone experienced to help.

## What you need

- A Windows or Mac computer
- An **ST-Link/V2** programmer, a small USB device, plus wires to connect it to the LCM. Both the official one and inexpensive clones work
- Python and pyOCD, covered in Step 2
- The ALCM files, covered in Step 1

## Step 1: Get the files

1. Go to the [Releases page](https://github.com/MrTheConductor/alcm/releases) and download the `.hex` file from the newest version, such as `ALCM_v0.1.1.hex`. The same file works for any battery pack.
2. On the [project's main page](https://github.com/MrTheConductor/alcm), choose **Code**, then **Download ZIP**, and unzip it. This has the flashing tool, in the `tools/battery_lut_patch` folder.
3. Copy your `.hex` file into that `tools/battery_lut_patch` folder.

## Step 2: Set up your computer

### Windows

1. Install the [ST-Link USB drivers](https://www.st.com/en/development-tools/stsw-link004.html).
2. Install [Python](https://www.python.org/downloads/). I use Python 3.13. During setup, choose the option to add Python to your PATH.
3. Open Command Prompt and run:

```sh
python -m pip install --upgrade pyocd==0.34.3
```

### Mac

> [!NOTE]
> These steps are adapted from Antibrot's guide to flashing community LCM firmware from a Mac. They haven't been tested with ALCM's flashing tool yet. If you try them, please let me know how it goes.

1. Install [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html), choosing the Mac version. The Windows ST-Link installer won't work on a Mac.
2. Plug in your ST-Link, open STM32CubeProgrammer and click the refresh icon next to **Serial number** at the top right. If you see a serial number, your Mac has found the ST-Link. You can leave the program open.
3. Install the macOS version of [Python](https://www.python.org/downloads/). Antibrot used Python 3.13.5.
4. Open Terminal and run:

```sh
python3 -m pip install --upgrade pyocd==0.35.1
```

## Step 3: Connect your board

Connect the ST-Link to the LCM, then plug the ST-Link into your computer. The [wiring section of the video](https://youtu.be/HjifFrMBG-E?t=410) shows how.

## Step 4: Install

1. Open a command window in the `tools/battery_lut_patch` folder. On a Mac, you can right-click the folder and choose **New Terminal at Folder**.
2. **Press and hold the board's power button.** The board needs power during flashing, so keep holding until the flash finishes.
3. Run this command, using your file's name. On a Mac, use `python3` instead of `python`.

```sh
python battery_lut_patch.py flash --input ALCM_v0.1.1.hex
```

The tool erases the old software and then installs the new version. It's finished when the progress bar reaches 100% with no errors. Don't let go of the button or disconnect anything before then.

### If it doesn't work

It's safe to try again as many times as you need. Your board won't work until a flash succeeds, so keep going until one does.

- **The flash fails right away:** check that you're holding the power button and that the ST-Link is connected.
- **The progress bar stops at a different percentage each time:** check your wire connections. Long wires can cause this, so if yours are about 50 cm or longer, try shorter ones.
- **"pyocd not found":** Python can't find pyOCD. Repeat Step 2, using the version shown there for your computer.

## Step 5: Check that it worked

1. Disconnect the ST-Link and put your board back together.
2. Tap the power button. You should see the startup animation, followed by a chirp.
3. Click once. The lights should turn off, then click again to turn them back on.

If it doesn't start, see [Troubleshooting](Troubleshooting).

## Updating to a new version

Repeat these steps with the new `.hex` file. Check the [Release Notes](Release-Notes) first to see what changed.

Installing an update keeps your settings, with one exception: an update that changes how settings are stored resets them to their defaults one time. The update after v0.1.1 is one of these. Your board then works normally, and you can set your preferences again in [Settings Mode](Settings-Mode).

If you use a [custom battery setup](Advanced-Battery-Setup), repeat that too, since each new version is a fresh file.

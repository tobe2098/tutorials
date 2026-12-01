# Controlling battery charge thresholds on modern Alienware laptops

This tutorial limits how far an Alienware laptop's battery charges, which helps the battery last when the laptop is plugged in most of the time.

## How it works

The charge limit is set in the BIOS, not by the operating system. The battery charges only while its level is **below** the threshold you set. Once it reaches the threshold, charging stops and the battery stays there. It does not discharge and charge back and forth around the threshold.

## Steps

1. Reboot and press F2 to open the BIOS setup.
2. Find the battery charge settings (under *Power* or *Battery Configuration*, depending on the model).
3. Choose a custom charge option and set the threshold, for example 60 %.
4. Save and exit.

## Important

- The threshold only takes effect once the battery level is below it. If the battery is at 80 % and the threshold is 60 %, it will not charge until it drops below 60 %. Let it discharge below the threshold first, then plug it in.
- Other tools (vendor utilities in Windows, or Linux tools) did not work on the author's machine. Setting the BIOS value was the only method that worked.
- Choose a threshold you can live with. Lower values reduce wear but limit how long the laptop runs on battery.

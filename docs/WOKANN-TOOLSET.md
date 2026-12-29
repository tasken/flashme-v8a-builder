# Wokann DS firmware toolset

Wokann projects for DS and DS Lite system firmware.

## Image inspection and research

| Project | What it does | Limits |
| --- | --- | --- |
| [dsfwtool](https://github.com/Wokann/dsfwtool) | Shows a firmware image's layout (`dsfwtool -i image.bin`), and extracts, compresses, encrypts and assembles its parts. | Works on files only. It does not flash a console. |
| [dsofw](https://github.com/Wokann/dsofw) | C reconstruction of the original Nintendo, iQue and Korean firmware, with symbol maps in `syms/`. Use it to check addresses and original behavior before changing a patch. | Research project, not a flasher. |
| [dscfw](https://github.com/Wokann/dscfw) | Rebuilds the historical FlashMe versions and the DS Lite TV-out firmware from your dumps. | Needs the matching original firmware. |
| [armips](https://github.com/Wokann/armips) | ARM/MIPS assembler. The firmware sources need its `flashme-arm-immediate-encoding` branch. | Build dependency. |
| [ndstool](https://github.com/Wokann/ndstool) | Packages NDS ROMs. | Does not handle firmware. |

## Firmware editing and flashing

| Project | What it does | Limits |
| --- | --- | --- |
| [CFW-Suite `fwManager`](https://github.com/Wokann/CFW-Suite/tree/extend/fwManager) | DS homebrew that writes a firmware image from the flashcart to the console and reads each page back. Use it to restore a full dump. | Can brick the console. Needs SL1 shorted during the write. Does not run in DSi or 3DS mode. |
| [CFW-Suite `guiTool`](https://github.com/Wokann/CFW-Suite/tree/extend/guiTool) | Extracts and reinserts the firmware menu data, for text changes. | Does not flash. |
| [CFW-Suite `FlashMeInjector`](https://github.com/Wokann/CFW-Suite/tree/extend/FlashMeInjector) | Meant to put a custom image into a FlashMe installer. | Do not use it: the image copy is commented out, and the code clears the target area instead. |
| [superfw-nds-flasher-tool](https://github.com/Wokann/superfw-nds-flasher-tool) | Dumps and flashes SuperCard firmware. | For the flashcart, not the console. |

## Restoring a full dump

1. Keep a separate dump for each console, and never swap them. Each holds its own console's calibration and settings.
2. Check the dump's layout with `dsfwtool -i <dump.bin>`.
3. Copy it to the flashcart and select it in [`fwManager`](https://github.com/Wokann/CFW-Suite/releases/latest).
4. Follow the on-screen steps. Keep SL1 shorted and the power stable until the write ends.

## fwManager safety details

From `fwManager/arm9/source/main.c` and `fwManager/arm7/source/main.c` on the `extend` branch:

- It accepts images from 0x3FE00 to 0x80000 bytes, and picks a 256 KiB or 512 KiB write from the image's console-type byte.
- By default it keeps the console's Wi-Fi calibration, Wi-Fi settings and user settings.
- `Flash Complete Firmware` writes the whole image. Use it only with a dump from the same console.
- It shows the source and target console types but does not refuse a mismatch, and it does not check the boot CRC. Check the model, region and image size yourself.
- Reading pages back does not protect against a wrong image or a power loss.

## Relationship to this builder

This repository builds FlashMe installers and firmware images, and cannot restore a full dump.

The images in `out/firmware/` lack your console's own data. To flash one, keep `fwManager`'s default `Reserve old ...` options. Never use `Flash Complete Firmware` with them: it breaks Wi-Fi.

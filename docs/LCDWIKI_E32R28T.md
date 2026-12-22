# LCDWIKI E32R28T target

This target is for the board marked `2.8" LCD Display ESP32-32E 240x320 Resistance Touch`, with USB-C, microSD, speaker connector, RGB LED, and an ESP32-WROOM-32E module. The board in this lab reports an ESP32-D0WD-V3 and 4 MB flash through its CH340 USB serial bridge. A USB-A-to-C data path works; the tested USB-C-to-C path did not enumerate.

Build flag: `MARAUDER_LCDWIKI_E32R28T`. Arduino target: `esp32:esp32:d32:PartitionScheme=min_spiffs`, Arduino-ESP32 2.0.11. TFT_eSPI setup: `User_Setup_cyd_micro.h`.

For a local build, install the dependencies used by `.github/workflows/build_parallel.yml` (including XPT2046_Touchscreen v1.4 and NimBLE-Arduino 2.3.8), select `User_Setup_cyd_micro.h` in TFT_eSPI, then apply the board-specific pressure patch to the XPT2046 library:

```sh
git -C path/to/XPT2046_Touchscreen apply /absolute/path/to/docs/lcdwiki-xpt2046-pressure.patch
arduino-cli compile --fqbn esp32:esp32:d32:PartitionScheme=min_spiffs \
  --build-property 'compiler.cpp.extra_flags=-DMARAUDER_LCDWIKI_E32R28T' \
  --libraries path/to/local-libraries --build-path path/to/build esp32_marauder
```

The CI matrix applies the same patch for this target and adds the upstream `-zmuldefs` linker flag to Arduino-ESP32's `platform.txt`. Local builds need that flag too, as documented in the workflow. The image fits the board's existing 0x1e0000-byte app slot (about 94% used). App-only flashing is at offset `0x10000` on the tested board; inspect another board's partition table before using that offset.

The board shares the existing CYD profile's LCD, touch, and SD pins. The named target reuses those settings while correcting the RGB red LED pin and removing the unfitted GPS feature. It does **not** imply that a generic CYD binary is interchangeable with this board.

| Function | GPIO |
| --- | ---: |
| ILI9341 CS / DC / SCK / MOSI / MISO | 15 / 2 / 14 / 13 / 12 |
| Backlight, active high | 21 |
| XPT2046 CS / IRQ / SCK / MOSI / MISO | 33 / 36 / 25 / 32 / 39 |
| microSD CS / SCK / MOSI / MISO | 5 / 18 / 23 / 19 |
| RGB red / green / blue, active low | 22 / 16 / 17 |
| Battery ADC | 34 |

Pin assignments are from the [LCDWIKI E32R28T demo instructions](https://www.lcdwiki.com/res/E32R28T/2.8inch_E32R28T_E32N28T_ESP32-32E_Demo_Instructions.pdf). The RGB pin is different from the CYD profile's GPIO4. GPS is not fitted to the photographed board; adding a GPS module needs a separately checked UART/pin allocation.

Before the first flash, make a complete 4 MB backup and retain its SHA-256. The lab board's factory image is stored outside this Git repository at `../.local-backups/factory-2026-12-22-4mb.bin`. The read-only backup command is:

```sh
esptool.py --port /dev/cu.usbserial-110 --baud 115200 read-flash 0x0 0x400000 ../.local-backups/factory-2026-12-22-4mb.bin
```

The first v1.22.0 image was flashed on 22 December 2026. The board booted and printed the version over serial. The factory backup is private because flash contents can include saved wireless settings.

For the LCDWIKI board, `Display.cpp` polls the touch controller without depending on its IRQ line and requires a stable contact for 35 ms. `docs/lcdwiki-xpt2046-pressure.patch` lowers the XPT2046 press threshold from 400 to 300 for this target only; 150 produced phantom presses on the physical board. Apply the patch to XPT2046_Touchscreen v1.4 before building; both CI workflows do this for the LCDWIKI target. A two-point calibration is available in **Settings > Calibrate Touch**. Tap the top-left and bottom-right crosses; the result is saved in NVS. The owner confirmed that the 300 threshold with stable-contact filtering registers light taps and stops the phantom presses on the physical board.

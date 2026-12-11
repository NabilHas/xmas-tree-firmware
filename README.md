# Christmas tree firmware

Firmware files for the 3D-printed Christmas tree (ESP32-S3, 4 MB flash): lights on base, tree and star,
music from an SD card, touch pads, a small display, and a web page served by the tree.

This repository holds the built files. Trees fetch their updates from the newest release
here.

## Where to start

| You want to | Read |
|---|---|
| Put the firmware on a tree for the first time (one flash over USB) | Ask the maker for the install guide |
| Update a tree that already has it | Nothing to download: on the tree's page, **Config** tab, **Firmware update**, **Check for updates** |
| Use the tree | [User manual (PDF)](https://one-more-led.github.io/xmas-tree/manual.pdf). On the tree: **Config** tab, **User manual** |
| See what changed in each version | [Release notes](https://one-more-led.github.io/xmas-tree/CHANGELOG.html), or the notes of each [release](../../releases) |

## The flashing tool

Espressif's `esptool.exe` for Windows (version 5.7.0, unchanged, GPL):
https://github.com/one-more-led/xmas-tree-firmware/releases/download/tools/esptool.exe

## The files of the newest version

Always at the same addresses:

- https://github.com/one-more-led/xmas-tree-firmware/releases/latest/download/firmware.bin
- https://github.com/one-more-led/xmas-tree-firmware/releases/latest/download/partitions.bin
- https://github.com/one-more-led/xmas-tree-firmware/releases/latest/download/boot_app0.bin
- https://github.com/one-more-led/xmas-tree-firmware/releases/latest/download/full-install.bin (the whole flash in
  one file, for a chip that was never programmed)
- https://github.com/one-more-led/xmas-tree-firmware/releases/latest/download/latest.json (version, size and
  SHA-256 of `firmware.bin`; this is what a tree reads when it checks for updates)

A first flash over USB needs the first three. An update over Wi-Fi uses `firmware.bin` only, and the tree
fetches it by itself.

## Problems and ideas

Open an issue in this repository: [Issues](../../issues). Say which version the tree runs (Config tab,
About) and what you saw.

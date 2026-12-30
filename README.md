[English](README.md) | [Español](README.es.md) | [中文](README.zh.md) | [Русский](README.ru.md)

# Cheip OS on my realme Pad RMP2103

I have Cheip OS running on my realme Pad RMP2103 (MediaTek MT6768). This
repository is my work notebook for the port: the summary, the progress log,
the kernel patches, the DTS, the scripts, the reports, the photos and the
folder `devices/realme-rmp2103/`, which is what I send to the Cheip OS pull
request.

- Official repository: https://github.com/cheipstudio-cmyk/cheip-os
- My fork: https://github.com/vicentolabs/cheip-os, branch `realme-rmp2103-port`
- Open pull request (E120a-c): https://github.com/cheipstudio-cmyk/cheip-os/pull/538
- Previous pull request, already merged (E1-E119): https://github.com/cheipstudio-cmyk/cheip-os/pull/325
- Maintainer: vicentolabs

Every time I publish progress in the pull request, I also update
`devices/realme-rmp2103/` in this repository.

## The tablet

| | |
|---|---|
| Model | realme Pad RMP2103 (LTE) |
| Product | RMP2103EEA (Europe, EUEX) |
| Device name | RE54C1L1 |
| SoC | MediaTek MT8786V/CA, MT6768 platform |
| CPU and GPU | 2x Cortex-A75 + 6x Cortex-A55 / Mali-G52 MC2 with Panfrost |
| RAM and storage | 4 GB / 64 GB eMMC |
| Screen | 10.4 inch, 1200 x 2000 at 60 Hz |
| Panel | Himax HX83 (`hx83_hdp_dsi_vdo_txd`), video mode |
| Touch | Himax HX83102E on SPI2 |
| Charger and USB PD | SGM41510 on i2c5 0x6b, WT6670F on i2c7 0x37 |
| PMIC | mt6358 |
| Wi-Fi and Bluetooth | MediaTek MT6631 |
| Original system | Android 11, build `RMP2103_11_A.18`, kernel 4.14.186 |
| Bootloader | Unlocked, with Magisk v31.1 on a patched `boot` |

I read these values from the tablet with root and adb on 13 and 14 December.
The postmarketOS codename is `realme-rmp2103`; on 30 December I could not
confirm it with `adb shell getprop ro.product.device` because the tablet was
not connected.

## What works

This is what I saw and tested on this tablet with Cheip OS 0.6.42:

- Boot: mainline Linux kernel 7.4.0-rc6-next in the `boot` partition, started
  directly by `lk`, without lk2nd.
- Display: Himax HX83 panel at 1200x2000 and 60 Hz.
- Backlight: panel DCS commands 0x51 and 0x52 with the Android 11 LUT, plus
  the stock off and on sequences.
- Shell: cheip-shell 0.6.42 with `linuxkms-femtovg` on the GPU, CPU in
  `performance` and GPU fixed at 950 MHz.
- Touch: both axes inverted in the DTS (`touchscreen-inverted-x` and
  `touchscreen-inverted-y`).
- Volume and power keys through evdev.
- Landscape by default with a simulated IIO accelerometer fixed at 90 degrees;
  the "Auto-rotate screen" switch works as a manual change.
- USB networking: ACM and ECM gadget over configfs, ping over IPv6 link-local
  and SSH to Dropbear.
- Camera probe: both sensors, the CSI-2 PHYs, seninf and CAMSV probe (E120c);
  `/dev/media0`, `/dev/video0` and `/dev/video1` exist.

## What is missing

- Wi-Fi and Bluetooth (MT6631): the vendor drivers, NetworkManager 1.58.1 and
  BlueZ 5.88 work and I reported Wi-Fi and Bluetooth OK, but the logs show no
  real WPA connection and no real pairing.
- Cameras: capture. Both sensors, the CSI-2 PHY, seninf and CAMSV probe
  and `/dev/video0` and `/dev/video1` exist (E120c); libcamera is missing.
- Audio: the soundcard `mt6768-sound` registers with the mt6358 codec (3 playback and 4 capture PCM devices, E121), but there is no sound output yet. The four aw881xx amps on i2c6 read chip ID 0x1806 and mainline aw88166 expects 0x2066, so they do not bind.
- Charging (SGM41510 and WT6670F).
- Suspend.
- Real auto-rotation: the sensors sit behind the MediaTek SCP sensor hub,
  with proprietary firmware and no mainline driver.
- Asynchronous page flip in the shell (E113): not confirmed.
- Standard install from `install.json` with the system image, not tested end
  to end.
- Fingerprint: this tablet has no reader.

## Progress log

- [`devices/realme-rmp2103/progreso.md`](devices/realme-rmp2103/progreso.md):
  summary by phases. What I tried, what happened, what failed and what is left.
- [`devices/realme-rmp2103/experimentos.md`](devices/realme-rmp2103/experimentos.md):
  one row per experiment, from E1 to E121.
- [`devices/realme-rmp2103/reportes/`](devices/realme-rmp2103/reportes/):
  one report per experiment from E71.
- [`devices/realme-rmp2103/device.json`](devices/realme-rmp2103/device.json):
  device card with `works` and `missing`.

In short: E1 to E36 brought boot, console, eMMC, watchdog and the rootfs in
`cache`. E71 to E92 turned on the display and the DCS backlight. E93 to E112
put the shell on the GPU and made touch work well. E116 fixed the black screen
(the DCS backlight was missing in patch 0004). E118 to E120c found the two
camera sensors and added PHY, seninf and CAMSV. E121 added the audio
soundcard (AFE + mt6358) and probed the aw881xx amps.

## Photos

![Kernel boot console on the tablet](devices/realme-rmp2103/evidencias/2026-12-27-consola-arranque.jpg)

Mainline kernel boot console on the tablet (27 December).

![Cheip OS welcome screen](devices/realme-rmp2103/evidencias/2026-12-28-cheip-os-bienvenida.jpg)

Cheip OS welcome screen in portrait, 1200x2000 (28 December).

![Linux boot console](devices/realme-rmp2103/evidencias/2026-12-28-consola-arranque-linux.jpg)

Linux boot console on the panel, with the USB-C cable connected (28 December).

The copies are rotated so the text reads upright. The originals were not
changed. The hashes and details are in
[`devices/realme-rmp2103/evidencias/README.md`](devices/realme-rmp2103/evidencias/README.md).

## Install

These are the steps I ran on my tablet. Before you start, keep the stock
`boot` and `cache` images safe: they are overwritten and without them there is
no way back to Android. Risk: if you flash a wrong image or one that `lk`
does not accept, the tablet will not boot until you write the stock `boot`
again with fastboot. This tablet has no lk2nd.

1. Unlock the bootloader and save the stock `boot` and `cache` images.
2. `adb reboot bootloader`
3. `fastboot flash boot boot.img`
4. `fastboot flash cache cache.img`
   In my tests this was a 400 MB ext4 image with the Alpine/Cheip aarch64
   rootfs and cheip-shell, built locally. The "Port images" workflow in the
   cloud does not build the aarch64 Cheip packages yet.
5. `fastboot reboot`

To go back to Android, flash the stock images:

```sh
fastboot flash boot stock-boot.img
fastboot flash cache stock-cache.img
fastboot reboot
```

The `userdata` install in `install.json`
(`fastboot flash userdata realme-rmp2103.img`) is not tested end to end. I
keep it as the standard install for later.

## Kernel

Mainline kernel from https://github.com/mt6768-mainline/linux, pinned to
commit `3691632d783d102dda1b201378ad84b2cc276d45` (branch `cleanup`, 7.4.0-rc6).
The tarball of that commit has sha512
`b741a3ff56b45f6f818be7f0cacab50f20dd3ffe637d6392731094dab06b212173dad337a65d11100b318df564b014deca024327fc5e9a43c6cbc037f74dad54`.
`build.sh` checks it before building and the boot image is called `boot.img`.
Details are in
[`devices/realme-rmp2103/kernel/README.md`](devices/realme-rmp2103/kernel/README.md).

## Layout

| Path | Content |
|---|---|
| `devices/realme-rmp2103/` | Mirror of the device folder that goes in the pull request |
| `devices/realme-rmp2103/README.md` | Device README with status and install |
| `devices/realme-rmp2103/progreso.md` | Summary by phases |
| `devices/realme-rmp2103/experimentos.md` | One row per experiment, E1 to E121 |
| `devices/realme-rmp2103/reportes/` | One report per experiment from E71 |
| `devices/realme-rmp2103/kernel/` | Patches 0001 to 0012, config and `config-additions` |
| `devices/realme-rmp2103/evidencias/` | Tablet photos with their hashes |
| `devices/realme-rmp2103/device.json` | Device card |
| `devices/realme-rmp2103/install.json` | Steps for the web installer |

## License

GPL-3.0-or-later, the same as Cheip OS. See [`LICENSE`](LICENSE).

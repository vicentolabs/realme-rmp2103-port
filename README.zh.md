[English](README.md) | [Español](README.es.md) | [中文](README.zh.md) | [Русский](README.ru.md)

# 我的 realme Pad RMP2103 上的 Cheip OS

我在我的 realme Pad RMP2103（MediaTek MT6768）上运行着 Cheip OS。这个仓库是
移植工作的工作笔记本：总结、进度记录、内核补丁、DTS、脚本、报告、照片，以及
`devices/realme-rmp2103/` 文件夹，这个文件夹就是我发给 Cheip OS pull request
的内容。

- 官方仓库：https://github.com/cheipstudio-cmyk/cheip-os
- 我的 fork：https://github.com/vicentolabs/cheip-os，分支 `realme-rmp2103-port`
- 打开的 pull request（E120a-c）：https://github.com/cheipstudio-cmyk/cheip-os/pull/538
- 之前的 pull request，已合并（E1-E119）：https://github.com/cheipstudio-cmyk/cheip-os/pull/325
- 维护者：vicentolabs

每次我在 pull request 里发布进展时，也会更新这个仓库里的
`devices/realme-rmp2103/`。

## 这台平板

| | |
|---|---|
| 型号 | realme Pad RMP2103（LTE） |
| 产品 | RMP2103EEA（欧洲，EUEX） |
| 设备名 | RE54C1L1 |
| SoC | MediaTek MT8786V/CA，MT6768 平台 |
| CPU 和 GPU | 2x Cortex-A75 + 6x Cortex-A55 / Mali-G52 MC2，使用 Panfrost |
| 内存和存储 | 4 GB / 64 GB eMMC |
| 屏幕 | 10.4 英寸，1200 x 2000，60 Hz |
| 面板 | Himax HX83（`hx83_hdp_dsi_vdo_txd`），video 模式 |
| 触摸 | Himax HX83102E，SPI2 |
| 充电和 USB PD | SGM41510 在 i2c5 0x6b，WT6670F 在 i2c7 0x37 |
| PMIC | mt6358 |
| Wi-Fi 和蓝牙 | MediaTek MT6631 |
| 原系统 | Android 11，版本 `RMP2103_11_A.18`，内核 4.14.186 |
| 引导加载程序 | 已解锁，在打过补丁的 `boot` 上有 Magisk v31.1 |

这些数据是我在 12 月 13 日和 14 日从平板用 root 和 adb 读到的。
postmarketOS 的 codename 是 `realme-rmp2103`；12 月 30 日我没能用
`adb shell getprop ro.product.device` 确认它，因为平板没有连接。

## 可用的功能

这是我在平板上用 Cheip OS 0.6.42 实际看到并测试过的：

- 启动：主线 Linux 内核 7.4.0-rc6-next 在 `boot` 分区，由 `lk` 直接启动，
  没有 lk2nd。
- 屏幕：Himax HX83 面板，1200x2000，60 Hz。
- 亮度：面板 DCS 命令 0x51 和 0x52，使用 Android 11 的 LUT，以及原厂的关屏和
  开屏序列。
- Shell：cheip-shell 0.6.42，`linuxkms-femtovg` 在 GPU 上渲染，CPU 为
  `performance`，GPU 固定 950 MHz。
- 触摸：在 DTS 里把两个轴都反转（`touchscreen-inverted-x` 和
  `touchscreen-inverted-y`）。
- 音量和电源键通过 evdev 工作。
- 默认横屏，用一个固定在 90 度的模拟 IIO 加速度计；"Auto-rotate screen"
  开关作为手动切换。
- USB 网络：configfs 上的 ACM 和 ECM gadget，IPv6 link-local ping 通，
  SSH 能到 Dropbear。
- 摄像头探测：两个传感器、CSI-2 PHY、seninf 和 CAMSV 都能 probe（E120c）；
  `/dev/media0`、`/dev/video0` 和 `/dev/video1` 存在。

## 还缺的功能

- Wi-Fi 和蓝牙（MT6631）：厂商驱动、NetworkManager 1.58.1 和 BlueZ 5.88
  都能工作，我也说过 Wi-Fi 和蓝牙没问题，但日志里没有真正的 WPA 连接和
  配对。
- 摄像头：拍照。传感器、CSI-2 PHY、seninf 和 CAMSV 都能 probe，
  `/dev/video0` 和 `/dev/video1` 存在（E120c）；缺 libcamera。
- 音频：声卡 `mt6768-sound` 已用 mt6358 codec 注册（3 个播放和 4 个采集 PCM 设备，E121），但还没有声音输出。i2c6 上的四个 aw881xx 功放读出芯片 ID 0x1806，主线 aw88166 驱动要求 0x2066，所以无法绑定。
- 充电（SGM41510 和 WT6670F）。
- 休眠。
- 真正的自动旋转：传感器在 MediaTek SCP sensor hub 后面，有专有固件，
  没有主线驱动。
- Shell 的异步 page flip（E113）：未确认。
- `install.json` 的标准安装（带系统镜像），没有从头到尾测试过。
- 指纹：这台平板没有指纹读取器。

## 进度记录

- [`devices/realme-rmp2103/progreso.md`](devices/realme-rmp2103/progreso.md)：
  按阶段总结。我试了什么、发生了什么、什么失败了、还剩下什么。
- [`devices/realme-rmp2103/experimentos.md`](devices/realme-rmp2103/experimentos.md)：
  每个实验一行，从 E1 到 E121。
- [`devices/realme-rmp2103/reportes/`](devices/realme-rmp2103/reportes/)：
  从 E71 开始每个实验一份报告。
- [`devices/realme-rmp2103/device.json`](devices/realme-rmp2103/device.json)：
  设备卡片，含 `works` 和 `missing`。

简单说：E1 到 E36 完成了启动、控制台、eMMC、watchdog 和 `cache` 里的
rootfs。E71 到 E92 点亮了屏幕和 DCS 亮度。E93 到 E112 让 shell 跑在 GPU 上，
并把触摸调好。E116 修好了黑屏（补丁 0004 缺少 DCS 亮度）。E118 到 E120c
找到了两个摄像头传感器，并加入了 PHY、seninf 和 CAMSV。E121 加入了音频
声卡（AFE + mt6358），并探测了 aw881xx 功放。

## 照片

![平板上的内核启动控制台](devices/realme-rmp2103/evidencias/2026-12-27-consola-arranque.jpg)

平板上的主线内核启动控制台（12 月 27 日）。

![Cheip OS 欢迎屏幕](devices/realme-rmp2103/evidencias/2026-12-28-cheip-os-bienvenida.jpg)

竖屏的 Cheip OS 欢迎屏幕，1200x2000（12 月 28 日）。

![Linux 启动控制台](devices/realme-rmp2103/evidencias/2026-12-28-consola-arranque-linux.jpg)

面板上的 Linux 启动控制台，插着 USB-C 线（12 月 28 日）。

副本已旋转，让文字正向可读。原图没有改动。哈希和细节在
[`devices/realme-rmp2103/evidencias/README.md`](devices/realme-rmp2103/evidencias/README.md)。

## 安装

这些是我在自己平板上执行过的步骤。开始之前，把原厂的 `boot` 和 `cache`
镜像保存在安全的地方：它们会被覆盖，没有它们就回不到 Android。风险：如果刷错
镜像，或者 `lk` 不接受某个镜像，平板就无法启动，直到你用 fastboot 重新写入
原厂 `boot`。这台平板没有 lk2nd。

1. 解锁引导加载程序，保存原厂 `boot` 和 `cache` 镜像。
2. `adb reboot bootloader`
3. `fastboot flash boot boot.img`
4. `fastboot flash cache cache.img`
   在我的测试里，这是一个 400 MB 的 ext4 镜像，里面是 Alpine/Cheip aarch64
   rootfs 和 cheip-shell，在本地构建。云端的 "Port images" workflow 还不能
   构建 aarch64 的 Cheip 软件包。
5. `fastboot reboot`

要回到 Android，刷入原厂镜像：

```sh
fastboot flash boot stock-boot.img
fastboot flash cache stock-cache.img
fastboot reboot
```

`install.json` 里的 `userdata` 安装
（`fastboot flash userdata realme-rmp2103.img`）没有从头到尾测试过。
我先把它留作以后的标准安装。

## 内核

主线内核来自 https://github.com/mt6768-mainline/linux，固定在提交
`3691632d783d102dda1b201378ad84b2cc276d45`（分支 `cleanup`，7.4.0-rc6）。
该提交的 tarball 的 sha512 是
`b741a3ff56b45f6f818be7f0cacab50f20dd3ffe637d6392731094dab06b212173dad337a65d11100b318df564b014deca024327fc5e9a43c6cbc037f74dad54`。
`build.sh` 在编译前会校验它，启动镜像叫 `boot.img`。细节在
[`devices/realme-rmp2103/kernel/README.md`](devices/realme-rmp2103/kernel/README.md)。

## 目录结构

| 路径 | 内容 |
|---|---|
| `devices/realme-rmp2103/` | pull request 里设备文件夹的镜像 |
| `devices/realme-rmp2103/README.md` | 设备 README，含状态和安装 |
| `devices/realme-rmp2103/progreso.md` | 按阶段总结 |
| `devices/realme-rmp2103/experimentos.md` | 每个实验一行，E1 到 E121 |
| `devices/realme-rmp2103/reportes/` | 从 E71 开始每个实验一份报告 |
| `devices/realme-rmp2103/kernel/` | 补丁 0001 到 0012、config 和 `config-additions` |
| `devices/realme-rmp2103/evidencias/` | 平板照片和它们的哈希 |
| `devices/realme-rmp2103/device.json` | 设备卡片 |
| `devices/realme-rmp2103/install.json` | 网页安装器的步骤 |

## 许可证

GPL-3.0-or-later，与 Cheip OS 相同。见 [`LICENSE`](LICENSE)。

[English](README.md) | [Español](README.es.md) | [中文](README.zh.md) | [Русский](README.ru.md)

# Cheip OS на моём realme Pad RMP2103

У меня работает Cheip OS на realme Pad RMP2103 (MediaTek MT6768). Этот
репозиторий - мой рабочий блокнот по порту: сводка, журнал прогресса,
патчи ядра, DTS, скрипты, отчёты, фотографии и папка `devices/realme-rmp2103/`,
которую я отправляю в pull request Cheip OS.

- Официальный репозиторий: https://github.com/cheipstudio-cmyk/cheip-os
- Мой форк: https://github.com/vicentolabs/cheip-os, ветка `realme-rmp2103-port`
- Открытый pull request (E120a-c): https://github.com/cheipstudio-cmyk/cheip-os/pull/538
- Предыдущий pull request, уже смержен (E1-E119): https://github.com/cheipstudio-cmyk/cheip-os/pull/325
- Мейнтейнер: vicentolabs

Каждый раз, когда я публикую прогресс в pull request, я также обновляю
`devices/realme-rmp2103/` в этом репозитории.

## Планшет

| | |
|---|---|
| Модель | realme Pad RMP2103 (LTE) |
| Продукт | RMP2103EEA (Европа, EUEX) |
| Имя устройства | RE54C1L1 |
| SoC | MediaTek MT8786V/CA, платформа MT6768 |
| CPU и GPU | 2x Cortex-A75 + 6x Cortex-A55 / Mali-G52 MC2 с Panfrost |
| ОЗУ и память | 4 GB / 64 GB eMMC |
| Экран | 10,4 дюйма, 1200 x 2000 при 60 Hz |
| Панель | Himax HX83 (`hx83_hdp_dsi_vdo_txd`), video-режим |
| Тачскрин | Himax HX83102E на SPI2 |
| Зарядка и USB PD | SGM41510 на i2c5 0x6b, WT6670F на i2c7 0x37 |
| PMIC | mt6358 |
| Wi-Fi и Bluetooth | MediaTek MT6631 |
| Исходная система | Android 11, сборка `RMP2103_11_A.18`, ядро 4.14.186 |
| Загрузчик | Разблокирован, Magisk v31.1 на пропатченном `boot` |

Эти данные я прочитал с планшета через root и adb 13 и 14 декабря.
Кодовое имя postmarketOS - `realme-rmp2103`; 30 декабря я не смог
подтвердить его через `adb shell getprop ro.product.device`, потому что
планшет не был подключён.

## Что работает

Это то, что я видел и проверил на этом планшете с Cheip OS 0.6.42:

- Загрузка: ядро mainline Linux 7.4.0-rc6-next в разделе `boot`, запуск
  напрямую через `lk`, без lk2nd.
- Экран: панель Himax HX83, 1200x2000 и 60 Hz.
- Подсветка: команды DCS панели 0x51 и 0x52 с LUT от Android 11, плюс
  штатные последовательности выключения и включения.
- Оболочка: cheip-shell 0.6.42 с `linuxkms-femtovg` на GPU, CPU в режиме
  `performance` и GPU на 950 MHz.
- Тачскрин: оба axis инвертированы в DTS (`touchscreen-inverted-x` и
  `touchscreen-inverted-y`).
- Кнопки громкости и питания через evdev.
- Ландшафт по умолчанию с имитацией IIO-акселерометра на 90 градусов;
  переключатель "Auto-rotate screen" работает как ручное переключение.
- USB-сеть: gadget ACM и ECM через configfs, ping по IPv6 link-local и
  SSH до Dropbear.
- Проверка камер: оба датчика, PHY CSI-2, seninf и CAMSV проходят probe
  (E120c); есть `/dev/media0`, `/dev/video0` и `/dev/video1`.

## Чего не хватает

- Wi-Fi и Bluetooth (MT6631): вендорские драйверы, NetworkManager 1.58.1 и
  BlueZ 5.88 работают, и я сказал, что Wi-Fi и Bluetooth в порядке, но в
  логах нет настоящего WPA-подключения и реального сопряжения.
- Камеры: съёмка. Датчики, PHY CSI-2, seninf и CAMSV проходят probe,
  есть `/dev/video0` и `/dev/video1` (E120c); не хватает libcamera.
- Звук: звуковая карта `mt6768-sound` регистрируется с кодеком mt6358 (3 устройства PCM воспроизведения и 4 записи, E121), но звука пока нет. Четыре усилителя aw881xx на i2c6 читают chip ID 0x1806, а mainline-драйвер aw88166 ждёт 0x2066, поэтому они не привязываются.
- Зарядка (SGM41510 и WT6670F).
- Suspend.
- Настоящее авто-вращение: датчики находятся за sensor hub SCP от MediaTek,
  с проприетарной прошивкой и без mainline-драйвера.
- Асинхронный page flip оболочки (E113): не подтверждён.
- Стандартная установка из `install.json` с системным образом не проверена
  от начала до конца.
- Отпечаток пальца: на этом планшете нет считывателя.

## Журнал прогресса

- [`devices/realme-rmp2103/progreso.md`](devices/realme-rmp2103/progreso.md):
  сводка по этапам. Что я пробовал, что произошло, что не вышло и что осталось.
- [`devices/realme-rmp2103/experimentos.md`](devices/realme-rmp2103/experimentos.md):
  по строке на эксперимент, от E1 до E121.
- [`devices/realme-rmp2103/reportes/`](devices/realme-rmp2103/reportes/):
  по отчёту на эксперимент начиная с E71.
- [`devices/realme-rmp2103/device.json`](devices/realme-rmp2103/device.json):
  карточка устройства с `works` и `missing`.

Коротко: E1-E36 дали загрузку, консоль, eMMC, watchdog и rootfs в `cache`.
E71-E92 включили экран и DCS-подсветку. E93-E112 вывели оболочку на GPU и
настроили тачскрин. E116 исправил чёрный экран (в патче 0004 не было
DCS-подсветки). E118-E120c нашли два датчика камер и добавили PHY, seninf
и CAMSV. E121 добавил звуковую карту (AFE + mt6358) и проверил усилители
aw881xx.

## Фотографии

![Консоль загрузки ядра на планшете](devices/realme-rmp2103/evidencias/2026-12-27-consola-arranque.jpg)

Консоль загрузки mainline-ядра на планшете (27 декабря).

![Экран приветствия Cheip OS](devices/realme-rmp2103/evidencias/2026-12-28-cheip-os-bienvenida.jpg)

Экран приветствия Cheip OS в портретной ориентации, 1200x2000 (28 декабря).

![Консоль загрузки Linux](devices/realme-rmp2103/evidencias/2026-12-28-consola-arranque-linux.jpg)

Консоль загрузки Linux на панели, с подключённым кабелем USB-C (28 декабря).

Копии повёрнуты, чтобы текст читался прямо. Оригиналы не изменялись.
Хэши и подробности в
[`devices/realme-rmp2103/evidencias/README.md`](devices/realme-rmp2103/evidencias/README.md).

## Установка

Это шаги, которые я выполнил на своём планшете. Перед началом сохрани
штатные образы `boot` и `cache` в надёжном месте: они перезаписываются, и
без них вернуться в Android нельзя. Риск: если прошить неверный образ или
образ, который не принимает `lk`, планшет не загрузится, пока ты снова не
запишешь штатный `boot` через fastboot. На этом планшете нет lk2nd.

1. Разблокировать загрузчик и сохранить штатные образы `boot` и `cache`.
2. `adb reboot bootloader`
3. `fastboot flash boot boot.img`
4. `fastboot flash cache cache.img`
   В моих тестах это был образ ext4 на 400 MB с rootfs Alpine/Cheip aarch64
   и cheip-shell, собранный локально. Облачный workflow "Port images" пока
   не собирает пакеты Cheip для aarch64.
5. `fastboot reboot`

Чтобы вернуться в Android, прошей штатные образы:

```sh
fastboot flash boot stock-boot.img
fastboot flash cache stock-cache.img
fastboot reboot
```

Установка в `userdata` из `install.json`
(`fastboot flash userdata realme-rmp2103.img`) не проверена от начала до
конца. Я оставляю её как стандартную установку на будущее.

## Ядро

Ядро mainline из https://github.com/mt6768-mainline/linux, закреплено на
коммите `3691632d783d102dda1b201378ad84b2cc276d45` (ветка `cleanup`, 7.4.0-rc6).
У tarball этого коммита sha512
`b741a3ff56b45f6f818be7f0cacab50f20dd3ffe637d6392731094dab06b212173dad337a65d11100b318df564b014deca024327fc5e9a43c6cbc037f74dad54`.
`build.sh` проверяет его перед сборкой, а загрузочный образ называется
`boot.img`. Подробности в
[`devices/realme-rmp2103/kernel/README.md`](devices/realme-rmp2103/kernel/README.md).

## Структура

| Путь | Содержимое |
|---|---|
| `devices/realme-rmp2103/` | Зеркало папки устройства, которая идёт в pull request |
| `devices/realme-rmp2103/README.md` | README устройства, статус и установка |
| `devices/realme-rmp2103/progreso.md` | Сводка по этапам |
| `devices/realme-rmp2103/experimentos.md` | По строке на эксперимент, E1-E121 |
| `devices/realme-rmp2103/reportes/` | По отчёту на эксперимент начиная с E71 |
| `devices/realme-rmp2103/kernel/` | Патчи 0001-0012, config и `config-additions` |
| `devices/realme-rmp2103/evidencias/` | Фото планшета с их хэшами |
| `devices/realme-rmp2103/device.json` | Карточка устройства |
| `devices/realme-rmp2103/install.json` | Шаги для веб-установщика |

## Лицензия

GPL-3.0-or-later, как у Cheip OS. См. [`LICENSE`](LICENSE).

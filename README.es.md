[English](README.md) | [Español](README.es.md) | [中文](README.zh.md) | [Русский](README.ru.md)

# Cheip OS en mi realme Pad RMP2103

Tengo Cheip OS funcionando en mi realme Pad RMP2103 (MediaTek MT6768). Este
repositorio es el cuaderno de trabajo del port: el resumen, el registro de
progreso, los parches de kernel, el DTS, los scripts, los informes, las fotos
y la carpeta `devices/realme-rmp2103/`, que es lo que mando a la pull request
de Cheip OS.

- Repo oficial: https://github.com/cheipstudio-cmyk/cheip-os
- Mi fork: https://github.com/vicentolabs/cheip-os, rama `realme-rmp2103-port`
- Pull request abierta (E120a-c): https://github.com/cheipstudio-cmyk/cheip-os/pull/538
- Pull request anterior, ya mergeada (E1-E119): https://github.com/cheipstudio-cmyk/cheip-os/pull/325
- Mantenedor: vicentolabs

Cada vez que publico un avance en la pull request actualizo también
`devices/realme-rmp2103/` en este repositorio.

## La tablet

| | |
|---|---|
| Modelo | realme Pad RMP2103 (LTE) |
| Producto | RMP2103EEA (Europa, EUEX) |
| Nombre de dispositivo | RE54C1L1 |
| SoC | MediaTek MT8786V/CA, plataforma MT6768 |
| CPU y GPU | 2x Cortex-A75 + 6x Cortex-A55 / Mali-G52 MC2 con Panfrost |
| RAM y almacenamiento | 4 GB / 64 GB eMMC |
| Pantalla | 10,4 pulgadas, 1200 x 2000 a 60 Hz |
| Panel | Himax HX83 (`hx83_hdp_dsi_vdo_txd`), modo video |
| Tactil | Himax HX83102E en SPI2 |
| Cargador y USB PD | SGM41510 en i2c5 0x6b, WT6670F en i2c7 0x37 |
| PMIC | mt6358 |
| Wi-Fi y Bluetooth | MediaTek MT6631 |
| Sistema de origen | Android 11, compilacion `RMP2103_11_A.18`, kernel 4.14.186 |
| Cargador de arranque | Desbloqueado, con Magisk v31.1 en un `boot` parcheado |

Los datos los leí de la tablet con root y adb el 13 y el 14 de diciembre.
El codename de postmarketOS es `realme-rmp2103`; el 30 de diciembre no pude
confirmarlo con `adb shell getprop ro.product.device` porque la tablet no
estaba conectada.

## Que funciona

Esto es lo que he visto y probado en esta tablet con Cheip OS 0.6.42:

- Arranque: kernel mainline Linux 7.4.0-rc6-next en la particion `boot`,
  arrancado directo por `lk`, sin lk2nd.
- Pantalla Himax HX83 a 1200x2000 y 60 Hz.
- Brillo por DCS del panel (0x51 y 0x52) con la LUT de Android 11, y las
  secuencias stock de apagado y encendido.
- Shell cheip-shell 0.6.42 con `linuxkms-femtovg` en la GPU, CPU en
  `performance` y GPU fija a 950 MHz.
- Tactil con los dos ejes invertidos en el DTS (`touchscreen-inverted-x` y
  `touchscreen-inverted-y`).
- Teclas de volumen y encendido por evdev.
- Rotacion horizontal por defecto con un acelerometro IIO simulado a 90
  grados; el interruptor "Auto-rotate screen" sirve como cambio manual.
- Red USB: gadget ACM y ECM por configfs, ping por IPv6 link-local y SSH
  hasta Dropbear.
- Probe de camaras: los dos sensores, los PHY CSI-2, seninf y CAMSV hacen
  probe (E120c); existen `/dev/media0`, `/dev/video0` y `/dev/video1`.

## Que falta

- Wi-Fi y Bluetooth (MT6631): los drivers vendor, NetworkManager 1.58.1 y
  BlueZ 5.88 funcionan y di Wi-Fi y Bluetooth por buenos, pero en los logs no
  hay una conexion WPA ni un emparejamiento real.
- Camaras: la captura. Los sensores, el PHY CSI-2, seninf y CAMSV hacen
  probe y existen `/dev/video0` y `/dev/video1` (E120c); falta libcamera.
- Audio: la soundcard `mt6768-sound` registra con el codec mt6358 (3 dispositivos PCM de reproduccion y 4 de captura, E121), pero aun no hay salida de sonido. Los cuatro amps aw881xx en i2c6 leen chip ID 0x1806 y el driver mainline aw88166 espera 0x2066, asi que no enlazan.
- Carga (SGM41510 y WT6670F).
- Suspend.
- Auto-rotacion real: los sensores van detras del sensor hub SCP de MediaTek,
  con firmware propietario y sin driver mainline.
- Page flip asincrono del shell (E113): sin confirmar.
- Instalacion estandar de `install.json` con la imagen de sistema, sin probar
  de principio a fin.
- Huella dactilar: esta tablet no tiene lector.

## Registro de progreso

- [`devices/realme-rmp2103/progreso.md`](devices/realme-rmp2103/progreso.md):
  resumen por fases. Que intente, que paso, que fallo y que queda.
- [`devices/realme-rmp2103/experimentos.md`](devices/realme-rmp2103/experimentos.md):
  una fila por experimento, de E1 a E121.
- [`devices/realme-rmp2103/reportes/`](devices/realme-rmp2103/reportes/):
  un informe por experimento desde E71.
- [`devices/realme-rmp2103/device.json`](devices/realme-rmp2103/device.json):
  ficha del dispositivo con `works` y `missing`.

En pocas palabras: E1 a E36 dieron el arranque, la consola, el eMMC, el
watchdog y el rootfs en `cache`. E71 a E92 encendieron la pantalla y el
brillo por DCS. E93 a E112 dejaron la shell en la GPU y el tactil fino. E116
arreglo la pantalla negra (faltaba el brillo DCS en el parche 0004). E118 a
E120c identificaron los dos sensores de camara y anadieron PHY, seninf y
CAMSV. E121 anadio la soundcard de audio (AFE + mt6358) y probo los amps
aw881xx.

## Fotos

![Consola de arranque del kernel en la tablet](devices/realme-rmp2103/evidencias/2026-12-27-consola-arranque.jpg)

Consola de arranque del kernel mainline en la tablet (27 de diciembre).

![Pantalla de bienvenida de Cheip OS](devices/realme-rmp2103/evidencias/2026-12-28-cheip-os-bienvenida.jpg)

Pantalla de bienvenida de Cheip OS en vertical, 1200x2000 (28 de diciembre).

![Consola de arranque de Linux](devices/realme-rmp2103/evidencias/2026-12-28-consola-arranque-linux.jpg)

Consola de arranque de Linux en el panel, con el cable USB-C conectado
(28 de diciembre).

Las copias estan giradas para que el texto se lea derecho. Los originales no
se tocaron. Los hashes y el detalle estan en
[`devices/realme-rmp2103/evidencias/README.md`](devices/realme-rmp2103/evidencias/README.md).

## Instalar

Estos son los pasos que ejecute en mi tablet. Antes de empezar, guarda en un
sitio seguro las imagenes stock de `boot` y `cache`: se sobrescriben y sin
ellas no hay vuelta a Android. Riesgo: si flasheas mal o con una imagen que
`lk` no acepta, la tablet no arranca hasta que vuelvas a escribir el `boot` de
fabrica por fastboot. Esta tablet no tiene lk2nd.

1. Desbloquear el cargador de arranque y guardar las imagenes stock `boot` y
   `cache`.
2. `adb reboot bootloader`
3. `fastboot flash boot boot.img`
4. `fastboot flash cache cache.img`
   En mis pruebas era una imagen ext4 de 400 MB con el rootfs Alpine/Cheip
   aarch64 y cheip-shell, construida en local. El workflow "Port images" de
   la nube todavia no construye los paquetes aarch64 de Cheip.
5. `fastboot reboot`

Para volver a Android, flashea las imagenes stock:

```sh
fastboot flash boot stock-boot.img
fastboot flash cache stock-cache.img
fastboot reboot
```

La instalacion en `userdata` de `install.json`
(`fastboot flash userdata realme-rmp2103.img`) no esta probada de principio a
fin. La dejo como instalacion estandar para mas adelante.

## Kernel

Kernel mainline de https://github.com/mt6768-mainline/linux, fijado al commit
`3691632d783d102dda1b201378ad84b2cc276d45` (rama `cleanup`, 7.4.0-rc6).
El tarball de ese commit tiene sha512
`b741a3ff56b45f6f818be7f0cacab50f20dd3ffe637d6392731094dab06b212173dad337a65d11100b318df564b014deca024327fc5e9a43c6cbc037f74dad54`.
`build.sh` lo verifica antes de compilar y la imagen de arranque se llama
`boot.img`. El detalle esta en
[`devices/realme-rmp2103/kernel/README.md`](devices/realme-rmp2103/kernel/README.md).

## Estructura

| Ruta | Contenido |
|---|---|
| `devices/realme-rmp2103/` | Espejo de la carpeta del port que va en la pull request |
| `devices/realme-rmp2103/README.md` | README del port (en ingles) con estado e instalacion |
| `devices/realme-rmp2103/progreso.md` | Resumen por fases |
| `devices/realme-rmp2103/experimentos.md` | Una fila por experimento, de E1 a E121 |
| `devices/realme-rmp2103/reportes/` | Un informe por experimento desde E71 |
| `devices/realme-rmp2103/kernel/` | Parches 0001 a 0012, config y `config-additions` |
| `devices/realme-rmp2103/evidencias/` | Fotos de la tablet con sus hashes |
| `devices/realme-rmp2103/device.json` | Ficha del dispositivo |
| `devices/realme-rmp2103/install.json` | Pasos para el instalador web |

## Licencia

GPL-3.0-or-later, la misma de Cheip OS. Ver [`LICENSE`](LICENSE).

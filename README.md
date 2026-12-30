# Cheip OS en la realme Pad RMP2103

Mi port de [Cheip OS](https://github.com/cheipstudio-cmyk/cheip-os) a la
realme Pad RMP2103 (MediaTek MT6768). Aquí guardo el resumen, todo el material
del port (documentos, parches de kernel, DTS, scripts, informes y fotos) y un
espejo exacto de `devices/realme-rmp2103/`, que es lo que se envía a la pull
request oficial.

- Fork: https://github.com/vicentolabs/cheip-os, rama `realme-rmp2103-port`
- Pull request abierta (E120a-c, cámaras): https://github.com/cheipstudio-cmyk/cheip-os/pull/538
- Pull request anterior, ya mergeada (E1-E119): https://github.com/cheipstudio-cmyk/cheip-os/pull/325
- Mantenedor: vicentolabs

Este repositorio se actualiza cada vez que se publica un avance en la pull
request: se copia de nuevo `devices/realme-rmp2103/` y se añade el resumen.

## Estado (30 de diciembre de 2026)

La tablet arranca Cheip OS 0.6.42 con kernel mainline Linux 7.4.0-rc6-next.
El rootfs es Alpine/Cheip aarch64 en la partición `cache` y la shell usa la GPU
Mali-G52 con Panfrost.

Funciona y está confirmado en la tablet:

- Arranque: kernel mainline en la partición `boot`, sin lk2nd.
- Pantalla Himax HX83 a 1200x2000 y 60 Hz.
- Brillo por DCS del panel (0x51/0x52) con la LUT de Android 11, y las
  secuencias stock de apagado y encendido.
- Shell cheip-shell 0.6.42 con `linuxkms-femtovg` (GPU), CPU en `performance`
  y GPU fija a 950 MHz.
- Táctil Himax HX83102E en SPI2, con los dos ejes invertidos en el DTS.
- Teclas de volumen y encendido por evdev.
- Rotación horizontal por defecto con un acelerómetro IIO simulado a 90
  grados; el interruptor "Auto-rotate screen" sirve como cambio manual.
- Red USB: gadget ACM + ECM por configfs, ping por IPv6 link-local y SSH
  hasta Dropbear.

Pendiente o probado solo en parte:

- Wi-Fi y Bluetooth (MT6631): drivers vendor portados, NetworkManager 1.58.1
  y BlueZ 5.88. El usuario los dio por buenos, pero faltan en los logs una
  conexión WPA y un emparejamiento real.
- Cámaras: sensores hi846 (trasera, i2c2) y gc08a3 (frontal, i2c4) hacen
  probe; PHY CSI-2 (E120a), seninf (E120b) y CAMSV (E120c) añadidos. El boot
  E120c está compilado y sin flashear. Falta libcamera para capturar.
- Audio, carga (SGM41510 y WT6670F), suspend y la instalación estándar de
  `install.json`.
- Auto-rotación real: los sensores van detrás del sensor hub SCP de MediaTek,
  con firmware propietario y sin driver mainline.
- Page flip asíncrono del shell (E113): sin confirmar.

El detalle de cada fase está en
[`devices/realme-rmp2103/progreso.md`](devices/realme-rmp2103/progreso.md),
con la lista completa de experimentos (E1 a E120c) en
[`experimentos.md`](devices/realme-rmp2103/experimentos.md) y un informe por
experimento en [`reportes/`](devices/realme-rmp2103/reportes/).

## Fotos

![Consola de arranque del kernel en la tablet](fotos/2026-12-27-consola-arranque.jpg)

Consola de arranque del kernel mainline en la tablet (27 de diciembre).

![Pantalla de bienvenida de Cheip OS](fotos/2026-12-28-cheip-os-bienvenida.jpg)

Pantalla de bienvenida de Cheip OS en vertical, 1200x2000 (28 de diciembre).

![Consola de arranque de Linux](fotos/2026-12-28-consola-arranque-linux.jpg)

Consola de arranque de Linux en el panel, con el cable USB-C conectado
(28 de diciembre).

Las copias de las dos últimas fotos están giradas 90 grados para que el texto
se lea derecho; los originales no se tocaron. Los hashes y el detalle están en
[`devices/realme-rmp2103/evidencias/README.md`](devices/realme-rmp2103/evidencias/README.md).

## Estructura

| Ruta | Contenido |
|---|---|
| `devices/realme-rmp2103/` | Espejo de la carpeta del port que va en la pull request |
| `devices/realme-rmp2103/README.md` | README del port (en inglés), con estado y pasos de instalación |
| `devices/realme-rmp2103/progreso.md` | Resumen por fases: qué intenté, qué pasó y qué queda |
| `devices/realme-rmp2103/experimentos.md` | Una fila por experimento, de E1 a E120c |
| `devices/realme-rmp2103/reportes/` | Un informe por experimento desde E71 |
| `devices/realme-rmp2103/kernel/` | Parches 0001 a 0012, config y `config-additions` |
| `devices/realme-rmp2103/evidencias/` | Fotos de la tablet con sus hashes |
| `devices/realme-rmp2103/device.json` | Ficha del dispositivo: qué funciona y qué falta |
| `devices/realme-rmp2103/install.json` | Pasos de instalación para el instalador web |
| `fotos/` | Fotos que se muestran en este README |

## Kernel

Kernel mainline de https://github.com/mt6768-mainline/linux, fijado al commit
`3691632d783d102dda1b201378ad84b2cc276d45` (rama `cleanup`, 7.4.0-rc6).
El tarball de ese commit tiene sha512
`b741a3ff56b45f6f818be7f0cacab50f20dd3ffe637d6392731094dab06b212173dad337a65d11100b318df564b014deca024327fc5e9a43c6cbc037f74dad54`
y `build.sh` lo verifica antes de compilar. El detalle está en
[`devices/realme-rmp2103/kernel/README.md`](devices/realme-rmp2103/kernel/README.md).

## Licencia

GPL-3.0-or-later, la misma de Cheip OS. Ver [`LICENSE`](LICENSE).

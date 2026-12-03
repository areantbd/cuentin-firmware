# Cuentín · firmware

Versiones publicadas del firmware de Cuentín para la placa Freenove FNK0104B.
La web de Cuentín lee `manifest.json` desde GitHub Pages y ofrece instalar la
última versión; cada `cuentin-<versión>.bin` es la imagen completa de la
aplicación, así que basta con instalar la última.

Se generan con `npm run publish-firmware` desde el proyecto de Cuentín. No
edites estos archivos a mano: la placa comprueba la versión y el SHA-256 del
manifiesto antes de activar una imagen.

## Instalar en una placa nueva

Los `cuentin-<versión>.bin` solo sirven para **actualizar** un Cuentín que ya
funciona. Para una placa nueva (Freenove FNK0104B A1B0 de fábrica) está la
imagen completa de cada versión, que además lleva el cargador de arranque, la tabla de
particiones y el selector de arranque:

| Archivo | Versión | Dirección | SHA-256 |
|---|---|---|---|
| `cuentin-0.3.1-completo.bin` | 0.3.1 | `0x0` | `ac33d41d84cb10d38d2bad1ff54b62fff3080b2060146ef3c83cb6540858f4db` |
| `cuentin-0.3.0-completo.bin` | 0.3.0 | `0x0` | `3579c8ccab066e3af53158a9ce1d688053576d4c370c0faae14c0ccd4b728d58` |
| `cuentin-0.2.0-completo.bin` | 0.2.0 | `0x0` | `13ab5e34a8626800e04b4c88439d2d1202f9f2adbabe2ad72248459b01f0c0ed` |
| `cuentin-0.1.1-completo.bin` | 0.1.1 | `0x0` | `2e1cc7008a3302ace6226c081c349aa2f09c4e28ca453af20dff6f26425f113a` |

Contenido (generado con esptool 4.9.0 a partir de Arduino-ESP32 2.0.17, el que
usa `espressif32@6.12.0`): `bootloader_qio_80m.elf` convertido en modo DIO,
80 MHz y 16 MB en `0x0`, `default_16MB.csv` en `0x8000`, `boot_app0.bin` en
`0xe000` y la aplicación de esa versión (`cuentin-<versión>.bin`) en `0x10000`.
Todas las versiones publicadas usan la misma configuración de placa y
particiones, así que solo cambia la aplicación. Lo normal es instalar la última.

Pasos, con Chrome o Edge y un cable USB-C de datos:

1. Abrir la herramienta web de Espressif: <https://espressif.github.io/esptool-js/>.
2. Poner la placa en modo descarga: mantener **BOOT**, pulsar y soltar
   **RESET**, esperar un segundo y soltar **BOOT**.
3. Velocidad **115200** → **Connect** → elegir el puerto de la placa.
4. **Erase Flash** (borra la demo de fábrica).
5. Dirección **0x0**, elegir `cuentin-<versión>-completo.bin` (la última) → **Program**.
6. Al terminar, pulsar **RESET**.

Antes de encenderla, la placa necesita:

- **El interruptor de encendido**: común a GND y polo I a `IO21`. Sin él, la
  placa cree que está apagada y vuelve a dormirse nada más arrancar.
- **Una microSD en FAT32** con los cuentos en `/Audio/Kxxxx/`.

Las versiones siguientes se instalan por Wi-Fi desde el menú de Cuentín.

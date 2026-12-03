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
imagen completa de cada versión desde la 0.3.1, que además lleva el cargador de
arranque, la tabla de particiones y el selector de arranque:

| Versión | Archivo | Dirección | SHA-256 |
|---|---|---|---|
| 0.3.1 | `cuentin-0.3.1-completo.bin` | `0x0` | `ac33d41d84cb10d38d2bad1ff54b62fff3080b2060146ef3c83cb6540858f4db` |

Contenido: `npm run publish-firmware` junta con `esptool merge_bin` (esptool
4.9.0, el que trae PlatformIO, con `--flash_mode keep --flash_freq keep
--flash_size keep`) lo que compila PlatformIO con `espressif32@6.12.0`
(Arduino-ESP32 2.0.17): `bootloader.bin` (DIO, 80 MHz, 16 MB) en `0x0`,
`partitions.bin` (`default_16MB.csv`) en `0x8000`, `boot_app0.bin` en `0xe000` y
la aplicación en `0x10000`, que es el mismo archivo que `cuentin-<versión>.bin`.
Todas las versiones usan la misma configuración de placa y particiones, así que
solo cambia la aplicación. Lo normal es instalar la última.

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

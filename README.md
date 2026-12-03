# Cuentín

Cuentín es un reproductor de cuentos infantil, sin conexión, para la placa
Freenove FNK0104B A1B0. Esta guía reúne lo necesario para poner en marcha un
Cuentín nuevo y mantenerlo al día. Se lee mejor en su página:
<https://areantbd.github.io/cuentin-firmware/>, donde está el botón de
instalación.

## Qué necesitas

- **Placa Freenove FNK0104B A1B0**: ESP32-S3 con pantalla táctil de 2,8", 16 MB
  de flash y 8 MB de PSRAM.
- **Altavoz** de 28×40 mm conectado a la salida de altavoz de la placa.
- **Interruptor de encendido I/O**: el común a GND y el polo **I** a `IO21`. Sin
  él, la placa cree que está apagada y vuelve a dormirse nada más arrancar.
  Para probar sin interruptor basta un cable de `IO21` a GND (siempre
  encendida), pero entonces no guarda por dónde iba al desenchufarla.
- **Una microSD en FAT32** con los cuentos (paso 2).
- **Un cable USB-C de datos** y un ordenador con **Chrome o Edge** para el
  paso 1.
- Opcional: batería LiPo y la caja impresa.

## Paso 1 · Instalar Cuentín

<!-- instalar -->

1. Conecta la placa al ordenador por USB-C.
2. Pulsa **Instalar Cuentín** y elige el puerto de la placa.
3. Confirma la instalación. Se borra la placa entera, incluida la demo de
   fábrica, y se graba la última versión. Tarda unos minutos.
4. Al terminar, pulsa **RESET** en la placa.

Si no aparece el puerto o no llega a conectar, pon la placa en modo descarga y
vuelve a intentarlo: mantén **BOOT**, pulsa y suelta **RESET**, espera un
segundo y suelta **BOOT**.

<details>
<summary>Instalación manual con esptool-js</summary>

1. Abre <https://espressif.github.io/esptool-js/> en Chrome o Edge.
2. Pon la placa en modo descarga (BOOT y RESET, como arriba).
3. Velocidad **115200** → **Connect** → elige el puerto de la placa.
4. **Erase Flash**.
5. Dirección **0x0**, elige la última `cuentin-<versión>-completo.bin` de
   [Versiones publicadas](#versiones-publicadas) → **Program**.
6. Al terminar, pulsa **RESET**.

</details>

## Paso 2 · La microSD

La tarjeta, en FAT32, lleva una carpeta por cuento:

```text
/Audio/
  K0400/
    cover.ctn          portada de 88×88 para Cuentín
    01 - ….mp3         pistas, en orden de nombre
  Kxxxx/
    …
/cuentos.json          títulos, edades y colecciones
```

De momento se prepara en el ordenador con las herramientas del proyecto
Cuentín: pídesela a quien te ha pasado el Cuentín. La carpeta `/config` la crea
la placa (brillo, volumen, favoritos y el cuento por el que ibas).

## Paso 3 · Primer arranque

Con la microSD puesta, pasa el interruptor a **I**: sale el logo, «Cargando
cuentos...» y la biblioteca. Para apagar, pásalo a **O**: Cuentín guarda el
cuento, la pista y el segundo, y al volver a encender el botón inferior sigue
por ahí.

El LED trasero indica cómo ha ido el arranque:

| LED | Significado | Qué revisar |
|---|---|---|
| Azul fijo | Arrancando | Si dura más de unos 20 s, el arranque está bloqueado (normalmente en la microSD) |
| Apagado | Arranque correcto | Si además la pantalla está negra, el fallo está en pantalla o retroiluminación |
| Rojo intermitente | microSD no montada | Inserción, formato FAT32 (exFAT no vale) y contactos |
| Ámbar intermitente | microSD sin cuentos | Falta `/Audio` o no contiene carpetas `Kxxxx` |
| Magenta intermitente | Audio no disponible | Códec ES8311 o I2S |
| Cian intermitente | Táctil no detectado | FT6336U o su bus I2C |
| Blanco intermitente | Fallo grave | Memoria o PSRAM |

Para las actualizaciones, conecta Cuentín a la Wi-Fi de casa una vez: en
**Configuración → Mantenimiento → Transferir por Wi-Fi**, Cuentín crea su propia
red y muestra un QR. Al unirte con el móvil se abre una página para elegir la
red de casa y escribir su contraseña, que se guarda en la placa.

## Actualizar

En **Configuración → Mantenimiento → Transferir por Wi-Fi**, con Cuentín en la
red de casa, abre su web desde el móvil (QR y PIN en la pantalla) y pulsa
**Buscar actualización**. Si hay una versión mayor, la ofrece y la instala. No
hace falta pasar por las versiones intermedias.

## Versiones publicadas

Cada versión tiene dos archivos:

- `cuentin-<versión>.bin`: solo la aplicación, para **actualizar** un Cuentín
  que ya funciona. Es lo que descarga **Buscar actualización** a partir de
  `manifest.json`.
- `cuentin-<versión>-completo.bin`: imagen completa para una placa **nueva o
  borrada**, sin necesitar ninguna versión anterior. Es la que graba el botón
  **Instalar Cuentín** (`instalar.json`). Existe desde la 0.3.1.

| Versión | Archivo | Dirección | SHA-256 |
|---|---|---|---|
| 0.3.1 | `cuentin-0.3.1-completo.bin` | `0x0` | `ac33d41d84cb10d38d2bad1ff54b62fff3080b2060146ef3c83cb6540858f4db` |

La imagen completa junta, con `esptool merge_bin` (esptool 4.9.0 y
`--flash_mode keep --flash_freq keep --flash_size keep`), lo que compila
PlatformIO con `espressif32@6.12.0` (Arduino-ESP32 2.0.17): `bootloader.bin`
(DIO, 80 MHz, 16 MB) en `0x0`, `partitions.bin` (`default_16MB.csv`) en
`0x8000`, `boot_app0.bin` en `0xe000` y la aplicación en `0x10000`, que es el
mismo archivo que `cuentin-<versión>.bin`.

## Para quien publica

`npm run publish-firmware`, desde el proyecto de Cuentín, genera
`cuentin-<versión>.bin`, `cuentin-<versión>-completo.bin`, `manifest.json`,
`instalar.json` y la tabla de [Versiones publicadas](#versiones-publicadas). No
los edites a mano: la placa comprueba la versión y el SHA-256 del manifiesto
antes de activar una imagen. El resto de este README se escribe a mano, e
`index.html` lo muestra tal cual y pone el botón de instalar en el paso 1.

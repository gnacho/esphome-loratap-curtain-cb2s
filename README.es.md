# LoraTap Curtain Relay — ESPHome (CB2S / BK7231N)

![Producto LoraTap SC500W](docs/images/product-cover.png)

[🇬🇧 Read the English version](README.md)

Firmware de ESPHome para relés de persianas basados en el módulo **CB2S (Beken BK7231N)**, como los encontrados en dispositivos **LoraTap SC411WSC**, **LoraTap SC500W-CB2S** o similares.

> Este proyecto está pensado para ser **universal y modular**: el mismo firmware base sirve para distintas ubicaciones; solo tienes que elegir el archivo de botones físicos que corresponda a tu interruptor de pared.

## Características

- **Control estable con scripts** (sin problemas de interlock del `cover`).
- **Posición estimada** (0–100 %) y memoria del último estado.
- **Tiempos de subida/bajada ajustables** desde Home Assistant / web.
- **Inversión de sentido** configurable desde HA.
- **Timeout de seguridad** de 60 s para apagar los relés si algo falla.
- **Web server** integrado para control local sin depender de HA.
- **Portal cautivo** para recuperación fácil si falla la WiFi.
- Soporte para varios tipos de interruptor de pared vía archivos incluidos:
  - 1 pulsador (ciclo)
  - 2 pulsadores (subir/bajar)
  - 3 pulsadores (subir/bajar/parar)
  - Interruptor latching de 3 posiciones
  - Sin botones físicos

## Hardware confirmado

| Módulo | CB2S (BK7231N) |
|--------|----------------|
| MAC de ejemplo | `38:a5:c9:f0:44:e3` |
| Relé de subida | **P24** |
| Relé de bajada | **P26** |
| Botón subir | P23 |
| Botón bajar | P21 |
| Botón parar | P7 (candidato) |
| LED integrado | P10 |

> Los pines de botones pueden variar según el modelo exacto. Usa el modo que corresponda y ajusta las `substitutions` si es necesario.

## Nota importante sobre el mando RF

El mando RF original funciona a **868 MHz** y lo gestiona un **módulo receptor independiente** dentro del relé. **No pasa por el CB2S**, así que **no se puede leer con `remote_receiver` de ESPHome**. Si el mando deja de funcionar tras flashear, es porque el receptor está dañado o desemparejado, no por el software.

## Estructura de archivos

```text
.
├── curtain_relay_f044e3_full.yaml    # Firmware estable recomendado
├── curtain_relay_f044e3.yaml         # Firmware base original (con cover)
├── buttons_1way.yaml                 # 1 pulsador (ciclo)
├── buttons_2way.yaml                 # 2 pulsadores
├── buttons_3way.yaml                 # 3 pulsadores
├── buttons_latching.yaml             # Interruptor latching 3 posiciones
├── buttons_disabled.yaml             # Sin botones físicos
├── secrets.yaml.example              # Plantilla de secretos
├── PROJECT_MEMORY.md                 # Lecciones y notas del proyecto
├── README.md                         # Versión en inglés
└── README.es.md                      # Este archivo
```

## Cómo empezar

1. Copia `secrets.yaml.example` a `secrets.yaml` y rellena tus credenciales WiFi.
2. **Recomendado:** usa `curtain_relay_f044e3_full.yaml` como firmware.
3. Compila y flashea por UART:

```bash
esphome compile curtain_relay_f044e3_full.yaml
ltchiptool flash write -d /dev/ttyUSB0 \
  .esphome/build/curtain-relay-f044e3/.pioenvs/curtain-relay-f044e3/firmware.uf2
```

4. El módulo CB2S entra en modo bootloader automáticamente; no es necesario CEN a GND en la PCB original.
5. Verifica que responde:

```bash
ping curtain-relay-f044e3.local
```

## Conexión UART

| CB2S | Adaptador USB-TTL |
|------|-------------------|
| 3V3  | 3V3 (solo si el relé no tiene fuente propia) |
| GND  | GND |
| TX   | RX |
| RX   | TX |

> **Aviso:** nunca cortocircuites P26 a GND. Quemarás el CB2S y posiblemente el adaptador USB-TTL.

## Soldadura y flasheo paso a paso

![Montaje de soldadura con protoboard](docs/images/soldering-setup.jpg)

### 1. Identificar el pinout del CB2S

Consulta la documentación oficial de LibreTiny para el pinout completo: [https://docs.libretiny.eu/boards/cb2s/#quick-flashing-guide](https://docs.libretiny.eu/boards/cb2s/#quick-flashing-guide)

![Pinout CB2S](docs/images/cb2s.svg)

El CB2S solo tiene pines en la parte inferior, pero en ambos lados.

### 2. Preparar el hardware

**Si el relé tiene fuente propia de 230 V** (recomendado):

- Conecta solo **GND, RX y TX** del adaptador USB-TTL al CB2S.
- **No conectes 3V3** del adaptador.

**Si el relé no tiene fuente:**

- Conecta **3V3, GND, RX y TX** del adaptador.
- Asegúrate de que el adaptador puede dar suficiente corriente; si no, el flasheo fallará.

### 3. Respaldo del firmware original (muy recomendado)

Antes de flashear nada, haz un respaldo completo del firmware original. Solo lleva unos minutos (~190 s) y es tu billete de vuelta al estado de fábrica:

```bash
ltchiptool flash read bk7231n cb2s_backup.bin -d /dev/ttyUSB0
```

El volcado debe ocupar exactamente **2 MiB** (2097152 bytes). Guarda el fichero a buen recaudo.

Este repo ya incluye mi propio volcado de fábrica: `firmware/loratap-curtain-cb2s-stock.bin` (verificado: no contiene credenciales WiFi ni datos de emparejamiento). Debería funcionar en cualquier relé de persiana LoraTap con CB2S, pero **hacer tu propio volcado sigue siendo recomendable**.

#### Restaurar el firmware original

Si algún día quieres volver a Tuya, escribe el backup con el mismo cableado y la misma secuencia de encendido:

```bash
ltchiptool flash write cb2s_backup.bin -d /dev/ttyUSB0
```

### 4. Proceso de flasheo

1. **Apaga la placa del relé** y desconéctala de la red si es posible.
2. **Conecta el adaptador USB-TTL** al PC.
3. Lanza el comando de flasheo:

```bash
ltchiptool flash write -d /dev/ttyUSB0 \
  curtain-relay-cb2s/.esphome/build/curtain-relay-f044e3/.pioenvs/curtain-relay-f044e3/firmware.uf2
```

4. **Enciende la placa del relé** (conecta a la red o a 3,3 V según tu montaje).
5. Cuando la herramienta muestre el diagrama de conexión UART, **puentea CEN a GND** brevemente (1 segundo aproximadamente) para entrar en modo descarga, y suelta.

> **Nota:** en la PCB original de LoraTap, el CB2S suele entrar en bootloader automáticamente sin puentear CEN. En un módulo CB2S suelto necesitarás puentear CEN→GND.

## Actualizaciones OTA

El flasheo por cable solo hace falta una vez. A partir de ahí, actualiza por WiFi desde el dashboard de ESPHome o con:

```bash
esphome run curtain_relay_f044e3_full.yaml
```

## Resolución de problemas

- **La lectura funciona pero la escritura muere en el primer sector (`0x11000`, "No response received")**: alimentación 3,3 V insuficiente desde el adaptador USB (pico de corriente del borrado → brownout). Alimenta la propia placa del relé a la red y conecta solo GND/RX/TX. Bajar el baudrate (`-b 115200`) no lo arregla.
- **`Timeout attempting to link with chip`**: el chip no está en modo download. Revisa la temporización del puente CEN→GND y repite la secuencia de encendido.
- **Lecturas/escrituras inestables**: hilos cortos, conexiones soldadas (no te fíes de duponts sueltos) y un adaptador USB-UART decente.
- **No conecta al WiFi tras flashear**: el firmware incluye un AP de respaldo con portal cautivo — conéctate y abre `http://192.168.4.1` para reintroducir tus credenciales. Verifica también que tu `secrets.yaml` estaba junto al YAML al compilar.
- **El mando RF ha dejado de funcionar**: es un receptor independiente de 868 MHz, no es software. Ver la nota RF de arriba.

## Personalización

Edita las `substitutions` del YAML para cambiar pines o tiempos:

```yaml
substitutions:
  up_pin: "P24"
  down_pin: "P26"
  btn_up_pin: "P23"
  btn_down_pin: "P21"
  btn_stop_pin: "P7"
  safety_timeout: "60s"
```

## Calibración

Ajusta los números **Tiempo subida (s)** y **Tiempo bajada (s)** para que coincidan con el tiempo real de tu persiana. Con esos valores el porcentaje de posición será preciso.

## Referencias

- [ESPHome LibreTiny / bk72xx](https://esphome.io/components/libretiny.html)
- [LoraTap SC411WSC en devices.esphome.io](https://devices.esphome.io/devices/LoraTap-SC411WSC)
- [LoraTap SC500W en devices.esphome.io](https://devices.esphome.io/devices/LoraTap-SC500W)
- [YAML de jojo99 para SC500W-CB2S](https://community.home-assistant.io/t/loratap-sc500w-v1-shutter-switch-with-esphome/616375)

## Licencia

AGPL-3.0 — úsalo, modifícalo y compártelo bajo las mismas condiciones.

# LoraTap Curtain Relay — ESPHome (CB2S / BK7231N)

![LoraTap SC500W product](docs/images/product-cover.png)

[🇪🇸 Lee la versión en castellano](README.es.md)

ESPHome firmware for curtain relay modules based on **CB2S (Beken BK7231N)**, such as those found in **LoraTap SC411WSC**, **LoraTap SC500W-CB2S** or similar devices.

> This project is designed to be **universal and modular**: the same base firmware works for different installations; you only need to pick the physical button configuration file that matches your wall switch.

## Features

- **Stable script-based control** (no `cover` interlock issues).
- **Estimated position** (0–100 %) and memory of the last state.
- **Adjustable up/down travel times** from Home Assistant / web UI.
- **Direction inversion** configurable from HA.
- **60 s safety timeout** to turn off relays if something goes wrong.
- **Built-in web server** for local control without relying on HA.
- **Captive portal** for easy recovery if WiFi fails.
- Support for several wall switch types via included files:
  - 1 button (cycle)
  - 2 buttons (up/down)
  - 3 buttons (up/down/stop)
  - 3-position latching switch
  - No physical buttons

## Confirmed hardware

| Module | CB2S (BK7231N) |
|--------|----------------|
| Example MAC | `38:a5:c9:f0:44:e3` |
| Up relay | **P24** |
| Down relay | **P26** |
| Up button | P23 |
| Down button | P21 |
| Stop button | P7 (candidate) |
| Onboard LED | P10 |

> Button pins may vary depending on the exact model. Pick the right mode and adjust the `substitutions` if needed.

## Important notes about RF remote

The original RF remote works at **868 MHz** and is handled by an **independent receiver module** inside the relay. It does **not** go through the CB2S, so it **cannot be read by ESPHome `remote_receiver`**. If the remote stops working after flashing, the receiver is either damaged or unpaired, not a software issue.

## File structure

```text
.
├── curtain_relay_f044e3_full.yaml    # Recommended stable firmware
├── curtain_relay_f044e3.yaml         # Original base firmware (cover-based)
├── buttons_1way.yaml                 # 1-button cycle
├── buttons_2way.yaml                 # 2 buttons
├── buttons_3way.yaml                 # 3 buttons
├── buttons_latching.yaml             # 3-position latching switch
├── buttons_disabled.yaml             # No physical buttons
├── secrets.yaml.example              # Secrets template
├── PROJECT_MEMORY.md                 # Project lessons and notes
├── README.md                         # This file
└── README.es.md                      # Spanish version
```

## Getting started

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your WiFi credentials.
2. **Recommended:** use `curtain_relay_f044e3_full.yaml` as your firmware.
3. Compile and flash via UART:

```bash
esphome compile curtain_relay_f044e3_full.yaml
ltchiptool flash write -d /dev/ttyUSB0 \
  .esphome/build/curtain-relay-f044e3/.pioenvs/curtain-relay-f044e3/firmware.uf2
```

4. The CB2S module enters bootloader mode automatically; no need to bridge CEN to GND on the original PCB.
5. Verify it responds:

```bash
ping curtain-relay-f044e3.local
```

## UART wiring

| CB2S | USB-TTL adapter |
|------|-----------------|
| 3V3  | 3V3 (only if the relay has no own power) |
| GND  | GND |
| TX   | RX |
| RX   | TX |

> **Warning:** never short P26 to GND. It will kill the CB2S and possibly your USB-TTL adapter.

## Soldering and flashing step-by-step

![Soldering setup with breadboard](docs/images/soldering-setup.jpg)

### 1. Identify the CB2S pinout

Check the official LibreTiny CB2S documentation for the full pinout: [https://docs.libretiny.eu/boards/cb2s/#quick-flashing-guide](https://docs.libretiny.eu/boards/cb2s/#quick-flashing-guide)

![CB2S pinout](docs/images/cb2s.svg)

The CB2S only has pins on the bottom side, but on both edges.

### 2. Prepare the hardware

**If the relay has its own 230 V power supply** (recommended):

- Connect only **GND, RX and TX** from the USB-TTL adapter to the CB2S.
- Do **not** connect 3V3 from the adapter.

**If the relay has no power supply:**

- Connect **3V3, GND, RX and TX** from the adapter.
- Make sure your adapter can supply enough current; otherwise the flash will fail.

### 3. Backup the original firmware (strongly recommended)

Before flashing anything, make a full backup of the stock firmware. It only takes a few minutes (~190 s) and it is your ticket back to the factory state:

```bash
ltchiptool flash read bk7231n cb2s_backup.bin -d /dev/ttyUSB0
```

The dump must be exactly **2 MiB** (2097152 bytes). Keep the file somewhere safe.

This repo already includes my own stock dump: `firmware/loratap-curtain-cb2s-stock.bin` (checked: no Wi-Fi credentials or provisioning data inside). It should work on any LoraTap curtain relay with a CB2S, but **dumping your own is still recommended**.

#### Restoring the stock firmware

If you ever want to go back to Tuya, write the backup back with the same wiring and the same power-up sequence:

```bash
ltchiptool flash write cb2s_backup.bin -d /dev/ttyUSB0
```

### 4. Flashing procedure

1. **Power off the relay board** and disconnect it from mains if possible.
2. **Connect the USB-TTL adapter** to your PC.
3. Launch the flash command:

```bash
ltchiptool flash write -d /dev/ttyUSB0 \
  curtain-relay-cb2s/.esphome/build/curtain-relay-f044e3/.pioenvs/curtain-relay-f044e3/firmware.uf2
```

4. **Power on the relay board** (connect to mains or 3.3 V depending on your setup).
5. When the flashing tool shows the UART connection diagram, **bridge CEN to GND** briefly (about 1 second) to enter download mode, then release.

> **Note:** on the original LoraTap PCB, the CB2S usually enters bootloader automatically without bridging CEN. On a bare CB2S module you will need to bridge CEN→GND.

## OTA updates

The wired flash is only needed once. From then on, update over the air from the ESPHome dashboard or with:

```bash
esphome run curtain_relay_f044e3_full.yaml
```

## Troubleshooting

- **`flash read` works but `flash write` dies at the first sector (`0x11000`, "No response received")**: insufficient 3.3 V power from the USB adapter (flash erase current spike → brownout). Power the relay board itself from mains and connect only GND/RX/TX. Lowering the baud rate (`-b 115200`) won't fix this.
- **`Timeout attempting to link with chip`**: the chip is not in download mode. Check the CEN→GND bridge timing and repeat the power-up sequence.
- **Unstable reads/writes**: use short wires, soldered connections (don't rely on loose dupont cables) and a decent USB-UART adapter.
- **No Wi-Fi after flashing**: the firmware includes a fallback AP with captive portal — connect to it and open `http://192.168.4.1` to re-enter your credentials. Also make sure your `secrets.yaml` was next to the YAML when compiling.
- **The RF remote stopped working**: it's an independent 868 MHz receiver, not software. See the RF note above.

## Customization

Edit the `substitutions` in the YAML to change pins or timeouts:

```yaml
substitutions:
  up_pin: "P24"
  down_pin: "P26"
  btn_up_pin: "P23"
  btn_down_pin: "P21"
  btn_stop_pin: "P7"
  safety_timeout: "60s"
```

## Calibration

Adjust the **Up time (s)** and **Down time (s)** numbers to match your curtain's real travel time. With correct values the position percentage will be accurate.

## References

- [ESPHome LibreTiny / bk72xx](https://esphome.io/components/libretiny.html)
- [LoraTap SC411WSC on devices.esphome.io](https://devices.esphome.io/devices/LoraTap-SC411WSC)
- [LoraTap SC500W on devices.esphome.io](https://devices.esphome.io/devices/LoraTap-SC500W)
- [jojo99's SC500W-CB2S YAML](https://community.home-assistant.io/t/loratap-sc500w-v1-shutter-switch-with-esphome/616375)

## License

AGPL-3.0 — free to use, modify and share under the same terms.

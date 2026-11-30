# Alarmo Wall Panel (ESPHome)

A 4" touchscreen keypad for arming and disarming [Alarmo](https://github.com/nielsfaber/alarmo) in Home Assistant, built with ESPHome and LVGL on the AITRIP / Guition **ESP32-S3-4848S040** smart panel.

<!-- Add a photo of a mounted panel here -->

## Features

- **Status bar** that changes color with the alarm state:

  | State | Color | Text |
  |---|---|---|
  | Disarmed | Green | Disarmed |
  | Armed Home | Orange | Armed Home |
  | Armed Away, Night, Vacation or Custom | Red | Armed Away / Armed Night / Armed Vacation / Armed |
  | Exit delay | Yellow | Arming |
  | Entry delay | Amber | Entry Delay |
  | Triggered | Dark red | ALARM! |
  | Not connected / unavailable | Grey | Connecting... / Unavailable / Offline |

- **Keypad** with masked code entry (dots), **C** to clear and **⌫** to delete a digit.
- **Context buttons:** Home and Away while disarmed; Disarm while armed, arming, in the entry delay or triggered.
- **Feedback:** shows "Not accepted - check code or open doors" if Alarmo hasn't changed state 4 seconds after a command.
- **Code auto-clear:** a half-typed code is erased after 30 seconds, and whenever the screen goes to sleep.
- **Screen sleep:** the screen turns off after the **Screen timeout** (default 60 s, adjustable in Home Assistant). It stays on before Home Assistant has connected, during the exit and entry delays, and while the alarm is triggered. The first touch on a sleeping screen only wakes it; it doesn't press a key. Any alarm state change also wakes it.
- **Home Assistant entities per panel:** `Backlight` (light) and `Screen timeout` (number).

## Hardware

| | |
|---|---|
| Board | AITRIP / Guition / Sunton **ESP32-S3-4848S040** 4" 480×480 smart panel ([Amazon B0H4F3H31F](https://www.amazon.com/dp/B0H4F3H31F)) |
| SoC | ESP32-S3, 16 MB flash, 8 MB octal PSRAM |
| Display | ST7701S, 16-bit RGB |
| Touch | GT911 on I²C (SDA GPIO19, SCL GPIO45, address 0x5D) |
| Backlight | GPIO38 (on/off) |
| USB-C | CH340 USB-serial to UART0 |
| Relays (relay versions only) | GPIO40, GPIO2, GPIO1. Not used by this firmware |

The config assumes the panel is mounted with the **USB socket facing down**. See [Rotation](#rotation) for other orientations.

## Requirements

- ESPHome **2026.11** or newer (tested with ESPHome Device Builder 2026.11.1)
- Home Assistant with **Alarmo** installed and at least one Alarmo user with a code
- The Alarmo entity, by default `alarm_control_panel.alarmo`

## Repository layout

```
alarm-panel.yaml              Front door panel (hostname: alarm-panel)
alarm-panel-2.yaml            Rear door panel  (hostname: alarm-panel-2)
common/alarm-panel-base.yaml  Shared hardware, logic and screen layout
secrets.yaml.example          Template for your secrets.yaml (git-ignored)
```

Each panel's file sets only its name, its secrets and any overrides, and includes the shared base with `packages:`.

## Setup

1. **Check the display ribbon cable first.** Take the cover off and make sure the display's ribbon cable sits fully and squarely in its connector with the latch closed. See [Troubleshooting](#troubleshooting).
2. Copy this repo's files into your ESPHome config folder (`/config/esphome/` with the Home Assistant ESPHome app), keeping the `common/` folder.
3. Copy `secrets.yaml.example` to `secrets.yaml`, or add its entries to your existing ESPHome secrets, and fill them in. Generate each panel's API key with `openssl rand -base64 32`.
4. **First install over USB:** in Device Builder, open the panel's file and choose **Install → Plug into this computer**. If the board keeps dropping off USB, hold **BOOT** while plugging in the cable, then install. After that, updates can go over Wi-Fi (**Install → Wirelessly**).
5. In Home Assistant, add the discovered ESPHome device (**Settings → Devices & services**).
6. **Required:** open the device's ESPHome integration entry, choose **Configure**, and turn on **Allow the device to perform Home Assistant actions**. Without this the panel can show the alarm state, but it can't arm or disarm.

## Configuration

Override any of these in a panel's own file under `substitutions:`:

| Substitution | Default | Purpose |
|---|---|---|
| `name` | *(required)* | Hostname. Don't change it after setup, or Home Assistant loses the device |
| `friendly_name` | *(required)* | Device name, also used for the fallback hotspot name |
| `alarm_entity` | `alarm_control_panel.alarmo` | Alarmo entity to control |
| `code_max_length` | `8` | Maximum code digits |
| `code_clear_after` | `30s` | How long a half-typed code is kept |
| `display_rotation` | `270` | Screen rotation (see below) |

### Rotation

`display_rotation` is clockwise, in degrees. `270` suits a panel mounted with the USB socket facing down; `0` suits the USB socket on the right. If the picture is upside down, try `90`. LVGL rotates the touch input to match, so no touch transform is needed.

### Adding another panel

Copy `alarm-panel-2.yaml` to a new file, change `name`, `friendly_name` and the two secret names, and add the new secrets to `secrets.yaml`. Each panel should have its own API key.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| **Screen completely black, but touch works** (taps register in the logs) | The display ribbon cable isn't fully seated. Both of our units shipped this way. Unplug the panel, lift the connector latch, reseat the ribbon squarely and close the latch. |
| Black screen using the `mipi_rgb` driver with `model: GUITION-4848S040` | That preset leaves some of these panels black ([esphome/esphome#13569](https://github.com/esphome/esphome/issues/13569)). This config uses the `st7701s` driver with the settings from the [ESPHome devices page](https://devices.esphome.io/devices/guition-esp32-s3-4848s040/), which work. |
| USB flashing drops out after a few seconds (relay versions) | Firmware that switches GPIO1/GPIO2/GPIO40 operates the relays, which can draw more than USB supplies and reset the board. Hold **BOOT** while plugging in so the board starts in download mode, then install. This firmware never touches the relay pins. |
| Screen shows "Connecting..." | Home Assistant hasn't added the device yet, or it's offline. |
| Buttons do nothing / log says `Home Assistant action ... dropped` | Turn on **Allow the device to perform Home Assistant actions** for the device (Setup step 6). |
| "Not accepted - check code or open doors" | Wrong code, or Alarmo refused to arm because a sensor is open. |
| `GPIO19/GPIO20 is used by the USB-Serial-JTAG interface` warnings | Harmless on this board: the USB-C port goes through the CH340, and those pins are used for touch and display. |

## Notes

- **Backlight:** driven as plain on/off. The ESPHome devices page uses PWM dimming (`ledc`, 150 Hz), and some people report PWM doesn't light certain units. Our early PWM tests were done while the ribbon cable was loose, so PWM brightness may work fine. It just hasn't been re-tested.
- **Security:** codes travel over ESPHome's encrypted API connection, and the firmware doesn't log touches or codes. Anyone standing at a panel can still try codes, so give Alarmo users only the arm/disarm rights they need. Never commit `secrets.yaml`: the API key also authorizes wireless firmware updates.

## Credits

- Board settings: [ESPHome devices: Guition ESP32-S3-4848S040](https://devices.esphome.io/devices/guition-esp32-s3-4848s040/)
- Backlight notes for the AITRIP board: [AirTraffic](https://github.com/mcconnellcs/AirTraffic)
- [Alarmo](https://github.com/nielsfaber/alarmo) by nielsfaber

## License

<!-- Choose a license, e.g. MIT, and add a LICENSE file -->

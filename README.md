# Z-Rated CrowPanel 7"

An ESPHome and LVGL wall panel for the Elecrow CrowPanel Advanced 7" (ESP32-P4, 1024x600). It mirrors a Home Assistant dashboard: lights, thermostat, weather, Sonos media with album art, a Bambu printer monitor and a market watchlist.

The configuration is split into a shared UI file, a hardware file and an audio file. Each panel has a small local YAML that pulls them in and adds its own Wi-Fi and secrets.

<img width="900" alt="Layout preview of the Home, Media, Printer and Markets tabs" src="docs/screens.png" />

*Layout preview rendered from the YAML with sample data.*

## Tabs

| Tab | What it shows |
|---|---|
| Home | Weather and 5-day forecast, thermostat, lights by room, media player with album art |
| Media | Large album art, title, album and artist, volume, play and pause, six station shortcuts |
| Printer | Bambu printer status, progress, temperatures, camera snapshot and chamber light |
| Markets | Five-symbol watchlist with price lines and a detail panel for the selected symbol |
| Settings | Brightness, dimming and sleep timeouts, announcement volume, test chime and about |

The panel also plays Home Assistant notifications with a chime and an on-screen alert, and dims and sleeps on a timer.

## Files

| File | Purpose |
|---|---|
| `zrated-p4-base.yaml` | Shared UI: pages, fonts, scripts and Home Assistant entities. Edit values in its `substitutions:` block. |
| `zrated-p4-hw.yaml` | Hardware: display, touch, backlight, Wi-Fi through the on-board ESP32-C6 |
| `zrated-p4-audio-v1.yaml` | Audio for board versions V1.0 to V1.3 (two NS4168 amplifiers) |
| `zrated-p4-audio-v2.yaml` | Audio for board version V2.0 (ES8311 and NS4263B). Not verified on hardware. |
| `zrated-office-7.yaml` | Older single-file copy of the shared UI. It has no hardware, audio or Wi-Fi sections and is not needed with the packages above. |
| `docs/screens.png` | The layout preview above |
| `enclosure/7in/` | 3D-printed case and stand for the 7" panel: STLs, parametric CadQuery source (editable, no SCAD), print notes and renders |
| `enclosure/10in/` | Earlier case and stand for the 10.1" panel, same layout |

## Hardware

| Part | Notes |
|---|---|
| Panel | Elecrow CrowPanel Advanced 7", DHE04107D, ESP32-P4, 1024x600 MIPI-DSI (EK79007), GT911 touch |
| Wi-Fi | The P4 has no radio. Wi-Fi runs through the on-board ESP32-C6 over SDIO (`esp32_hosted`). |
| Power | 5 V, 2 A or better |

| Function | Pin |
|---|---|
| Touch I2C SDA / SCL | GPIO45 / GPIO46 |
| Touch reset / interrupt | GPIO40 / GPIO42 |
| Display reset | GPIO41 |
| Backlight PWM / enable | GPIO31 / GPIO29 |
| Audio LRCLK / BCLK / data | GPIO21 / GPIO22 / GPIO23 |
| Speaker amplifier enable (V1.x) | GPIO30, active low |

### Board version

Check the revision on the silkscreen before you pick files.

| Board | Audio file | `p4_engineering_sample` |
|---|---|---|
| V1.0 to V1.3 | `zrated-p4-audio-v1.yaml` | `"true"` (default) |
| V2.0 | `zrated-p4-audio-v2.yaml` | `"false"` |

The defaults in `zrated-p4-hw.yaml` suit V1.1 and V1.2. On a V1.0 board the SDIO data lines run in the opposite order. If Wi-Fi does not connect, override `sdio_d0` to `sdio_d3` with GPIO14, GPIO15, GPIO16 and GPIO17.

On V1.x boards both amplifiers share one enable pin. The firmware holds them off at reset and enables them only while the speaker is playing.

## Setup

### 1. Secrets

`secrets.yaml`:

```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
api_key: "your-base64-api-encryption-key"
```

ESPHome cannot read secrets inside a remote package, so Wi-Fi and the API key live in each panel's local file.

### 2. Boot images

Put two BMP images in `custom/` next to your local file: `logo.bmp`, shown on the boot screen at its own size, and `blank_album.bmp`, shown when nothing is playing (200x200 recommended).

### 3. Local file for each panel

```yaml
substitutions:
  device_name: zrated-office-7
  friendly_name: Z-Rated Office 7
  ha_base_url: http://homeassistant.local:8123
  self_media_player: media_player.zrated_office_7_speaker   # this panel's own speaker

packages:
  remote_package:
    url: https://github.com/zembrzycki/crowpanel
    ref: main
    files:
      - zrated-p4-base.yaml
      - zrated-p4-hw.yaml
      - zrated-p4-audio-v1.yaml       # or zrated-p4-audio-v2.yaml for V2.0 boards
    refresh: 300s

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_key

ota:
  - platform: esphome
```

Panels pull the shared files from `main`, so a change pushed here reaches every panel on its next build. Test on one panel first.

### 4. Home Assistant

In **Settings → Devices & Services → ESPHome**, open the device, choose **Configure**, and enable **Allow the device to perform Home Assistant actions**. Without it, no button on the panel does anything.

The entity ids the panel reads are set in the `substitutions:` block of `zrated-p4-base.yaml`:

| Group | Keys |
|---|---|
| Weather | `weather_entity` |
| Climate | `climate_entity`, `hvac_fan_switch`, `outdoor_temp_entity`, `supply_temp_entity`, `climate_min`, `climate_max`, `climate_step` |
| Lights | `room_*_group` and `*_1..3_entity` for kitchen, living, dining, office, bedroom, bathroom and other |
| Media | `media_player_entity`, `home_volume_entity`, `art_url_entity`, `script_volume_up`, `script_volume_down` |
| Stations | `source_1..6_label` and `source_1..6_name` |
| Printer | `printer_prefix` |
| Announcements | `tts_entity`, `self_media_player`, `notification_chime` |
| Colors | `c_bg`, `c_card`, `c_gold`, `c_text` and the other `c_*` values |

Two features need Home Assistant to provide data:

- **Markets.** The tab reads `sensor.zrated_quote_1..5` and `sensor.zrated_chart_1..5`. A quote sensor holds the price and a chart sensor holds a series of closes. The watchlist symbols are kept in `input_text.zrated_symbols`. Any REST source that fills these sensors works.
- **Printer.** The tab reads the sensors of the Bambu Lab integration for Home Assistant, using the entity prefix in `printer_prefix`, and shows a camera snapshot saved to `www/zrated/p1p.jpg`.

### 5. Album art

Album art comes from the [Convert Media Album Art](https://github.com/zembrzycki/convert-media-album-art) integration, which writes a BMP and exposes a sensor with its URL. Set `art_url_entity` to that sensor.

## Building

- ESPHome 2026.9 or newer. Developed against 2026.11.
- Text and icon fonts are downloaded during the build, so the build machine needs internet access.
- The first compile takes several minutes.
- LVGL's stock theme paints a checked button red unless a background is set. Every checkable widget in this configuration sets one, so do the same when you add buttons.

## Related projects

- [Z-Rated scene controller](https://github.com/zembrzycki/zrated-scene-controller): the 4.3" ESP32-S3 version of this dashboard
- [Convert Media Album Art](https://github.com/zembrzycki/convert-media-album-art): Home Assistant integration for album art
- [Desk stand](https://github.com/zembrzycki/waveshare-scene-controller): 3D-printable stand for the 4.3" panel

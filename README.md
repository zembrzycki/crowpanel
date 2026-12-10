Z-Rated CrowPanel 7" design decisions (2026-12-10, revision 6: code written)

Hardware: Elecrow CrowPanel Advanced 7" ESP32-P4 (DHE04107D), 1024x600. Not in hand yet, revision unknown.

Display EK79007 MIPI-DSI, reset 41. Touch GT911, SDA45 SCL46, RST40, INT42. Backlight PWM 31, enable 29.
Wi-Fi via ESP32-C6 SDIO (esp32_hosted), use_psram true.
V1.x audio: NS4168, LRCLK21 BCLK22 DOUT23, amp enable 30 active LOW.
V2.0 audio (from schematic, untested): ES8311 (MCLK24) into NS4263B; amp polarity inferred active high. No Elecrow V2.0 example code.
engineering_sample: true for V1.x, false for V2.0.


<img width="2048" height="1200" alt="Home" src="https://github.com/user-attachments/assets/a2efba53-7713-4f0b-91d5-8be2da41945b" />

<img width="2048" height="1200" alt="Markets" src="https://github.com/user-attachments/assets/23fb9097-1e3b-4cfb-82af-8805bfd8b7a2" />

<img width="2048" height="1200" alt="Printer" src="https://github.com/user-attachments/assets/3e77da16-4f1f-4fb4-816b-75c2d0a8959d" />


zrated-p4-base.yaml (UI), zrated-p4-hw.yaml, zrated-p4-audio-v1.yaml / -v2.yaml: go to root of zrated-scene-controller.
zrated-office-7.yaml: local file, holds all secrets (remote packages cannot).
ha_zrated_p4.yaml: HA package (Alpaca quotes/lines, printer snapshot).

Markets data

Alpaca Basic (free). Replaces the earlier Finnhub idea. Keys only in HA secrets.yaml (alpaca_key_id, alpaca_secret).
Real-time IEX only 08:00-17:00 ET; delayed SIP (15 min) otherwise, to cover 04:00-20:00.
SPY stands in for S&P 500. ANT = Anthropic.
Symbols and labels live in input_text.zrated_symbols (HA package).
Templates tested in HA with sample data; real API calls not yet made.

Behaviour notes

Home volume slider sets Kitchen only; -/+ use the Sonos all-speaker scripts.
Printer is monitor-only (developer LAN mode off). Chamber light and camera snapshot untested.

First power-on checks

Board revision on silkscreen, pick audio file and engineering_sample.
Backlight and touch orientation.
Chime and announcement.
Confirm media_player entity id of the panel; enable "Allow the device to perform Home Assistant actions".
HA: sensor.zrated_quote_1..5 show data; ANT returns.

Feedback history

Rev 1: buttons too large, wanted Montana's light card on Home, shade/fan blocks too bulky.
Rev 2: ceiling fans don't deserve Home space; give it to the media player.
Rev 3: add a Bambu printer tab. Rev 4: add a trading tracker. Rev 5 approved.

Source of truth for current code: github.com/zembrzycki/zrated-scene-controller (z-rated.txt in this project is outdated).

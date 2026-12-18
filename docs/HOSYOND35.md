# Hosyond 3.5-inch ESP32-S3 capacitive touch display, 480 × 320 (experimental)

This is the 3.5-inch ESP32-S3 capacitive touch board sold by Hosyond (LCDWiki SKU **ES3C35P**): a 320 x 480 panel with
an **ST77922** driver on a four-line QSPI bus and **ST7123 capacitive touch** over I2C, on an ESP32-S3 with 16 MB
flash and 8 MB octal PSRAM. It has the same glass size and resolution as the Guition JC3248W535 and the Waveshare
3.5-inch, so the same density and grid, with PSRAM for camera pictures and media artwork.

The board is **experimental**: its file was built from a working ESPHome configuration for this display (with the
ST77922 init sequence from `jlmeredith/ES3C35P`). Tessera firmware has not been tested on a real unit yet.

## Install

Update Tessera Screen Manager and choose **Hosyond · 3.5 inch** (ESP32-S3 3.5 ES3C35P) in **New screen**. Follow
[Easy setup](EASY_SETUP.md) to create a profile with its own name, Wi-Fi references and unique API/OTA keys, then
flash it over USB or download the firmware for ESPHome Web. There is no touch calibration: the touch panel reports
pixels.

The remote package is `packages/hosyond35.yaml`; the checkout entry is `checkout/hosyond35.yaml`. Both combine
`packages/core.yaml` with `packages/boards/hosyond35.yaml`.

A screen you set up by hand from the shared packages needs the board's `BOARD_ID` and a `DEVICE_NAME` equal to its
`esphome: name:`: Tessera knows a screen by the two, and a screen without them can be seen but never takes tiles.
Building from `packages/hosyond35.yaml` sets both.

## Layout and capabilities

- Lying down: 480 x 320, two by two cells, as on the Guition JC3248W535 and Waveshare 3.5-inch. Standing up: 320 x 480,
  one column of three.
- The standard look at 165 dpi (577 diagonal pixels over 3.5 inches).
- Capacitive touch (ST7123 at `0x55`) with hardware interrupt (GPIO47) and reset (GPIO48).
- The backlight is a PWM pin (GPIO41) at 1000 Hz: dimming, standby, night and an alert's flashes work.
- The BOOT key (GPIO0) acts as the standby key.
- Camera pictures, live camera tiles and media artwork, from the PSRAM.
- LVGL draws through a 25 % buffer. Read `sensor.<screen>_heap_free` with a full layout; under 40 KB is too little.

## Pins

| Part | Pins |
| --- | --- |
| QSPI bus (display, ST77922) | CLK GPIO12, data GPIO11, GPIO13, GPIO14, GPIO9, CS GPIO10 |
| I2C bus (touch, ST7123 at 0x55) | SDA GPIO38, SCL GPIO39, INT GPIO47, RST GPIO48 |
| Backlight | GPIO41 |
| Standby key | GPIO0 (BOOT) |

## Still to check on a real unit

- Tessera UI layout, page switches, dimming behaviour and free memory with a full layout.
- Touch axis orientation (`TOUCH_SWAP_XY`, `TOUCH_MIRROR_X`, `TOUCH_MIRROR_Y`) under LVGL rotation, and standing up
  in portrait orientation.

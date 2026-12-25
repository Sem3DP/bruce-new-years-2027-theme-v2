# New Year's 2027 Bruce Theme (M5Stick S3 & T-Embed CC1101)

![New Year's 2027 Bruce Theme Showcase](showcase.gif)

A celebratory **New Year's Eve / 2027** UI pack for **Bruce Firmware** with native assets for **two devices**:

- **M5Stick S3 (`240×135`)** — root folder (`Theme.json`, 15 × `240×105` banners, `240×135` `boot.gif`, `boot.wav`)
- **LilyGO T-Embed CC1101 (`320×170`)** — [`t-embed-cc1101/`](t-embed-cc1101/) subfolder (`Theme.json`, 15 × `320×140` banners, `320×170` `boot.gif`, `boot.wav`, `preview.png`)

## What's Included (Both Devices)

- **`Theme.json`** — RGB565 midnight skyline palette + RGB LED config (champagne gold glow for T-Embed CC1101):
  - `priColor`: `fead` (champagne gold)
  - `secColor`: `7f1f` (sparkler ice cyan)
  - `bgColor`: `0043` (deep midnight navy)
  - `border`: `1`, `label`: `0` (large full-banner mode)
  - `ledColor`: `ffd66b` (warm gold LED effect)
- **15 Full-Width New Year's Tab Wallpapers** — every tab (`wifi`, `ble`, `rf`, `rfid`, `fm`, `ir`, `files`, `gps`, `nrf`, `interpreter`, `clock`, `lora`, `others`, `connect`, `config`) has a midnight sky gradient, bursting fireworks, confetti sparkles, a glowing city skyline, draped champagne-gold string lights, a frosted midnight icon card, and crisp title/subtitle.
  - M5Stick S3: `240×105` PNG (leaves Bruce's status bar clear)
  - T-Embed CC1101: `320×140` PNG (Bruce's recommended height for `320×170`)
- **`boot.gif`** — seamless looping 16-frame animated boot screen with expanding fireworks, falling confetti, and glowing skyline (`240×135` for M5Stick S3, `320×170` for T-Embed CC1101).
- **`boot.wav`** — short 16 kHz mono music-box *Auld Lang Syne* opening chime.
- **`showcase.gif`** — `480×270` animated README demo cycling through the boot screen and all 15 tabs.
- **`preview.png`** — static contact sheet for each device resolution.

## How to Install

### M5Stick S3 (`240×135`)
1. Upload the **root folder's** `Theme.json`, all 15 `.png` banners, `boot.gif`, and `boot.wav` to **LittleFS** (recommended, via `http://bruce.local`) or SD card under `/themes/newyears2027/`.
   - *Tip:* Skip `preview.png`, `showcase.gif`, `README.md`, and `t-embed-cc1101/` to save flash space.
2. On the device, go to **Config → UI Theme** and select **`Theme.json`**.

### LilyGO T-Embed CC1101 (`320×170`)
1. Copy the contents of **`t-embed-cc1101/`** (`Theme.json`, all 15 `.png` banners, `boot.gif`, and `boot.wav`) onto your **SD card** (e.g. `/themes/newyears2027/`) or **LittleFS**.
   - *Tip:* Skip `preview.png` to save space.
2. On the device, go to **Config → UI Theme → SD Card (or LittleFS)** and select **`Theme.json`**.

### Optional Tweaks
- Change `"label": 0` to `"label": 1` or `"border": 1` to `"border": 0` in `Theme.json`.

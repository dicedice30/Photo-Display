# VSYNC framebuffer migration candidate

This is a separate migration branch. The known-working `main` branch and its Arduino ESP32 core 2.0.15 / LovyanGFX 1.1.16 setup are unchanged.

## Target environment
- CrowPanel 7.0 HMI ESP32 Display V3.0, ESP32-S3, 800x480
- Espressif Arduino-ESP32 core 3.3.8 (ESP-IDF 5.x RGB LCD driver)
- Elecrow V3.0 bundled LovyanGFX 1.2.21 with the two patched bus files in `display-patches/LovyanGFX/`

The patch creates two hardware RGB framebuffers, registers the driver's VSYNC callback, and exposes `getFrameBuffer()` and `presentFrameBuffer()`. It is sourced from Elecrow's V3.0 Arduino LovyanGFX library.

## Firmware approach
The candidate subclasses `Panel_RGB` to redirect LovyanGFX scanlines to the back framebuffer. A nested frame scope copies the visible buffer before partial UI changes, then presents the completed frame through the VSYNC API. This preserves the existing JPEG decode, EXIF, slideshow, Wi-Fi upload, gallery, and settings code. The pixel clock remains 15 MHz; it is not increased as part of this migration.

Backlight PWM is switched to the pin-based LEDC API required by Arduino-ESP32 3.x.

## Install requirements — do not overwrite your fallback yet
1. Keep the existing sketch and ESP32 core 2.0.15 / LovyanGFX 1.1.16 installation intact.
2. Install ESP32 by Espressif Systems version 3.3.8 in Arduino Boards Manager.
3. Install Elecrow's V3.0 Arduino LovyanGFX library (version 1.2.21). Copy the two files in `display-patches/LovyanGFX/` over the corresponding files in `LovyanGFX/src/lgfx/v1/platforms/esp32s3/`.
4. Select ESP32S3 Dev Module, Flash 4MB, PSRAM OPI PSRAM, and keep USB CDC On Boot disabled for the CH340 serial interface.
5. Copy `CODE` into a folder named `PhotoDisplay` as `PhotoDisplay.ino`.

## Validation status
**Not yet compiled or tested on your physical V3.0 panel.** Treat this as a migration candidate, not a verified replacement. Do not upload until it compiles. If it fails, switch back to `main` and restore the existing LovyanGFX 1.1.16 / ESP32 core 2.0.15 environment.

The Elecrow bus patch and the ESP-IDF RGB API dependency must be used together. Stock LovyanGFX 1.1.16 does not provide this VSYNC framebuffer interface.

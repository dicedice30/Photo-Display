[README.md](https://github.com/user-attachments/files/36340520/README.md)
# Photo-Display — firmware 2.0

Digital photo frame for the **CrowPanel 7.0" HMI ESP32 Display V3.0** (ESP32-S3, 800×480, GT911 touch).

## Files

| File | Purpose |
|---|---|
| `PhotoFrame.ino` | The whole firmware (replaces `CODE`). Put it in a sketch folder named `PhotoFrame`. |
| `touch.h` | Your existing touch driver tab — unchanged, keep it next to the `.ino`. |

## Arduino IDE setup

Same environment as the VSYNC branch:

- **Board:** ESP32S3 Dev Module, Espressif core **3.3.x**
- **Flash size:** 4MB — **Partition scheme: Huge APP (3MB No OTA/1MB SPIFFS)**
- **PSRAM:** OPI PSRAM — **USB CDC On Boot:** Disabled
- **Libraries:** Elecrow V3.0 LovyanGFX with the two patched `Bus_RGB` files, JPEGDEC 1.8.x, PCA9557
- The separate **QRCode** library (and `qrcode.h` / `qrcode.c`) is **no longer needed** — the QR code is drawn by LovyanGFX.

## SD card

```
/photos/     your pictures (.jpg / .jpeg)
/startup/    optional greeting, startup_frame_00.jpg … startup_frame_08.jpg (see STARTUP-SCREEN.md)
/.frame/     made by the frame: photo index and thumbnail cache (safe to delete)
```

## Using the frame

- **Touch a photo** for the controls: previous / pause / next, **Add Photos**, **Library**, **Settings**. They hide again after a few seconds.
- **Swipe** left or right to change photo.
- **Library** shows thumbnails; tap one to view it, delete it, or jump the slideshow to it.
- **Settings**
  - *Slideshow:* time per photo, order (shuffle / oldest / newest), fade / slide / cut, blurred or black edges or fill-screen, pairing of tall photos, date-and-place caption.
  - *Display:* brightness, clock, time zone, night rest (screen off between two hours; touch to wake).
  - *Wi-Fi:* pick a network from a list, type the password, show the QR code.
  - *About:* storage, address, re-read card, colour test, restart.
- **Website** (`http://photoframe.local` or the address on the QR screen): send photos, see and delete what is on the frame, previous / pause / next, and every setting.
  Photos are resized in the browser to 1600 px before sending (keeps date, place and rotation); untick the box to send originals. PNG and WebP are converted to JPEG.

## What changed from 1.x

- Everything is drawn off-screen and swapped at VSYNC; small changes only copy the rows that changed.
- Photo decoding, thumbnails and the SD scan run in a background task; the website runs in another. Touch never waits for a photo or an upload.
- The next slide is decoded ahead of time, so changes are immediate, with a fade or slide.
- Smooth (bilinear) scaling; small photos no longer show gaps.
- Photo details are cached in `/.frame/index.bin`, so start-up does not re-read every file.
- Wi-Fi connects in the background and reconnects by itself; saved Wi-Fi and brightness carry over from 1.x.
- Uploads are written to a temporary file and only appear when complete; names are tidied and never overwrite.
- Limits: 600 photos, file names up to 79 characters, files beginning with `.` are ignored.

## Tunables (top of `PhotoFrame.ino`)

`TRANSITION_MS`, `OVERLAY_MS`, `IDLE_RETURN_MS`, `SD_SPI_HZ` (drop to `4000000` if the card gives read errors), `MAX_PHOTOS`, `FRAME_HOSTNAME`.

## Status

Compiled and exercised on a PC against stand-ins for the ESP32 libraries (real LovyanGFX and JPEGDEC sources). **Not yet compiled for, or run on, the ESP32-S3 itself** — keep the previous `CODE` as a fallback until it has been flashed and checked.

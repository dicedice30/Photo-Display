# Photo-Display

## QR code source

The QR code generator is included directly in this repository as `qrcode.h` and `qrcode.c` (QRCode by Richard Moore, MIT license). No separate QRCode installation through Arduino Library Manager is required.

Keep `CODE`, `qrcode.h`, and `qrcode.c` together in the Arduino sketch folder. The sketch includes the local header and Arduino compiles the C source automatically. Keep `QRCODE-LICENSE.txt` with the project.

After Wi-Fi connects successfully, the frame displays a QR code for its current local website address. A phone must be connected to the same Wi-Fi network to open it.

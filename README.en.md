# Demir Drop

**Wireless file transfer between iPhone and Windows over your local network.** Share photos, videos, folders, text and links without a cloud account. Safari is all you need on the iPhone.

[Download for Windows x64](https://github.com/berkdemir18/Demir-Drop/releases/latest) · [Türkçe](README.md) · [Report an issue](https://github.com/berkdemir18/Demir-Drop/issues/new)

![Demir Drop on Windows with a sample pairing code](docs/img/pc.webp)

## Quick start

1. Extract the ZIP on Windows 10 or 11 and launch `DemirDrop.exe`. The app uses WebView2. Windows may warn you because the executable is unsigned.
2. Connect both devices to the same trusted network. Allow the app to receive local connections on TCP port 8765.
3. Scan the QR code in your own app with the iPhone camera. The screenshot above uses a dummy address. The interface is in Turkish.

> [!IMPORTANT]
> Transfers use **unencrypted HTTP**. Use trusted networks only. Anyone with the pairing URL and network access to your PC can access transfers. Keep the QR code, URLs and settings file private.

## Send a file

- **From iPhone** — Tap **Fotoğraf veya dosya seç** in Safari. Files arrive in `Downloads\iPhone Drop`. Text sent from your phone goes to the Windows clipboard.
- **From Windows** — Drag a file onto the window, or right-click and select **Send to → iPhone'a At**. Tap **Kabul Et** to accept or **Reddet** to decline. Folders are zipped automatically.
- **Original photos** — Safari may convert HEIC images to JPEG. Use the Shortcuts instructions under **Paylaş menüsüne ekle** to send originals.

Keep the Safari page open to see incoming transfers. If the PC's IP address changes, scan the new code. Guest Wi-Fi may block communication between devices. Closing the desktop window leaves the app in the system tray.

## Development

Run on Windows with Python 3.12.

```powershell
python -m pip install -r requirements.txt
python -m unittest test_demirdrop
pythonw demirdrop.pyw
.\derle.ps1 -Surum 1.1.0
```

[MIT license](LICENSE) · [Manrope license](docs/Manrope-OFL.txt)

Developed with AI assistance. Independent project, unaffiliated with Apple. Demir Drop does not use the AirDrop protocol.

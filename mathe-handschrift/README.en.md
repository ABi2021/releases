<img src="icon.png" width="96" align="right" alt="App icon">

# Mathe-Handschrift (math handwriting)

Android keyboard for writing formulas with a pen (e.g. S Pen). A number pad on the left, a
writing area on the right. Handwriting is recognized on the device and inserted into the text
field as LaTeX (`\frac{1}{2}`) or as text (`(a+b)/c`). German and English.

*Deutsche Version: [README.md](README.md)*

- Fractions with a horizontal line (numerator above, denominator below), including compound
  fractions and slanted or curved fraction lines
- −, = and + are recognized by their shape; an x between fractions becomes ·
- Only the pen writes, fingers and palm are ignored (✋ turns on finger writing)
- The pen's eraser button removes strokes
- $ key for the LaTeX math environment
- Your writing survives rotating the device
- German and English, follows the device language by default, switchable in the app

## Together with MatheTastatur

The app works well with [MatheTastatur](../mathetastatur/README.en.md) (math symbols, Greek
letters, units, LaTeX). Both apps can be installed independently. If both are installed and
enabled as keyboards, the switch key shows the other app's icon and switches there with a
single tap. Without MatheTastatur, it goes to the previous keyboard.

## Download and install

1. Download the latest `mathe-handschrift-<version>.apk` from
   [Releases](https://github.com/ABi2021/releases/releases) to your Android device.
2. Open the file. The first time, Android asks whether your browser or file manager may install
   apps (“Install unknown apps”); allow it once.
3. Open the app and follow the steps: enable the keyboard, select it and download the
   handwriting model (once, about 20 MB, internet connection required).

Updates are installed the same way over the existing app.
Requires Android 8.0 or newer and a 64-bit ARM device (arm64-v8a). Best with a pen.

### Checksum

Each APK has a SHA-256 checksum (`.sha256` file in the release). To check it on Windows:

```powershell
Get-FileHash .\mathe-handschrift-1.1.0.apk -Algorithm SHA256
```

Signing certificate (SHA-256):
`22001b2ed48a4ee67c1a1887e399631e809b3e53fa64c3a30718beffb574bd8b`

## Versions

See [CHANGELOG.md](CHANGELOG.md) (German).

## License, contact, privacy

- © 2026 Alexander Billner, [MIT License](LICENSE) for the app's own code
- Contact: support@alexander-billner.de
- **Google ML Kit Digital Ink Recognition** (© Google LLC) does the recognition. It is used
  under the [ML Kit Terms of Service](https://developers.google.com/ml-kit/terms) and is not
  open source. Open-source components from Google shipped with it are licensed under the
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
- Privacy: handwriting is recognized on the device; what you write is not sent to the
  internet. The app itself does not collect personal data. On first start ML Kit downloads the
  recognition model from Google servers and sends diagnostic and usage data to Google (device
  and app information, performance metrics, API configuration, configured language, error
  codes), according to Google encrypted and not shared with third parties, see
  [ML Kit Data Disclosure](https://developers.google.com/ml-kit/android-data-disclosure).
  Only the settings and, for troubleshooting, the most recently written strokes are stored on
  the device; both are deleted on uninstall.

No warranty for any information.

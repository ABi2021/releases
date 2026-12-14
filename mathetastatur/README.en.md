<img src="icon.png" width="96" align="right" alt="App icon">

# MatheTastatur (math keyboard)

Android on-screen keyboard for math symbols, Greek letters, units, superscript and subscript
characters and LaTeX fractions. Made for tablets and phones, for writing in Word, Overleaf,
note apps and anywhere else you type text. German and English.

*Deutsche Version: [README.md](README.md)*

- Tabs “123” (digits and letters), “Math”, “Greek”, “Units”, “x² Sup”, “x₂ Sub” and “½ LaTeX”
- Long press shows a character's name and copies it
- Units: long press on a prefix inserts the power of ten (µ → ·10⁻⁶)
- LaTeX templates with field navigation: type the numerator, ⇥ jumps to the denominator and past the fraction
- With a hardware keyboard: superscript/subscript mode for whole input
- German and English, follows the device language by default, switchable in the app
- No internet access, no data collection

## Together with Mathe-Handschrift

The app works well with [Mathe-Handschrift](../mathe-handschrift/README.en.md) (write formulas
with the pen). Both apps can be installed independently. If both are installed and enabled as
keyboards, the key at the bottom left switches to the other one with a single tap. Without the
handwriting app, the same key goes to the previous keyboard.

## Download and install

1. Download the latest `mathetastatur-<version>.apk` from
   [Releases](https://github.com/ABi2021/releases/releases) to your Android device.
2. Open the file. The first time, Android asks whether your browser or file manager may install
   apps (“Install unknown apps”); allow it once.
3. Open the app and follow the two steps: enable the keyboard in settings, then select it.

Updates are installed the same way over the existing app.
Requires Android 8.0 or newer.

### Checksum

Each APK has a SHA-256 checksum (`.sha256` file in the release). To check it on Windows:

```powershell
Get-FileHash .\mathetastatur-1.1.0.apk -Algorithm SHA256
```

Signing certificate (SHA-256):
`22001b2ed48a4ee67c1a1887e399631e809b3e53fa64c3a30718beffb574bd8b`

## Versions

See [CHANGELOG.md](CHANGELOG.md) (German).

## License, contact, privacy

- © 2026 Alexander Billner, [MIT License](LICENSE)
- Contact: support@alexander-billner.de
- The app has no internet permission and does not collect, store or send any personal data.
  Only its own settings are stored on the device.
- No third-party libraries.

No warranty for any information.

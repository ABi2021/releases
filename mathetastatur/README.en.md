<img src="icon.png" width="96" align="right" alt="App icon">

# MatheTastatur (math keyboard)

On-screen keyboard for math symbols, Greek letters, units, superscript and subscript
characters and LaTeX fractions, for writing in Word, Overleaf, note apps and anywhere else
you type text. It is available for two platforms:

| Platform | Version | Download |
|---|---|---|
| [Android](#android) (tablet and phone) | 1.1.0 | `mathetastatur-<version>.apk` |
| [Windows](#windows) (PC) | 1.3.0 | `MatheTastatur-Windows-<version>.exe` |

Both are under [Releases](https://github.com/ABi2021/releases/releases). The version numbers
are separate because the two programs evolve independently.

*Deutsche Version: [README.md](README.md)*

## Android

On-screen keyboard (input method) for tablets and phones. German and English.

- Tabs “123” (digits and letters), “Math”, “Greek”, “Units”, “x² Sup”, “x₂ Sub” and “½ LaTeX”
- Long press shows a character's name and copies it
- Units: long press on a prefix inserts the power of ten (µ → ·10⁻⁶)
- LaTeX templates with field navigation: type the numerator, ⇥ jumps to the denominator and past the fraction
- With a hardware keyboard: superscript/subscript mode for whole input
- German and English, follows the device language by default, switchable in the app
- No internet access, no data collection

### Together with Mathe-Handschrift

The app works well with [Mathe-Handschrift](../mathe-handschrift/README.en.md) (write formulas
with the pen). Both apps can be installed independently. If both are installed and enabled as
keyboards, the key at the bottom left switches to the other one with a single tap. Without the
handwriting app, the same key goes to the previous keyboard.

### Download and install

1. Download the latest `mathetastatur-<version>.apk` from
   [Releases](https://github.com/ABi2021/releases/releases) to your Android device.
2. Open the file. The first time, Android asks whether your browser or file manager may install
   apps (“Install unknown apps”); allow it once.
3. Open the app and follow the two steps: enable the keyboard in settings, then select it.

Updates are installed the same way over the existing app.
Requires Android 8.0 or newer.

#### Checksum

Each APK has a SHA-256 checksum (`.sha256` file in the release). To check it on Windows:

```powershell
Get-FileHash .\mathetastatur-1.1.0.apk -Algorithm SHA256
```

Signing certificate (SHA-256):
`22001b2ed48a4ee67c1a1887e399631e809b3e53fa64c3a30718beffb574bd8b`

## Windows

A floating window that always stays on top but never takes the focus: clicking a key types
the character straight into the program where your cursor is.

- Tabs “Mathe”, “Griechisch”, “Einheiten”, “x² Hoch”, “x₂ Tief” and “½ Brüche” (LaTeX)
- Right-click copies a character; on a prefix it inserts the power of ten (µ → ·10⁻⁶)
- Superscript and subscript mode for the real keyboard: `x2` becomes `x²`, `H2O` becomes `H₂O`
- LaTeX fractions with field navigation, also nested
- Shortcuts: `Ctrl+Alt+K` show/hide, `Ctrl+Alt+H` superscript, `Ctrl+Alt+T` subscript,
  `Ctrl+Alt+B` new fraction, `Ctrl+Alt+N` next field, `Esc` ends superscript/subscript
- Notification area icon with menu, optional start with Windows
- German only. No internet access, no data collection

### Download and run

1. Download the latest `MatheTastatur-Windows-<version>.exe` from
   [Releases](https://github.com/ABi2021/releases/releases) and put it in a fixed place
   (e.g. `Documents\MatheTastatur`). No installation needed.
2. Double-click to start. The file is not signed, so Windows SmartScreen may warn on first
   start: “More info” → “Run anyway”.
3. Only turn on “Mit Windows starten” (start with Windows) in the notification area menu once
   the file is in its fixed place; autostart remembers the path.

Updates: quit the program from the notification area menu and replace the exe with the new one.
Requires Windows 10 or 11 (the needed .NET Framework 4 is included).

#### Checksum

Each exe has a SHA-256 checksum (`.sha256` file in the release). To check it:

```powershell
Get-FileHash .\MatheTastatur-Windows-1.3.0.exe -Algorithm SHA256
```

## Versions

See [CHANGELOG.md](CHANGELOG.md) (German).

## License, contact, privacy

- © 2026 Alexander Billner, [MIT License](LICENSE)
- Contact: support@alexander-billner.de
- The app has no internet permission and does not collect, store or send any personal data.
  Only its own settings are stored on the device.
- Windows: no internet access, no data collection. Only its own settings are stored in
  `%APPDATA%\MatheTastatur\settings.txt` and, if turned on, the autostart entry in the
  registry. The program reads key presses only while superscript or subscript mode is on, and
  passes them on converted.
- No third-party libraries.

No warranty for any information.

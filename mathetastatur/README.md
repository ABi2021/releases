<img src="icon.png" width="96" align="right" alt="App-Icon">

# MatheTastatur

Android-Bildschirmtastatur für Mathe-Zeichen, griechische Buchstaben, Einheiten,
hoch- und tiefgestellte Zeichen und LaTeX-Brüche. Gedacht für Tablet und Smartphone,
zum Schreiben in Word, Overleaf, Notizen-Apps und überall, wo Text eingegeben wird. Deutsch und Englisch.

*English version: [README.en.md](README.en.md)*

- Reiter „123“ (Ziffern und Buchstaben), „Mathe“, „Griech.“, „Einheiten“, „x² Hoch“, „x₂ Tief“ und „½ LaTeX“
- Langes Drücken zeigt den Namen eines Zeichens und kopiert es
- Einheiten: Präfix lang drücken fügt die Zehnerpotenz ein (µ → ·10⁻⁶)
- LaTeX-Vorlagen mit Feld-Navigation: Zähler schreiben, ⇥ springt in den Nenner und hinter den Bruch
- Mit angeschlossener Hardware-Tastatur: Hoch-/Tief-Modus für ganze Eingaben
- Deutsch und Englisch, Standard ist die Gerätesprache, umschaltbar in der App
- Kein Internetzugriff, keine Datenerhebung

## Zusammen mit der Mathe-Handschrift

Die App passt zur [Mathe-Handschrift](../mathe-handschrift/README.md) (Formeln mit dem Stift
schreiben). Beide Apps sind unabhängig voneinander installierbar. Sind beide installiert und
als Tastatur aktiviert, wechselt die Taste unten links mit einem Tipp zur jeweils anderen.
Ohne die Handschrift-App führt dieselbe Taste zur vorigen Tastatur.

## Herunterladen und installieren

1. Unter [Releases](https://github.com/ABi2021/releases/releases) die neueste
   `mathetastatur-<version>.apk` auf das Android-Gerät laden.
2. Datei öffnen. Beim ersten Mal fragt Android, ob der Browser bzw. Dateimanager Apps
   installieren darf („Unbekannte Apps installieren“); das einmal erlauben.
3. App öffnen und den beiden Schritten folgen: Tastatur in den Einstellungen aktivieren,
   dann auswählen.

Updates werden genauso über die vorhandene App installiert.
Voraussetzung: Android 8.0 oder neuer.

### Prüfsumme

Jede APK hat eine SHA-256-Prüfsumme (`.sha256`-Datei im Release). Prüfen unter Windows:

```powershell
Get-FileHash .\mathetastatur-1.1.0.apk -Algorithm SHA256
```

Signaturzertifikat (SHA-256):
`22001b2ed48a4ee67c1a1887e399631e809b3e53fa64c3a30718beffb574bd8b`

## Versionen

Siehe [CHANGELOG.md](CHANGELOG.md).

## Lizenz, Kontakt, Datenschutz

- © 2026 Alexander Billner, [MIT-Lizenz](LICENSE)
- Kontakt: support@alexander-billner.de
- Die App hat keine Internetberechtigung und erhebt, speichert oder sendet keine persönlichen
  Daten. Gespeichert werden nur die eigenen Einstellungen auf dem Gerät.
- Keine Bibliotheken von Drittanbietern.

Alle Angaben ohne Gewähr.

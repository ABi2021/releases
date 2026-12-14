<img src="icon.png" width="96" align="right" alt="App-Icon">

# MatheTastatur

Bildschirmtastatur für Mathe-Zeichen, griechische Buchstaben, Einheiten,
hoch- und tiefgestellte Zeichen und LaTeX-Brüche, zum Schreiben in Word, Overleaf,
Notizen-Apps und überall, wo Text eingegeben wird. Es gibt sie für zwei Plattformen:

| Plattform | Version | Download |
|---|---|---|
| [Android](#android) (Tablet und Smartphone) | 1.1.0 | `mathetastatur-<version>.apk` |
| [Windows](#windows) (PC) | 1.3.0 | `MatheTastatur-Windows-<version>.exe` |

Beide stehen unter [Releases](https://github.com/ABi2021/releases/releases). Die
Versionsnummern laufen getrennt, weil sich die beiden Programme unabhängig weiterentwickeln.

*English version: [README.en.md](README.en.md)*

## Android

Bildschirmtastatur (Eingabemethode) für Tablet und Smartphone. Deutsch und Englisch.

- Reiter „123“ (Ziffern und Buchstaben), „Mathe“, „Griech.“, „Einheiten“, „x² Hoch“, „x₂ Tief“ und „½ LaTeX“
- Langes Drücken zeigt den Namen eines Zeichens und kopiert es
- Einheiten: Präfix lang drücken fügt die Zehnerpotenz ein (µ → ·10⁻⁶)
- LaTeX-Vorlagen mit Feld-Navigation: Zähler schreiben, ⇥ springt in den Nenner und hinter den Bruch
- Mit angeschlossener Hardware-Tastatur: Hoch-/Tief-Modus für ganze Eingaben
- Deutsch und Englisch, Standard ist die Gerätesprache, umschaltbar in der App
- Kein Internetzugriff, keine Datenerhebung

### Zusammen mit der Mathe-Handschrift

Die App passt zur [Mathe-Handschrift](../mathe-handschrift/README.md) (Formeln mit dem Stift
schreiben). Beide Apps sind unabhängig voneinander installierbar. Sind beide installiert und
als Tastatur aktiviert, wechselt die Taste unten links mit einem Tipp zur jeweils anderen.
Ohne die Handschrift-App führt dieselbe Taste zur vorigen Tastatur.

### Herunterladen und installieren

1. Unter [Releases](https://github.com/ABi2021/releases/releases) die neueste
   `mathetastatur-<version>.apk` auf das Android-Gerät laden.
2. Datei öffnen. Beim ersten Mal fragt Android, ob der Browser bzw. Dateimanager Apps
   installieren darf („Unbekannte Apps installieren“); das einmal erlauben.
3. App öffnen und den beiden Schritten folgen: Tastatur in den Einstellungen aktivieren,
   dann auswählen.

Updates werden genauso über die vorhandene App installiert.
Voraussetzung: Android 8.0 oder neuer.

#### Prüfsumme

Jede APK hat eine SHA-256-Prüfsumme (`.sha256`-Datei im Release). Prüfen unter Windows:

```powershell
Get-FileHash .\mathetastatur-1.1.0.apk -Algorithm SHA256
```

Signaturzertifikat (SHA-256):
`22001b2ed48a4ee67c1a1887e399631e809b3e53fa64c3a30718beffb574bd8b`

## Windows

Schwebendes Fenster, das immer im Vordergrund bleibt, aber nie den Fokus nimmt: Ein Klick auf
eine Taste schreibt das Zeichen direkt in das Programm, in dem gerade der Cursor steht.

- Reiter „Mathe“, „Griechisch“, „Einheiten“, „x² Hoch“, „x₂ Tief“ und „½ Brüche“ (LaTeX)
- Rechtsklick kopiert ein Zeichen; bei Präfixen fügt er die Zehnerpotenz ein (µ → ·10⁻⁶)
- Hoch- und Tief-Modus für die echte Tastatur: `x2` wird zu `x²`, `H2O` zu `H₂O`
- LaTeX-Brüche mit Feld-Navigation, auch verschachtelt
- Tastenkürzel: `Strg+Alt+K` ein-/ausblenden, `Strg+Alt+H` hoch, `Strg+Alt+T` tief,
  `Strg+Alt+B` neuer Bruch, `Strg+Alt+N` nächstes Feld, `Esc` beendet Hoch/Tief
- Symbol im Infobereich mit Menü, auf Wunsch Start mit Windows
- Nur Deutsch. Kein Internetzugriff, keine Datenerhebung

### Herunterladen und starten

1. Unter [Releases](https://github.com/ABi2021/releases/releases) die neueste
   `MatheTastatur-Windows-<version>.exe` laden und an einen festen Ort legen
   (z. B. `Dokumente\MatheTastatur`). Eine Installation ist nicht nötig.
2. Doppelklick startet das Programm. Da die Datei nicht signiert ist, kann Windows
   SmartScreen beim ersten Start warnen: „Weitere Informationen“ → „Trotzdem ausführen“.
3. „Mit Windows starten“ im Menü des Infobereichs erst einschalten, wenn die Datei an ihrem
   festen Ort liegt; der Autostart merkt sich den Pfad.

Updates: Programm über das Infobereich-Menü beenden und die exe durch die neue ersetzen.
Voraussetzung: Windows 10 oder 11 (das nötige .NET Framework 4 ist dort enthalten).

#### Prüfsumme

Jede exe hat eine SHA-256-Prüfsumme (`.sha256`-Datei im Release). Prüfen:

```powershell
Get-FileHash .\MatheTastatur-Windows-1.3.0.exe -Algorithm SHA256
```

## Versionen

Siehe [CHANGELOG.md](CHANGELOG.md).

## Lizenz, Kontakt, Datenschutz

- © 2026 Alexander Billner, [MIT-Lizenz](LICENSE)
- Kontakt: support@alexander-billner.de
- Die App hat keine Internetberechtigung und erhebt, speichert oder sendet keine persönlichen
  Daten. Gespeichert werden nur die eigenen Einstellungen auf dem Gerät.
- Windows: kein Internetzugriff, keine Datenerhebung. Gespeichert werden nur die eigenen
  Einstellungen in `%APPDATA%\MatheTastatur\settings.txt` und, falls eingeschaltet, der
  Autostart-Eintrag in der Registry. Tastendrücke liest das Programm nur, solange der Hoch- oder
  Tief-Modus aktiv ist, und gibt sie umgewandelt weiter.
- Keine Bibliotheken von Drittanbietern.

Alle Angaben ohne Gewähr.

<img src="icon.png" width="96" align="right" alt="App-Icon">

# Mathe-Handschrift

Android-Tastatur zum Schreiben von Formeln mit dem Stift (z. B. S Pen). Links ein
Ziffernblock, rechts ein Schreibfeld. Die Handschrift wird auf dem Gerät erkannt und als
LaTeX (`\frac{1}{2}`) oder als Text (`(a+b)/c`) ins Textfeld eingefügt. Deutsch und Englisch.

*English version: [README.en.md](README.en.md)*

- Brüche mit einem waagerechten Strich (Zähler oben, Nenner unten), auch Doppelbrüche
  und schräg oder gewölbt gezogene Bruchstriche
- Rechenzeichen −, = und + werden an ihrer Form erkannt; ein x zwischen Brüchen wird zu ·
- Es schreibt nur der Stift, Finger und Handballen werden ignoriert (✋ schaltet Finger zu)
- Radierer-Taste am Stift löscht Striche
- $-Taste für die Mathe-Umgebung in LaTeX
- Geschriebenes bleibt beim Drehen des Geräts erhalten
- Deutsch und Englisch, Standard ist die Gerätesprache, umschaltbar in der App

## Zusammen mit der MatheTastatur

Die App passt zur [MatheTastatur](../mathetastatur/README.md) (Mathe-Zeichen, griechische
Buchstaben, Einheiten, LaTeX). Beide Apps sind unabhängig voneinander installierbar. Sind
beide installiert und als Tastatur aktiviert, zeigt die Wechseltaste das Symbol der anderen
App und wechselt mit einem Tipp dorthin. Ohne die MatheTastatur führt sie zur vorigen Tastatur.

## Herunterladen und installieren

1. Unter [Releases](https://github.com/ABi2021/releases/releases) die neueste
   `mathe-handschrift-<version>.apk` auf das Android-Gerät laden.
2. Datei öffnen. Beim ersten Mal fragt Android, ob der Browser bzw. Dateimanager Apps
   installieren darf („Unbekannte Apps installieren“); das einmal erlauben.
3. App öffnen und den Schritten folgen: Tastatur aktivieren, auswählen und das
   Handschriftmodell laden (einmalig rund 20 MB, Internetverbindung nötig).

Updates werden genauso über die vorhandene App installiert.
Voraussetzung: Android 8.0 oder neuer, 64-Bit-ARM-Gerät (arm64-v8a). Am besten mit Stift.

### Prüfsumme

Jede APK hat eine SHA-256-Prüfsumme (`.sha256`-Datei im Release). Prüfen unter Windows:

```powershell
Get-FileHash .\mathe-handschrift-1.1.0.apk -Algorithm SHA256
```

Signaturzertifikat (SHA-256):
`22001b2ed48a4ee67c1a1887e399631e809b3e53fa64c3a30718beffb574bd8b`

## Versionen

Siehe [CHANGELOG.md](CHANGELOG.md).

## Lizenz, Kontakt, Datenschutz

- © 2026 Alexander Billner, [MIT-Lizenz](LICENSE) für den eigenen Code der App
- Kontakt: support@alexander-billner.de
- **Google ML Kit Digital Ink Recognition** (© Google LLC) übernimmt die Erkennung. Es steht
  unter den [ML-Kit-Nutzungsbedingungen](https://developers.google.com/ml-kit/terms) und ist
  kein Open Source. Mitgelieferte Open-Source-Komponenten von Google stehen unter der
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
- Datenschutz: Die Handschrift wird auf dem Gerät erkannt; was man schreibt, wird nicht ins
  Internet gesendet. Die App selbst erhebt keine persönlichen Daten. ML Kit lädt beim ersten
  Start das Erkennungsmodell von Servern von Google und übermittelt Diagnose- und
  Nutzungsdaten an Google (Geräte- und App-Informationen, Leistungswerte, API-Konfiguration,
  eingestellte Sprache, Fehlercodes), laut Google verschlüsselt und ohne Weitergabe an
  Dritte, siehe [ML Kit Data Disclosure](https://developers.google.com/ml-kit/android-data-disclosure).
  Auf dem Gerät gespeichert werden nur die Einstellungen und, zur Fehlersuche, die zuletzt
  geschriebenen Striche; beides wird beim Deinstallieren gelöscht.

Alle Angaben ohne Gewähr.

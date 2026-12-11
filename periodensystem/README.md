<img src="icon.png" width="96" align="right" alt="App-Icon">

# Periodensystem

Android-App mit dem Periodensystem der Elemente in Standarddarstellung, für Studium und
Nachschlagen. Deutsch und Englisch.

*English version: [README.en.md](README.en.md)*

- Periodensystem mit Lanthanoiden und Actinoiden, Hoch- und Querformat, Zoom
- Farbige Kategorien mit Erklärung, Kennzeichnung radioaktiver (☢) und künstlicher (⚗) Elemente
- Details je Element: Nuklidsymbol, Schalenmodell mit Valenzelektronen (formale oder
  chemische Zählweise umschaltbar), Atommasse,
  Elektronenkonfiguration, Elektronegativität, Aggregatzustand, Schmelz- und Siedepunkt,
  Dichte, Entdeckung, Herkunft des Namens, praktische Verwendung mit Quellen

## Herunterladen und installieren

1. Unter [Releases](https://github.com/ABi2021/releases/releases) die neueste
   `periodensystem-<version>.apk` auf das Android-Gerät laden.
2. Datei öffnen. Beim ersten Mal fragt Android, ob der Browser bzw. Dateimanager Apps
   installieren darf („Unbekannte Apps installieren“); das einmal erlauben.
3. Installieren. Updates werden genauso über die vorhandene App installiert.

Voraussetzung: Android 10 oder neuer. Der Sprachumschalter in der App braucht Android 13.

### Prüfsumme

Jede APK hat eine SHA-256-Prüfsumme (`.sha256`-Datei im Release). Prüfen unter Windows:

```powershell
Get-FileHash .\periodensystem-1.0.0.apk -Algorithm SHA256
```

Signaturzertifikat (SHA-256):
`df77a4e801203af31ff0e400e0b0a791877bf87aa78c4e1538def003ba53bcd0`

## Versionen

Siehe [CHANGELOG.md](CHANGELOG.md).

## Daten und Lizenzen

- Die Elementdaten der App liegen in [data/elements.json](data/elements.json). Sie beruhen auf
  [Periodic-Table-JSON](https://github.com/Bowserinator/Periodic-Table-JSON) von Bowserinator
  (überwiegend aus Wikipedia), lizenziert unter
  [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Für die App wurden sie
  angepasst und ergänzt (deutsche Namen, Massenzahlen der Nuklidsymbole, Kategorien,
  Entdeckung, Schalenbesetzung, Valenzelektronen, Texte zu Verwendung und Namensherkunft). Die angepasste
  Fassung steht ebenfalls unter CC BY-SA 3.0, siehe [data/LICENSE.md](data/LICENSE.md).
- Die Texte zu praktischer Verwendung und Namensherkunft sind eigene Zusammenfassungen nach
  den Elementseiten der [Royal Society of Chemistry](https://periodic-table.rsc.org/) und der
  [Wikipedia-Liste der Namensherkunft](https://en.wikipedia.org/wiki/List_of_chemical_element_name_etymologies).
- Verwendete Bibliotheken (Kotlin, Jetpack Compose, AndroidX):
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Alle Angaben ohne Gewähr.

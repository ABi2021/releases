<img src="icon.png" width="96" align="right" alt="App icon">

# Periodensystem (Periodic Table)

Android app showing the periodic table of the elements in its standard layout, for study and
quick reference. German and English.

*Deutsche Version: [README.md](README.md)*

- Periodic table with lanthanides and actinides, portrait and landscape, zoom
- Colour-coded categories with explanations, markers for radioactive (☢) and synthetic (⚗)
  elements
- Details for each element: nuclide symbol, shell model with valence electrons (formal or
  chemical counting, switchable), atomic mass, electron configuration, electronegativity,
  state of matter, melting and boiling point, density, discovery, origin of the name,
  practical uses with sources

### Valence electrons

The shell model highlights the valence electrons on every shell they occupy (n = period):

- **Formal** (e.g. for coordination chemistry): main groups ns + np, d block ns + (n−1)d
  (equals the group number, e.g. palladium 10), f block additionally (n−2)f.
- **Chemical** (as in school chemistry): only the electrons that typically take part in
  bonding. This differs from the formal count for group 12 (2), the lanthanides (3) and the
  actinides (typical oxidation state, e.g. U 6, Pu 4).

## Download and install

1. Download the latest `periodensystem-<version>.apk` from
   [Releases](https://github.com/ABi2021/releases/releases) to your Android device.
2. Open the file. The first time, Android asks whether your browser or file manager may
   install apps ("Install unknown apps"); allow it once.
3. Install. Updates are installed the same way, over the existing app.

Requires Android 10 or newer. The in-app language switch needs Android 13.

### Checksum

Each APK comes with a SHA-256 checksum (`.sha256` file in the release). To check it on
Windows:

```powershell
Get-FileHash .\periodensystem-1.0.0.apk -Algorithm SHA256
```

Signing certificate (SHA-256):
`df77a4e801203af31ff0e400e0b0a791877bf87aa78c4e1538def003ba53bcd0`

## Versions

See [CHANGELOG.md](CHANGELOG.md) (in German).

## Data and licences

- The element data used by the app is in [data/elements.json](data/elements.json). It is based
  on [Periodic-Table-JSON](https://github.com/Bowserinator/Periodic-Table-JSON) by Bowserinator
  (mostly from Wikipedia), licensed under
  [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). It was adapted and extended
  for the app (German names, mass numbers for the nuclide symbols, categories, discovery,
  shell occupancy, valence electrons, texts on uses and name origin). The adapted version is
  also licensed under CC BY-SA 3.0, see [data/LICENSE.md](data/LICENSE.md).
- The texts on practical uses and name origin are our own summaries based on the element
  pages of the [Royal Society of Chemistry](https://periodic-table.rsc.org/) and the
  [Wikipedia list of name etymologies](https://en.wikipedia.org/wiki/List_of_chemical_element_name_etymologies).
- Libraries used (Kotlin, Jetpack Compose, AndroidX):
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

No warranty for the accuracy of the information.

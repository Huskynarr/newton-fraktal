# Newton-Fraktal – Mathematik interaktiv

Sage voraus, zu welcher Nullstelle das Newton-Verfahren vom markierten Startwert aus läuft, oder erkunde das Fraktal und verschiebe die Nullstellen per Maus.

*Newton fractal* – Predict which root Newton's method reaches from the marked starting point, or explore the fractal and drag the roots.

Lernspiel der Abteilung **Angewandte Mathematik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#newton-fraktal`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- 5 Level mit je 10 Runden (z³−1, z⁴−1, z³−2z+2 mit Zyklus, zufällige Nullstellen)
- Erkunden: Iterationspfad mit Zahlentabelle, Zoom, verschiebbare Nullstellen
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Newton-Verfahren in ℂ, quadratische Konvergenz
- Einzugsgebiete und Julia-Mengen
- Zyklen und Nicht-Konvergenz

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-newton-fraktal`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/newton-fraktal.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/newton-fraktal und
  https://github.com/Huskynarr/newton-fraktal

## Lizenz
MIT, siehe [LICENSE](LICENSE).

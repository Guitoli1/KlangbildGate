# Klangbild Gate

Noise Gate gegen Rauschen und Brummen – für High-Gain-Profile (NAM), Bass, Drums und alles, was in den
Pausen still sein soll. Audio Unit für Logic Pro (außerdem VST3 und Standalone), gebaut mit [JUCE](https://juce.com).
Steckt auch im **Klangbild Kanalzug** (direkt nach dem Kalibrator).

![Klangbild Gate](docs/screenshot.png)

## Bedienung

| Regler | Wirkung |
|---|---|
| **Schwelle** | −90 … −10 dBFS – darüber öffnet das Gate; geschlossen wird erst 6 dB tiefer (Hysterese, kein Flattern) |
| **Tiefe** | wie weit das Gate absenkt: 0 bis −80 dB (−20 dB = sanftes Leiserwerden, −80 dB = Stille) |
| **Halten** | 0 – 300 ms, so lange bleibt es nach dem letzten Ton noch offen |
| **Release** | 10 – 1000 ms, wie weich es schließt |
| **Fußschalter** | an/aus (knackfrei) |

Das VU-Meter zeigt den Eingangspegel, die grüne Lampe leuchtet, solange das Gate offen ist; darunter
steht „OFFEN“ oder „GESCHLOSSEN“ mit der aktuellen Absenkung. Brummen unter 60 Hz öffnet das Gate nicht.

**Tipp:** Schwelle zuerst ganz nach links, dann in einer Spielpause langsam nach rechts drehen, bis die
Lampe ausgeht – dann noch ein kleines Stück weiter.

### Presets
Standard · High-Gain – straff · High-Gain – Ausklang lassen · Crunch – sanft · Clean – nur Brummen weg ·
Funk – knackige Pausen · Fuzz – Rauschen zähmen

Keine Latenz, Töne bleiben unverändert (Test: ±0,00 dB während des Spielens).

## Installation in Logic Pro

Am einfachsten über den [Klangbild-Installer](https://github.com/Guitoli1/KlangbildInstaller):

```bash
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Selbst bauen

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

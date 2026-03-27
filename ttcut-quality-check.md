# ttcut-quality-check

Automatisierte Qualitätsprüfung für geschnittene Videos. Verifiziert A/V-Sync, PTS-Konsistenz, visuelle Qualität und Audio-Integrität nach dem Smart Cut.

## Verwendung

```bash
# Mit .info-Datei (Framerate wird automatisch gelesen):
ttcut-quality-check \
  --video original.265 --audio original.mp2 \
  --cut cut.mkv --cuts "5127-24821,33328-42679" \
  --info original.info

# Ohne .info-Datei (Framerate manuell angeben):
ttcut-quality-check \
  --video original.265 --audio original.mp2 \
  --cut cut.mkv --cuts "5127-24821,33328-42679" --fps 50
```

### Parameter

| Parameter | Erforderlich | Beschreibung |
|-----------|:---:|-------------|
| `--video` | Ja | Original Video-ES (z.B. `Film.265`) |
| `--audio` | Ja | Original Audio-Datei (z.B. `Film_deu.ac3`) |
| `--cut` | Ja | Geschnittene MKV-Datei (Ausgabe von TTCut-ng) |
| `--cuts` | Ja | Schnittbereiche als Frame-Ranges (0-basiert, inklusiv) |
| `--fps` | * | Framerate (z.B. `50`, `25`). Nicht nötig bei `--info`. |
| `--info` | * | .info-Datei (liest Framerate automatisch) |
| `--tests` | Nein | Nur bestimmte Tests ausführen (kommasepariert) |
| `--json` | Nein | JSON-Report speichern |
| `--tmpdir` | Nein | Temporäres Verzeichnis (Standard: System-Temp) |
| `--keep-tmpdir` | Nein | Temporäre Dateien nicht löschen |

\* Entweder `--fps` oder `--info` muss angegeben werden.

### Schnittbereiche (`--cuts`)

Die Frame-Nummern entsprechen den Werten aus der TTCut-ng Schnittliste (0-basiert, inklusiv):

```
"5127-24821"              # Ein Segment
"5127-24821,33328-42679"  # Zwei Segmente (eine Werbepause entfernt)
```

## Tests

| # | Test | Beschreibung | Pass-Kriterium |
|---|------|-------------|----------------|
| 1 | Stream Metadata | Codec, Framerate, Frame-Anzahl | Muss mit Erwartungswerten übereinstimmen |
| 2 | PTS Consistency | PTS-Intervalle gleichmäßig | Abweichung ≤ 0,5ms |
| 3 | Duration Match | Video- vs. Audio-Dauer | Differenz ≤ 50ms |
| 4 | Visual Comparison | SSIM zwischen Original und Schnitt | Stream-Copy ≥ 0,99; Re-Encode ≥ 0,50 |
| 5 | A/V Sync | Audio-Video-Synchronisation | Offset ≤ 50ms (Warnung bis 150ms) |
| 6 | Audio Waveform | Klicks/Pops an Schnittgrenzen | Keine Impulse > 30dB über Nachbarn |
| 7 | Decoder Warnings | ffmpeg-Decoder-Warnungen | Keine Warnungen |

## Exit-Codes

| Code | Bedeutung |
|------|-----------|
| 0 | Alle Tests bestanden |
| 1 | Mindestens eine Warnung (kein Fehler) |
| 2 | Mindestens ein Fehler |

## Abhängigkeiten

- **Erforderlich:** ffmpeg (8.0+), ffprobe, mkvmerge, python3 (3.8+)
- **Optional:** numpy (für A/V-Sync und Audio-Waveform), syncstart (`pip install syncstart`, genauere A/V-Sync-Messung)

Ohne numpy werden Tests 5 und 6 mit WARN übersprungen.

## Speicherplatz

Tests 4 und 5 erstellen eine Referenz-MKV aus dem Original-ES (ungefähr gleiche Größe wie die Eingabedatei). Bei großen Dateien `--tmpdir` auf ein Dateisystem mit ausreichend Platz setzen.

## Installation

`ttcut-quality-check` ist im Debian-Paket enthalten und wird automatisch nach `/usr/bin/ttcut-quality-check` installiert.

---
◀ [["info" Dateiformat|Info File Format]] | [[Home]] | [[Fehlerbehebung|Troubleshooting]] ▶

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
| `--info` | * | .info-Datei (liest Framerate und Extra-Frames automatisch) |
| `--tests` | Nein | Nur bestimmte Tests ausführen (kommasepariert) |
| `--json` | Nein | JSON-Report speichern |
| `--tmpdir` | Nein | Temporäres Verzeichnis (Standard: neues Verzeichnis neben der `--cut`-Datei) |
| `--keep-tmpdir` | Nein | Temporäre Dateien nicht löschen |
| `--defect-gap` | Nein | Defect-Region-Gruppierung: max. Abstand in Sekunden (Standard: aus TTCut-ng Settings oder 5) |
| `--defect-offset` | Nein | Defect-Region-Vorlauf in Sekunden (Standard: aus TTCut-ng Settings oder 2) |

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
| 2 | PTS Consistency | PTS-Intervalle gleichmäßig | Abweichung ≤ ein Zeitschritt des Streams (Matroska 1 ms), mindestens 0,5 ms |
| 3 | Duration Match | Video- vs. Audio-Dauer | Differenz ≤ 50ms |
| 4 | Visual Comparison | SSIM zwischen Original und Schnitt | Stream-Copy ≥ 0,99; Re-Encode ≥ 0,50 |
| 5 | A/V Sync | Audio-Video-Versatz je Segment (10-s-Fenster an Anfang und Ende jedes Segments) | größter Versatz ≤ 50ms (Warnung bis 150ms); ohne klare Korrelationsspitze (gleichmäßiger Ton, Stille) „nicht messbar“ |
| 6 | Audio Waveform | Klicks/Pops an Schnittgrenzen | Keine Impulse > 30dB über Nachbarn |
| 7 | Defect Regions | Defekte Frames im Schnitt | Informativ (immer PASS) |

## Exit-Codes

| Code | Bedeutung |
|------|-----------|
| 0 | Alle Tests bestanden |
| 1 | Mindestens eine Warnung (kein Fehler) |
| 2 | Mindestens ein Fehler |

## Abhängigkeiten

- **Erforderlich:** ffmpeg, ffprobe, python3 (3.9+); mkvmerge aus `mkvtoolnix` (nur für die Tests `visual` und `avsync`)
- **Optional:** numpy (für A/V-Sync und Audio-Waveform)

Ohne numpy werden Tests 5 und 6 mit WARN übersprungen.

## Extra-Frame-Korrektur

Bei MPEG-2 DVB-Aufnahmen kann `ttcut-demux` Bilder mit doppelter PTS erkennen und in der `.info`-Datei als `es_doubled_pts_aus=...` speichern (ältere Fassungen schrieben `es_extra_frames=...`; beide werden gelesen). Wenn `--info` angegeben wird, berücksichtigt das Quality-Check-Tool diese Positionen automatisch:

- **A/V Sync, Audio Waveform:** Zeitberechnungen werden korrigiert (`(frame - extras_vor_frame) / fps`)
- **Stream Metadata:** Frame-Count-Erwartung wird angepasst (MPEG-2 Cutter entfernt Extra-Frames)
- **Visual Comparison:** Wird mit WARN übersprungen, da defekte Streams eine Frame-Zählung-Divergenz zwischen mkvmerge und TTCut-ng verursachen
- **Defect Regions:** Zeigt welche defekten Frames im finalen Schnitt enthalten sind, gruppiert in Regionen

> **Nur MPEG-2.** Die Positionen sind in rohen Zugriffseinheiten nummeriert.
> Bei MPEG-2 ist das dieselbe Zählung wie die der Schnitt-Frames (an realem
> Material gegengeprüft), bei PAFF-H.264 dagegen nicht — dort ist jedes
> Halbbild eine eigene Einheit. Auf PAFF-Material verwirft das Werkzeug die
> Liste deshalb und gibt eine Warnung aus, statt um einen falschen Betrag zu
> korrigieren.

### Defect Region Settings

Die Gruppierung liest die Einstellungen aus `~/.config/TTCut-ng/TTCut-ng.conf` (Gruppe `[Settings]`, Schlüssel `Common\ExtraFrameClusterGap` usw.). Der Bericht nennt die Datei nur, wenn ein Wert wirklich daraus stammt:

| Setting | Beschreibung | Standard |
|---------|-------------|----------|
| `ExtraFrameClusterGap` | Max. Abstand für Gruppierung (Sekunden) | 5 |
| `ExtraFrameClusterOffset` | Vorlauf vor Regionsstart (Sekunden) | 2 |

CLI-Parameter `--defect-gap` und `--defect-offset` überschreiben die Settings.

## Speicherplatz

Tests 4 und 5 teilen sich eine Referenz-MKV aus Original-ES und Ton (ungefähr so groß wie die Eingabedateien). Sie liegt in einem temporären Verzeichnis neben der `--cut`-Datei; `--tmpdir` legt einen anderen Ort fest.

## Installation

`ttcut-quality-check` ist im Debian-Paket enthalten und wird automatisch nach `/usr/bin/ttcut-quality-check` installiert.

---
◀ [[Konfigurationsdatei]] | [[Home]] | [[Fehlerbehebung|Troubleshooting]] ▶

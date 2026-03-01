# ttcut-demux

Demux-Tool für H.264/H.265 TS-Dateien. Ersetzt `ts_demux_normalize.sh` und ist die empfohlene Alternative zu ProjectX für H.264/H.265.

## Verwendung

```bash
ttcut-demux -e Aufnahme.ts
```

### Optionen

| Option | Beschreibung |
|--------|-------------|
| `-e` | Elementary Streams extrahieren (Standard-Modus) |
| `-p` | Filler-NALUs entfernen (benötigt h264bitstream Tools) |

### Ausgabedateien

```
Aufnahme.264          # Video Elementary Stream (oder .265 für HEVC)
Aufnahme_deu.ac3      # Audio (deutsch)
Aufnahme_eng.ac3      # Audio (englisch, falls vorhanden)
Aufnahme.info         # Metadaten
```

## .info Datei

Die `.info`-Datei enthält Metadaten die TTCut-ng für optimales Schneiden benötigt:

| Feld | Beschreibung |
|------|-------------|
| Framerate | z.B. 25 fps (PAL) oder 29.97 fps (NTSC) |
| Auflösung | z.B. 1920x1080 |
| Audio-Tracks | Sprache, Codec, Bitrate pro Track |
| A/V-Offset | Audio-Video Sync-Offset in Millisekunden |
| Duration Mismatch | Unterschied zwischen Video- und Audio-Dauer |
| VDR Marks | Markierungen aus `.marks`-Datei (falls vorhanden) |

## Features

- **Multi-Core**: Paralleles Audio/Video-Demuxing
- **Audio-Trim**: Trimmt Audio am Anfang für A/V-Offset-Korrektur
- **Audio-Padding**: Padding am Ende (ProjectX-Style) — reduziert Drift von 372ms auf 8ms
- **Duration-Mismatch-Erkennung**: Wird in `.info` dokumentiert
- **VDR-Marks**: Lädt `.marks`-Datei automatisch
- **Bitrate-Autoerkennung**: ffprobe-basiert für Original-Bitrate/Channels

## Installation

`ttcut-demux` wird mit TTCut-ng gebaut, liegt aber unter `tools/`:

```bash
# Nach dem Build
sudo cp tools/ttcut-demux /usr/bin/ttcut-demux
```

> **Wichtig:** Nach jedem Update von `tools/ttcut-demux` muss die Datei erneut nach `/usr/bin/` kopiert werden.

## Vergleich mit ProjectX

| Feature | ttcut-demux | ProjectX |
|---------|------------|----------|
| H.264/H.265 | Ja | Nein |
| MPEG-2 | Ja | Ja |
| .info Metadaten | Ja | Nein |
| A/V-Sync-Korrektur | Ja | Teilweise |
| Audio-Padding | Ja | Ja |
| VDR-Marks | Ja | Nein |
| Multi-Core | Ja | Nein |

## Companion Tools (h264bitstream)

Analyse- und Vorbereitungswerkzeuge im [h264bitstream Fork](https://github.com/MINIXJR/h264bitstream):

| Tool | Beschreibung |
|------|-------------|
| `h264_dpb_analyze` | H.264 Bitstream-Analyse (MMCO/RPLR-Fehler, Filler-NALUs) |
| `h265_analyze` | H.265/HEVC Analyse (Filler-NALUs, Stream-Struktur) |
| `h264_prepare.sh` | Workflow-Script für Stream-Vorbereitung |

Typische Findings bei DVB-Aufnahmen:
- H.264: ~8% Filler-NALUs (können sicher entfernt werden mit `-p`)
- H.265: ~0,1% Filler-NALUs
- MMCO/RPLR-Referenzfehler durch Recording-Start mitten im GOP (tolerierbar)

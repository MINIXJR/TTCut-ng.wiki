# ttcut-demux

Demux-Tool für H.264/H.265 TS-Dateien und empfohlene Alternative zu ProjectX für H.264/H.265.

## Verwendung

```bash
ttcut-demux -e Aufnahme.ts
```

### Optionen

| Option | Beschreibung |
|--------|-------------|
| `-e` | Elementary Streams extrahieren (Standard-Modus) |

### Ausgabedateien

```
Aufnahme.264          # Video Elementary Stream (oder .265 für HEVC)
Aufnahme_deu.ac3      # Audio (deutsch)
Aufnahme_eng.ac3      # Audio (englisch, falls vorhanden)
Aufnahme.info         # Metadaten
```

## .info Datei

Die `.info`-Datei enthält Metadaten die TTCut-ng für optimales Schneiden benötigt. Detaillierte Formatbeschreibung: [[Info File Format]]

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
- **Filler-NALUs**: Automatisch entfernt bei H.264/H.265 (via ffmpeg `filter_units`)
- **Audio-Trim**: Trimmt Audio am Anfang für A/V-Offset-Korrektur
- **Audio-Padding**: Padding am Ende (ProjectX-Style) — reduziert Drift von 372ms auf 8ms
- **Duration-Mismatch-Erkennung**: Wird in `.info` dokumentiert
- **VDR-Marks**: Lädt `.marks`-Datei automatisch
- **Bitrate-Autoerkennung**: ffprobe-basiert für Original-Bitrate/Channels

## Installation

`ttcut-demux` ist im Debian-Paket enthalten und wird automatisch nach `/usr/bin/ttcut-demux` installiert:

```bash
sudo dpkg -i ../ttcut-ng_*.deb
```

Bei Entwicklung ohne Debian-Paket manuell kopieren:

```bash
sudo cp tools/ttcut-demux /usr/bin/ttcut-demux
```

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

## Siehe auch

- [h264bitstream](https://github.com/aizvorski/h264bitstream) — H.264/H.265 Bitstream-Analyse-Tools (optional, für tiefergehende Stream-Analyse)

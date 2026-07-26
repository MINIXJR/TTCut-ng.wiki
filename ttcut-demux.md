# ttcut-demux

Demux-Tool für H.264/H.265 TS-Dateien und empfohlene Alternative zu ProjectX für H.264/H.265.

## Verwendung

```bash
ttcut-demux Aufnahme.ts
```

ttcut-demux extrahiert Elementary Streams (Video + Audio + Untertitel + `.info`-Metadaten) — das ist der einzige Betriebsmodus.

### Optionen

| Option | Beschreibung |
|--------|-------------|
| `-e` | Ohne Funktion — ES-Extraktion ist der Standard. Wird aus Kompatibilität zu bestehenden Skripten weiter akzeptiert. |
| `-A` | AC3-Header-Reparatur deaktivieren (Standard: aktiv) |
| `-n NAME` | Ausgabe-Basisnamen setzen (Standard: Eingabedateiname) |
| `-h` | Zeigt die Hilfe an |

### Beispiele

```bash
# Elementary Streams extrahieren
ttcut-demux input.ts output_dir/

# VDR-Aufnahme (Multi-File wird automatisch erkannt)
ttcut-demux /video/rec/00001.ts .

# VDR-Aufnahme mit benutzerdefiniertem Ausgabenamen
ttcut-demux -n Tatort /video/rec/00001.ts output_dir/

# Ohne AC3-Header-Reparatur
ttcut-demux -A input.ts output_dir/
```

### Ausgabedateien

```
Aufnahme.264          # Video Elementary Stream (oder .265 für HEVC)
Aufnahme_deu.ac3      # Audio (deutsch)
Aufnahme_eng.ac3      # Audio (englisch, falls vorhanden)
Aufnahme_deu.srt      # Text-Untertitel (falls vorhanden)
Aufnahme_deu.sup      # DVB-Bitmap-Untertitel (falls vorhanden)
Aufnahme.info         # Metadaten
Aufnahme.logo.pgm     # markad Senderlogo (falls vorhanden)
```

Vorhandene Untertitelspuren werden mit extrahiert: Text-Untertitel als `<Basename>_<lang>.srt`, DVB-Bitmap-Untertitel als `<Basename>_<lang>.sup`.

Mit `-n Tatort` werden die Dateien entsprechend benannt: `Tatort.264`, `Tatort_deu.ac3`, `Tatort.info`, `Tatort.logo.pgm`.

Die Logo-Datei wird automatisch aus dem VDR-Aufnahmeverzeichnis kopiert, wenn markad dort eine `*-P0.pgm` erzeugt hat. TTCut-ng lädt sie beim Öffnen automatisch für die [[Logo-Erkennung]].

## VDR Multi-File-Aufnahmen

VDR teilt Aufnahmen in 2-GB-Segmente auf:

```
/video/Tatort/2025-01-15.20.15.rec/
├── 00001.ts    (2.0 GB)
├── 00002.ts    (2.0 GB)
├── 00003.ts    (1.3 GB)
├── info
└── marks
```

### Automatische Erkennung

Wenn die Eingabedatei dem VDR-Namensschema entspricht, erkennt ttcut-demux automatisch alle Geschwister-Segmente:

- **VDR >= 1.7.x**: `00001.ts`, `00002.ts`, ... (5-stellig)
- **VDR < 1.7.x**: `001.vdr`, `002.vdr`, ... (3-stellig)

```bash
# Einfach das erste Segment übergeben — der Rest wird automatisch gefunden
ttcut-demux -n Tatort /video/Tatort/2025-01-15.20.15.rec/00001.ts output/
```

Ausgabe:
```
[INFO] VDR multi-file recording detected: 3 segments (5.3 GB total)
[INFO]   00001.ts (2.0G)
[INFO]   00002.ts (2.0G)
[INFO]   00003.ts (1.3G)
[INFO] Total duration across 3 segments: 5372.840000s
```

### Technischer Hintergrund

ttcut-demux nutzt den ffmpeg **concat-Demuxer**, um alle Segmente als einen durchgehenden Stream zu behandeln. Dazu wird eine temporäre Listendatei im Ausgabeverzeichnis angelegt, in der die absoluten Pfade der Segmente stehen; sie wird nach dem Demux wieder entfernt. Der concat-Demuxer wird dem `concat:`-Protokoll vorgezogen, weil dieses PTS-Resets an den Segmentgrenzen falsch behandelt (Audio-Pakete werden verworfen, wenn die DTS scheinbar zurückspringt).

Die Dauer wird durch Summierung der Einzelsegment-Dauern berechnet (ffprobe liefert beim Verketten nur die Dauer des ersten Segments).

## .info Datei

Die `.info`-Datei enthält Metadaten die TTCut-ng für optimales Schneiden benötigt. Detaillierte Formatbeschreibung: [["info" Dateiformat|Info File Format]]

| Feld | Beschreibung |
|------|-------------|
| Framerate | z.B. 25 fps (PAL) oder 29.97 fps (NTSC) |
| Auflösung | z.B. 1920x1080 |
| Audio-Tracks | Sprache, Codec, Bitrate pro Track |
| A/V-Offset | Audio-Video Sync-Offset in Millisekunden |
| Duration Mismatch | Unterschied zwischen Video- und Audio-Dauer |
| VDR Marks | Markierungen aus `.marks`-Datei (falls vorhanden) |
| Extra-Frames | Frame-Indices mit doppelter PTS aus der PTS-Analyse — Feldpaar-Bilder oder TS-Korruption (falls erkannt) |

## Defekt-Erkennung und -Reparatur

Beschädigte Aufnahmen — etwa durch TS-Paket-Korruption oder einen VDR-Signalverlust an einer Segmentgrenze — erkennt und repariert `ttcut-demux` automatisch beim Demux, statt sie unbemerkt durchzureichen.

### Was passiert

ttcut-demux sucht in allen Segmenten der Aufnahme (bei VDR-Mehrteil-Aufnahmen auch an den Segmentnähten) nach Zeitstempel-Sprüngen im Video- und Audiostrom. Wird ein Loch gefunden, wird es zeitachsen-treu repariert:

- **Reines Audioloch** (z.B. kurzer Empfangsaussetzer nur im Ton): Es wird passgenau Stille eingefügt — mit der korrekten Kanalbelegung der Aufnahme (z.B. 5.1 statt fälschlich Stereo), damit kein hörbarer Bruch entsteht.
- **Videoloch** (Bilder fehlen, meist bei Signalverlust): Der entsprechende Audio-Abschnitt wird herausgeschnitten, damit Bild und Ton weiterhin synchron bleiben.

Die Reparatur arbeitet ohne erneutes Kodieren (Stream-Copy) — erhaltene Audio-Abschnitte bleiben bitgenau unverändert, nur an den Lochstellen wird geschnitten bzw. Stille eingefügt.

### Meldungen und .info-Felder

Jede gefundene und reparierte Stelle wird in der .info-Datei vermerkt:

| Feld | Bedeutung |
|------|-----------|
| `es_missing_frames` / `es_missing_ranges` | Video-Bildlücken (Frame-Bereiche, die in der Aufnahme fehlen) |
| `corrupt_frame_ranges` | Bildbereiche, die zwar vorhanden, aber als beschädigt erkannt sind |
| `audio_N_silence_ms` / `audio_N_removed_ms` | Pro Audiospur: wie viel Stille eingefügt bzw. wie viel Audio entfernt wurde |

Zusätzlich prüft ttcut-demux die Gesamtzahl der Bilder im Ergebnis gegen die erwartete Anzahl und warnt laut, falls ein stilles Loch (ohne erkennbaren Zeitstempel-Sprung) übrig geblieben sein sollte.

### Anzeige in TTCut-ng

Beim Öffnen des Videos importiert TTCut-ng diese Bereiche automatisch als [[Landezonen]] — siehe dort den Abschnitt „Videoverlust und Bildstörungen" für die genauen Marker-Texte und ihre Bedeutung.

Bei sauberen, unbeschädigten Aufnahmen ändert sich nichts — die Erkennung findet nichts und die Ausgabe ist byte-identisch zu einer Aufnahme ohne diese Prüfung.

## Interne Tools

ttcut-demux nutzt intern zwei weitere Tools die automatisch mitinstalliert werden:

| Tool | Aufgabe |
|------|---------|
| **ttcut-pts-analyze** | Analysiert die TS-Datei auf Extra-Frames (Bilder mit doppelter PTS) via PTS-Grid-Analyse. Solche Bilder sind entweder legitime Feldpaar-Bilder (MPEG-2 field pictures) oder Folge von TS-Korruption — beides inflationiert die Frame-Anzahl. Die erkannten Positionen werden in der `.info`-Datei gespeichert (`es_doubled_pts_aus`, dazu `es_total_aus` als Prüfwert — siehe [[Info-Datei-Format|Info-File-Format]]); TTCut-ng klassifiziert sie beim Öffnen (siehe [[Landezonen]]) und korrigiert die Audio-Schnittzeiten. |
| **ttcut-ac3fix** | Repariert defekte AC3-Header in DVB-Streams. Einige Sender senden inkonsistente `acmod`-Felder. Das Tool erkennt und korrigiert dies automatisch (kann mit `-A` deaktiviert werden). |

Beide Tools werden nicht direkt aufgerufen — ttcut-demux integriert sie automatisch in den Demux-Workflow.

## Features

- **Multi-Core**: Paralleles Audio/Video-Demuxing
- **VDR Multi-File**: Automatische Erkennung und Verkettung von VDR-Split-Aufnahmen
- **Filler-NALUs**: Automatisch entfernt bei H.264/H.265 (via ffmpeg `filter_units`)
- **Audio-Trim**: Trimmt Audio am Anfang für A/V-Offset-Korrektur
- **Audio-Padding**: Padding am Ende (ProjectX-Style) — reduziert den A/V-Drift deutlich. Nutzt `anullsrc + concat stream-copy` statt Voll-Re-Encoding, um AC3 per-Frame acmod-Informationen (Stereo/5.1-Wechsel) zu erhalten.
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
| VDR Multi-File | Ja | Nein |
| Multi-Core | Ja | Nein |

## Siehe auch

- [[VDR Demux Workflow]] — Beispielskript für automatisiertes VDR-Demuxing
- [h264bitstream](https://github.com/aizvorski/h264bitstream) — H.264/H.265 Bitstream-Analyse-Tools (optional, für tiefergehende Stream-Analyse)

---
◀ [[Smart Cut]] | [[Home]] | [[VDR Demux Workflow]] ▶

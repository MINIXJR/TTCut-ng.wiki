# Smart Cut

TTCut-ng schneidet alle unterstützten Codecs nach dem gleichen Prinzip: Nur die wenigen Frames direkt an den Schnittpunkten werden re-encoded, der Rest wird byte-genau kopiert (kein Qualitätsverlust).

## MPEG-2

### Grundprinzip

```
Original-Stream:
  [I B B P B B P B B P B B I B B P B B P] ...
  └──────────── GOP ───────────────────────┘

Cut-In auf I-Frame, Cut-Out auf P-Frame → reines Stream-Copy:
  [I B B P B B P]
  └─ Stream-Copy ┘

Cut-In mitten im GOP → Re-Encode nötig:
        ↑ Cut-In hier
  [I B B P B B P]
  └Re-E.┘└ Copy ┘
```

**Ohne Re-Encode** (rein Stream-Copy) gelten Einschränkungen:
- **Cut-In**: Nur auf I-Frames
- **Cut-Out**: Nur auf I- oder P-Frames

Mit aktiviertem Encoder (Standard) kann an **jeder Frame-Position** geschnitten werden. TTTranscodeProvider re-encoded die Frames zwischen dem nächsten I-Frame und dem Cut-In/Cut-Out.

### Encoder-Einstellungen

| Parameter | Wert | Grund |
|-----------|------|-------|
| Codec | `mpeg2video` (libavcodec) | Direkte C-API, kein CLI |
| Qualität | qscale 2-31 (Standard: 2) | Konstante Quantisierung |
| `max_b_frames` | 0 | Keine B-Frames für saubere Übergänge |
| GOP-Größe | 15 (PAL), 18 (NTSC) | Angepasst an Framerate |
| Interlace | Auto-Erkennung | TFF/BFF aus Quell-Stream |
| Bitrate-Cap | Original-Bitrate | `rc_max_rate` aus Quell-Stream |

### Qualitätseinstellungen

| Einstellung | Bereich | Standard | Empfehlung |
|------------|---------|----------|------------|
| qscale | 2-31 | 2 | 2 (beste Qualität) |

Konfigurierbar unter Einstellungen → Encoder.

---

## H.264/H.265

H.264/H.265 Smart Cut (TTESSmartCut) re-encoded ~0,5% der Frames an Schnittpunkten, der Rest wird direkt kopiert (~99,5%). Schnitt an beliebiger Frame-Position möglich.

### Grundprinzip

```
Original-Stream:
  [I B B P B B P B B P B B] [I B B P B B P B B P B B] [I ...
  └──────── GOP 0 ─────────┘ └──────── GOP 1 ─────────┘

Cut-In mitten im GOP:
                  ↑ Cut-In hier (Frame 5)

Ergebnis:
  [IDR B B P B B P]  [I B B P B B P B B P B B] [I ...
  └─ Re-Encoded ──┘  └──── Stream-Copy ────────┘
     (~7 Frames)          (Originalqualität)
```

1. **Analyse**: TTNaluParser analysiert die GOP-Struktur des Quell-ES
2. **Partielle GOPs**: Frames am Schnittpunkt werden decodiert und mit neuen Referenzen re-encoded
3. **Vollständige GOPs**: Werden byte-genau kopiert (kein Qualitätsverlust)
4. **IDR-Erzeugung**: Der Encoder produziert ein IDR-Frame am Segmentanfang für sauberen Decoder-Reset

### Encoder-Einstellungen

| Parameter | Wert | Grund |
|-----------|------|-------|
| `max_b_frames` | 0 | Keine B-Frames im Re-Encode für saubere Übergänge |
| `forced-idr` | 1 | Garantiert IDR (nicht nur I-Slice) am Segmentanfang |
| `thread_count` | 0 (auto) | Alle CPU-Kerne nutzen |

Der Decoder wird single-threaded betrieben (`thread_count=1`), um PTS-Misassignment bei Frame-Threading zu verhindern.

### Segment-Transitionen

An jeder Transition von Re-Encode zu Stream-Copy:

1. **EOS NAL** wird geschrieben (H.264 Typ 11, H.265 Typ 37) — flusht den Decoder-DPB
2. **SPS/PPS** werden geschrieben — Parameter Sets für das nächste Segment
3. **SPS-Inline-Patching**: `max_num_reorder_frames` wird in kopierten SPS-NALs gepatcht

### B-Frame Reorder Boundary Crossing

Bei Streams mit B-Frame Reorder Delay kann der Display-Order CutIn über die Stream-Copy-Grenze (Keyframe) hinaus verschoben werden. Dies wird durch zwei Cases behandelt:

**Case A** (`realStartAU == streamCopyLimit`): Die Re-Encode-Range wird zum nächsten Keyframe erweitert. Stream-Copy beginnt ab dem nächsten Keyframe.

**Case B** (`realStartAU > streamCopyLimit`): Re-Encode-Extension wird übersprungen, um einen POC-Domain-Mismatch zu vermeiden. Ein kleiner Leak von wenigen Frames ist akzeptabel.

> **Technischer Hintergrund:** EOS flusht den DPB, kann aber den POC-State (`prevPicOrderCntMsb/Lsb`) nicht zurücksetzen — nur IDR kann das. Ein Re-Encode→Stream-Copy Übergang mit Non-IDR I-Frame erzeugt sonst `co located POCs unavailable` Fehler bei B-Frames mit temporal_direct Prediction.

## Qualitätseinstellungen

### H.264

| Einstellung | Bereich | Standard | Empfehlung |
|------------|---------|----------|------------|
| CRF | 0-51 | 18 | 18 (visuell verlustfrei) |
| Preset | ultrafast-veryslow | medium | medium (Schnitt), ultrafast (Preview) |
| Profile | Baseline-High | High | High |

### H.265

| Einstellung | Bereich | Standard | Empfehlung |
|------------|---------|----------|------------|
| CRF | 0-51 | 20 | 20 |
| Preset | ultrafast-veryslow | medium | medium (Schnitt), ultrafast (Preview) |
| Profile | Main, Main10 | Main | Main |

Die Einstellungen können unter Einstellungen → Encoder konfiguriert werden. Für Preview wird automatisch das Preset "ultrafast" verwendet.

## PAFF (1080i50 Separated Fields)

DVB-Sender senden H.264 in 1080i50 häufig als PAFF (Picture-Adaptive Frame-Field): Jedes Bild besteht aus zwei separaten Feldern (Top/Bottom), die als eigene NAL-Units codiert sind. TTCut-ng unterstützt PAFF Smart Cut seit v0.64.0.

### Wie es funktioniert

```
Original PAFF-Stream (1080i50):
  [T₀ B₀] [T₁ B₁] [T₂ B₂] ...    (T=Top-Feld, B=Bottom-Feld, je 20ms)
  └ Frame ┘└ Frame ┘└ Frame ┘       TTCut-ng zählt Feld-Paare als Frames (25fps)

Re-Encode (x264, MBAFF):             Stream-Copy (Original PAFF):
  [Frame₀] [Frame₁] ...              [T₀ B₀] [T₁ B₁] [T₂ B₂] ...
  └──── MBAFF (frame-basiert) ──┘     └──── PAFF (feld-basiert) ──────┘
```

1. **NAL-Parser**: TTNaluParser mergt Feld-Paare zu Access Units (Frames)
2. **Re-Encode**: x264 produziert MBAFF (frame-basiertes Interlacing) — x264 unterstützt kein PAFF
3. **SPS Unification**: Encoder-Output wird auf Source-SPS-Parameter umgeschrieben (frame_num, IDR-Demotion)
4. **Stream-Copy**: Original-PAFF-Daten werden byte-genau kopiert
5. **MKV-Muxing**: Feld-Paare werden erkannt und korrekt gepaart

### Bekannte Limitation

Am Re-Encode→Stream-Copy Übergang zeigen 2-3 Frames (~80-120ms) leichte Artefakte. Ursache: Der Decoder hat MBAFF-Referenzen im DPB, die PAFF-B-Frames erwarten PAFF-Referenzen. Nach 3 Frames stabilisiert sich der DPB. Siehe [[Troubleshooting]] für Details.

### Demux-Workflow

```bash
# PAFF-Streams mit ttcut-demux demuxen
ttcut-demux -e -n "Filmname" /pfad/zum/recording.ts

# Ergebnis: Filmname.264 + Filmname.info + Audio-Dateien
# .info enthält: frame_rate=25/1, av_offset_ms, Audio-Sprachen
```

## Non-IDR I-Frame Streams

Manche DVB-Quellen enthalten keine IDR-Frames (NAL Typ 5), nur Non-IDR I-Slices (NAL Typ 1). Non-IDR I-Frames flushen den Decoder-DPB nicht korrekt.

TTCut-ng erkennt dies in `analyzeCutPoints()` und erzwingt Re-Encode an solchen Segmentgrenzen, damit der Encoder ein echtes IDR mit SPS/PPS produziert.

## Performance

Gemessen auf folgendem System:

| Komponente | Spezifikation |
|-----------|---------------|
| CPU | AMD Ryzen 9 9950X3D, 16 Kerne / 32 Threads, bis 5,7 GHz |
| RAM | 92 GB DDR5 |
| Storage | 3× NVMe SSD (Kioxia Exceria Plus G4 / Lexar NM710) |

- **Stream-Copy**: ~46-56 MB/s (I/O-gebunden, Frame-für-Frame via QFile)
- **Re-Encode**: Nutzt alle CPU-Kerne (libx264/libx265 Auto-Threading)
- Bei einem 93-Minuten-Film (6 GB, 140k Frames): ~130 Sekunden Gesamtzeit
- Davon Re-Encode: 58 Frames (~0,04%), Stream-Copy: 140.345 Frames (~99,96%)

## Szenenwechsel-Erkennung (v0.62.0)

Der Decoder analysiert Frame-Histogramme um Szenenwechsel automatisch zu erkennen. Dies funktioniert für alle unterstützten Codecs (MPEG-2, H.264, H.265) und wird in der Landezonen-Analyse verwendet.

---
◀ [[Unterstützte Formate|Supported Formats]] | [[Home]] | [[ttcut-demux]] ▶

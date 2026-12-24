# Unterstützte Formate

## Eingabeformat: Elementary Streams

TTCut-ng arbeitet ausschließlich mit **Elementary Streams** (demuxte A/V-Dateien). Container-Formate (TS, MKV, MP4) müssen vorher demuxed werden.

| Preprocessing | Tool |
|--------------|------|
| MPEG-2 | ProjectX oder `ttcut-demux` |
| H.264/H.265 | `ttcut-demux` (empfohlen) |

## Video-Codecs

Alle Codecs werden nach dem gleichen Smart-Cut-Prinzip geschnitten: Nur die Frames direkt an den Schnittpunkten werden re-encoded, der Rest wird byte-genau kopiert. Details: [[Smart Cut]].

| Codec | Dateiendungen | Decoder | Schnitt-Engine |
|-------|--------------|---------|----------------|
| **MPEG-2** | `.m2v`, `.mpv` | libmpeg2 (nativ) | TTTranscodeProvider — Re-Encode nur an Schnittpunkten (libavcodec `mpeg2video`) |
| **H.264/AVC** | `.h264`, `.264` | FFmpeg/libav | TTESSmartCut (nativ) |
| **H.265/HEVC** | `.h265`, `.265`, `.hevc` | FFmpeg/libav | TTESSmartCut (nativ) |

### MPEG-2

| Feature | Status | Details |
|---------|--------|---------|
| Frame-Vorschau | Ja | Nativer libmpeg2 Decoder |
| I/P/B Frame Navigation | Ja | |
| Cut an beliebiger Stelle | Ja | Re-Encode via libavcodec (`mpeg2video` C-API, kein CLI) |
| Qualität | qscale 2-31 | Standard: 2 (beste Qualität), empfohlen 2-6 |
| Interlace-Erkennung | Ja | Automatisch, wird an Encoder weitergegeben |
| Output | mplex (MPEG-PS) oder libav matroska muxer (MKV) | |

**Schnittpunkt-Einschränkungen (ohne Re-Encode):**
- Cut-In: Nur I-Frames
- Cut-Out: P-Frames oder I-Frames

Mit aktiviertem Encoder (Standard) ist Schneiden an jeder Frame-Position möglich.

### H.264/AVC

| Feature | Status | Details |
|---------|--------|---------|
| Frame-Vorschau | Ja | FFmpeg Decoder |
| I/P/B Frame Navigation | Ja | Via TTNaluParser |
| Smart Cut | Ja | Re-Encode nur an Schnittpunkten |
| Qualität | CRF 0-51 | Standard: 18 (visuell verlustfrei) |
| Presets | ultrafast bis veryslow | Geschwindigkeit/Qualität |
| Profile | Baseline, Main, High, High 10, High 4:2:2, High 4:4:4 | High empfohlen |
| PAFF (1080i50) | Ja | Separated Fields, automatische Erkennung |
| MBAFF (1080i) | Ja | Frame-basiertes Interlacing |
| Output | libav matroska muxer (MKV) | Mit optionalen Kapitelmarken |

### H.265/HEVC

| Feature | Status | Details |
|---------|--------|---------|
| Frame-Vorschau | Ja | FFmpeg Decoder |
| I/P/B Frame Navigation | Ja | Via TTNaluParser |
| Smart Cut | Ja | Re-Encode nur an Schnittpunkten |
| Qualität | CRF 0-51 | Standard: 20 |
| Presets | ultrafast bis veryslow | Geschwindigkeit/Qualität |
| Profile | Main, Main 10, Main 12, Main 4:2:2 10, Main 4:4:4 10 | Main empfohlen |
| Output | libav matroska muxer (MKV) | Mit optionalen Kapitelmarken |

## Audio-Formate

| Format | Dateiendungen | Status |
|--------|--------------|--------|
| **AC3** (Dolby Digital) | `.ac3` | Voll unterstützt |
| **MPEG Audio** (MP2, MP3) | `.mp2`, `.mpa`, `.mp3` | Voll unterstützt, auch 16/22,05/24 kHz |
| AAC (ADTS) | `.aac` | Noch nicht implementiert |
| EAC3 (Dolby Digital Plus) | `.eac3` | Noch nicht implementiert |
| DTS | `.dts` | Noch nicht implementiert |

Der Öffnen-Dialog und die automatische Suche neben dem Video bieten nur die
unterstützten Formate an; eine `.aac`- oder `.eac3`-Datei neben dem Video wird
nicht mitgeladen.

**Workaround für nicht unterstützte Formate:**
```bash
ffmpeg -i input.eac3 -c:a ac3 -b:a 384k output.ac3
ffmpeg -i input.aac -c:a ac3 -b:a 384k output.ac3
```

Audio wird via libav stream-copy geschnitten (verlustfrei, ~32ms Genauigkeit).

## Untertitel

| Format | Dateiendungen | Features |
|--------|--------------|----------|
| **SRT** (SubRip) | `.srt` | Auto-Load, Vorschau-Overlay, editierbare Verzögerung (±9999 ms), Schnitt mit Video |

SRT-Dateien werden automatisch geladen wenn sie den gleichen Dateinamen wie das Video tragen.

## Ausgabe-Container

| Container | Tool | Kapitel | Bemerkung |
|-----------|------|---------|-----------|
| **MKV** | libav matroska muxer | Ja | Empfohlen |
| **MKA** (Matroska Audio) | libav matroska muxer | – | Nur-Audio-Schnitt — bündelt alle Audiospuren ohne Video |
| **MPEG-PS** | mplex | Nein | Nur MPEG-2 (Ziele DVD/VCD/SVCD) |

Beim **Nur-Audio-Schnitt** (Schnitt ohne Video) wird das Ausgabeformat separat gewählt: Original-Elementarstrom oder MKA. MP3/AAC sind für eine künftige Re-Encode-Stufe reserviert.

## Metadaten-Dateien

| Endung | Zweck | Erzeugt von |
|--------|-------|-------------|
| `.info` | Framerate, Auflösung, Audio-Tracks, A/V-Offset, VDR-Marks | `ttcut-demux` |
| `.ttcut` | Projektdatei (XML) mit Schnittpunkten | TTCut-ng (`.prj` nur lesend, Legacy-Format) |

## Stream Point Erkennung (Landezonen)

TTCut-ng erkennt automatisch Punkte im Stream, die sich für Schnitte eignen.

| Typ | Beschreibung | Stream |
|-----|-------------|--------|
| Schwarzbild | Vollständig schwarze Frames | Video |
| Stille | Abschnitte unter Lautstärke-Schwellwert | Audio |
| Audioformatwechsel | AC3 Stereo ↔ 5.1 (acmod) | Audio |
| Szenenwechsel | Histogramm-basierte Erkennung (alle Codecs) | Video |
| Seitenverhältnis | 4:3 ↔ 16:9 Wechsel (nur MPEG-2) | Video |
| Pillarbox | 4:3 Inhalt in 16:9 Container (schwarze Balken links/rechts, alle Codecs) | Video |
| Defekte Frames | Extra-Frames aus PTS-Analyse | Video |

Weitere Details: [[Landezonen]]

---
◀ [[Vorschau|Preview]] | [[Home]] | [[Smart Cut]] ▶

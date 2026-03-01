# Changelog

## v0.61.4 (2026-03-01)

**Smart Cut B-Frame Reorder Boundary Fix**

- Case A/B Differenzierung in `reencodeFrames()` wenn B-Frame Reorder Delay CutIn über Stream-Copy-Grenze verschiebt
- Case A: Re-Encode wird zum nächsten Keyframe erweitert
- Case B: Re-Encode-Extension wird übersprungen (POC-Domain-Mismatch vermeiden)
- `needsIDR` Parameter durch `adjustedStreamCopyStart` Output-Parameter ersetzt
- EOS NAL wird immer vor Stream-Copy geschrieben (DPB-Flush)
- Pre-Extension der Decode-Range vor dem Decode-Loop

## v0.61.3 (2026-03-01)

**Navigation/Auto-Save Trennung**

- Navigation-Buttons (B/I/P) in der Navigation-Leiste speichern nicht mehr automatisch
- Trennung von Navigation und Schnittpunkt-Setzen: Navigieren ist frei, Speichern nur über explizite Buttons

## v0.61.2 (2026-03-01)

**Shared VideoStream Position Fix**

- Fix: Shared videoStream Position-Korruption bei Navigation und Schnittpunkt-Bearbeitung
- Expliziter Positions-Parameter in `updateCurrentPosition()` und `checkCutPosition()`

## v0.61.1 (2026-03-01)

**Frame Position Sync Fix**

- Fix: Slider/Positions-Label sprangen zum CutOut bei Navigation-Buttons
- Synchronisation zwischen Slider und Navigation-Buttons korrigiert

## v0.61.0 (2026-02-22)

**H.264 Smart Cut Inter-Segment Stutter Fix**

- `forced-idr=1` + `AV_FRAME_FLAG_KEY` im Encoder: IDR statt Non-IDR I-Frame
- First-Segment Override: Seg 0 = pure Stream-Copy (Decoder startet leer)
- SPS-Inline-Patching mit `max_num_reorder_frames`
- EOS NAL Typ 10→11 (H.264), Typ 36→37 (H.265)
- `computeReorderDelay()` verbessert (20 GOPs)
- MKV Duration Fix
- Separate Preview-Encoder-Preset-Einstellung (Standard: ultrafast)

## v0.60.0 (2026-02-21)

**CLI-to-Library Migration**

- Entfernt: 1.882 Zeilen Dead Code aus ttffmpegwrapper.cpp
- Audio-Cutting: ffmpeg CLI → libav stream-copy API (verlustfrei)
- MKV-Muxing: mkvmerge CLI → libav matroska muxer (Container-Remux + ES-Mux)
- Playback-MKV: QProcess/mkvmerge → TTMkvMergeProvider
- macOS Support-Code entfernt (Linux-only)
- mplex ist das einzige verbleibende externe CLI-Tool

## v0.59.0 (2026-02-21)

**Audio Boundary Burst Detection**

- Burst-Icon + Text in Cut-Liste
- Preview: Burst-Warnung + "Shift -1 Frame" Button
- Warndialog für verbleibende Bursts beim finalen Schnitt

## v0.58.0 (2026-02-20)

**Non-IDR I-Frame Fix + Audio Quality**

- `analyzeCutPoints()` erkennt Non-IDR I-Frames → `needsReencodeAtStart = true`
- EOS NAL Upgrade: H.264 Typ 10→11, H.265 Typ 36→37
- `writeParameterSets()` nach EOS NAL und vor Stream-Copy
- SSIM-Verbesserung: 0.761 → 0.995
- Audio: Click False Positive Fix (-80dBFS Silence Floor)
- Audio: Duration Mismatch 122ms→6ms (Off-by-One Fix)
- ttcut-demux: Bitrate-Autoerkennung via ffprobe

## v0.57.0

**HEVC B-Frame Detection**

- Fix: ttffmpegwrapper.cpp hardcoded alle Non-Keyframes als P-Frames
- Echte `slice_type` Erkennung aus HEVC Slice Header Bitstream

## v0.56.0

**AC3 Header Repair + .info Languages**

- Fix: `ttcut-ac3fix` Heuristik ">=384kbps + stereo = 5.1" war falsch
- Decode-Test vor Reparatur: ffmpeg Validierung
- Audio-Sprachen aus `.info`-Datei laden

## Ältere Versionen (v0.50.0-v0.55.0)

- H.264/H.265 Smart Cut Grundfunktionalität (TTNaluParser + TTESSmartCut)
- SRT-Untertitel-Support
- Vim-Style Tastaturkürzel
- MKV-Ausgabe mit Kapitelmarken
- ttcut-demux mit A/V-Sync-Korrektur und Audio-Padding

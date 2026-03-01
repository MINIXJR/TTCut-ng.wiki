# TTCut-ng

Framegenauer Videoschnitt für MPEG-2, H.264 und H.265 Elementary Streams.

Primär entwickelt zum Schneiden von [VDR](https://www.tvdr.de/)-Aufnahmen (Video Disk Recorder) — Werbung entfernen ohne den gesamten Stream neu zu kodieren. Nur die Frames an den Schnittpunkten werden selektiv neu kodiert.

![TTCut-ng Hauptfenster](https://raw.githubusercontent.com/MINIXJR/TTCut-ng/master/docs/MainWindow.png)

## Features

- **MPEG-2** — direktes Stream-Copy, Re-Encoding nur an Schnittpunkten (via ffmpeg)
- **H.264/H.265** — Smart Cut (~99,5% Stream-Copy, ~0,5% Re-Encode)
- **SRT-Untertitel** — automatisches Laden, Vorschau-Overlay, Schnitt zusammen mit dem Video
- **MKV-Ausgabe** mit Kapitelmarken (via libav matroska muxer)
- **ttcut-demux** — Multi-Core TS-Demuxer mit A/V-Sync-Korrektur und Audio-Padding
- **Tastaturkürzel** für schnelle Frame-Navigation und Schnittpunkt-Auswahl

## Workflow

```
DVB-Aufnahme (TS) → ttcut-demux -e → ES-Dateien + .info → TTCut-ng → MKV
```

## Wiki-Inhalt

- [[Installation]] — Abhängigkeiten, Build, Debian-Paket
- [[Quickstart]] — Schritt für Schritt: Demux → Laden → Schneiden → MKV
- [[Keyboard Shortcuts]] — Alle Tastaturkürzel
- [[Supported Formats]] — Video, Audio, Untertitel, Container
- [[Smart Cut]] — Wie H.264/H.265 Smart Cut funktioniert
- [[ttcut-demux]] — TS-Demuxer Dokumentation
- [[Troubleshooting]] — Wayland, bekannte Limitierungen
- [[Changelog]] — Versionshistorie

## Lizenz

GPLv3+ — siehe [COPYING](https://github.com/MINIXJR/TTCut-ng/blob/master/COPYING)

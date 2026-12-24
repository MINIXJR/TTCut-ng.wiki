<p align="center"><img src="images/ttcut-ng-logo.png" alt="TTCut-ng logo" width="128" height="128"></p>

# TTCut-ng

Framegenauer Videoschnitt für MPEG-2, H.264 und H.265 Elementary Streams.

Primär entwickelt zum Schneiden von [VDR](https://www.tvdr.de/)-Aufnahmen (Video Disk Recorder) — Werbung entfernen ohne den gesamten Stream neu zu kodieren. Nur die Frames an den Schnittpunkten werden selektiv neu kodiert.

![TTCut-ng Hauptfenster](images/ttcutng-main.png)

## Features

- **MPEG-2** — direktes Stream-Copy, Re-Encoding nur an Schnittpunkten (via libav, `mpeg2video`)
- **H.264/H.265** — Smart Cut (~99,5% Stream-Copy, ~0,5% Re-Encode)
- **SRT-Untertitel** — automatisches Laden, Vorschau-Overlay, Schnitt zusammen mit dem Video
- **MKV-Ausgabe** mit Kapitelmarken (via libav matroska muxer)
- **Landezonen** — automatische Erkennung von Schwarzbildern, Stille, Audioformatwechsel, Szenenwechsel, Seitenverhältnisänderungen (4:3/16:9), Pillarbox (4:3 in 16:9), Tonanomalien (kurze Störungen im AC3-Ton: Center+LFE-Störimpulse und schlagartige Tonabbrüche) und defekten Frames; jede Fundstelle lässt sich per Kontextmenü als Cut-In oder Cut-Out übernehmen
- **Tonanomalie-Reparatur** — gefundene Störungen im AC3-Ton lassen sich vor dem Schnitt planen (Vorher/Nachher-Probehören) und werden beim Schnitt repariert: Center+LFE-Störimpulse durch Stille mit Randüberblendung (Kanalauswahl), Tonabbrüche durch eine Ausblendung, Löcher im Ton aus einer zweiten Tonspur
- **Logo-Erkennung** — Senderlogo-Detektion via markad PGM-Import oder manueller ROI-Selektion zur Werbeblock-Navigation
- **Zeitsprung** — Keyframe-Thumbnail-Browser für schnelle Navigation, mit Intervallfilter und einstellbarer Bildgröße
- **Audio-/Untertitel-Delay & Audio-Drift** — Editierbarer per-Track Delay für Ton- und Untertitelspuren (positiv = Spur später, mkvmerge-Konvention), Anzeige des akkumulierten Audio-Frame-Boundary-Drifts pro Schnitt nach Vorschau
- **Spurnamen & MKV-Kennzeichen** — Name, Original, Sehbehindert, Schwerhörig und Anzeige erzwingen je Ton- und Untertitelspur; vorbelegt aus der Aufnahme (`mis` → Sehbehindert, `qks` → Schwerhörig, DVB-Untertitel für Hörgeschädigte), gespeichert im Projekt, geschrieben in MKV und MKA
- **Nur-Audio-Schnitt** — separater Schnitt ohne Video mit Auswahl des Ausgabeformats (Original-ES, Matroska Audio MKA, MP3/AAC reserviert für künftige Re-Encode-Stufe)
- **Projekt-Settings** — Pro Projekt gespeicherte Ausgabe-/Mux-/Encoder-Einstellungen in der `.ttcut`-Datei
- **ttcut-demux** — Multi-Core TS-Demuxer, der den Ton nach Zeitstempeln auf das Bild legt, mit Audio-ES-Reparatur und optionalem Untertitel-Export (`--subs`, inkl. OCR-Text-SRT)
- **Wiedergabe** — Abspielen ab aktueller Position mit Play/Stop, schnellem Vor-/Rücklauf (±2×/±4×) und live mitlaufendem Timecode
- **Tastaturkürzel** für schnelle Frame-Navigation, Schnittpunkt-Auswahl, Wiedergabe (Leertaste, J/K/L) und Menüs

## Workflow

```
DVB-Aufnahme (TS) → ttcut-demux → ES-Dateien + .info → TTCut-ng → MKV
```

## Wiki-Inhalt

- [[Installation]] — Abhängigkeiten, Build, Debian-Paket
- [[Quickstart]] — Schritt für Schritt: Demux → Laden → Schneiden → MKV
- [[Wiedergabe]] — Abspielen mit Play/Stop, schnellem Vor-/Rücklauf und Live-Timecode
- [[Tastaturkürzel|Keyboard Shortcuts]] — Alle Tastaturkürzel
- [[Einstellungen|Settings]] — Einstellungsdialog mit acht Kategorien (Navigation, Suche & Vorschau, Audio & Sprache, Encoder, Multiplexen, Landezonen, Pfade, Logging)
- [[Schnittdialog]] — A/V, Auswahl oder nur Ton schneiden, mit Ausgabe-Optionen
- [[Landezonen]] — Automatische Erkennung möglicher Schnittstellen (Schwarzbild, Stille, Pillarbox, Tonanomalie, etc.)
- [[Tonanomalie-Reparatur]] — Geplante Reparatur von Störimpulsen, Tonabbrüchen und Löchern im AC3-Ton vor dem Schnitt
- [[Logo-Erkennung]] — Senderlogo-Detektion für Werbeblock-Navigation
- [[Zeitsprung]] — Keyframe-Vorschaubilder, ein Klick springt zum Bild (`Strg+G`)
- [[Vorschau|Preview]] — Vorschau, Tonspurwahl, Audio-Burst- und Seitenverhältnis-Warnung
- [[Unterstützte Formate|Supported Formats]] — Video, Audio, Untertitel, Container
- [[Smart Cut]] — Wie MPEG-2 und H.264/H.265 Smart Cut funktioniert
- [[ttcut-demux]] — TS-Demuxer Dokumentation (Multi-File, `-n` Parameter)
- [[VDR Demux Workflow]] — Beispielskript für automatisiertes VDR-Demuxing
- [[ttcut-quality-check]] — Automatisierte Qualitätsprüfung für geschnittene Videos

### Dateiformate

- [[Projektdatei-Format]] — `.ttcut`-Projektdatei (XML-Struktur aller Elemente)
- [[".info" Dateiformat|Info File Format]] — `.info`-Metadaten (für eigene Demux-Tools)
- [[Konfigurationsdatei]] — `TTCut-ng.conf`: Einstellungen, Fenstergeometrie, Schwellwerte
- [[Fehlerbehebung|Troubleshooting]] — Wayland, bekannte Limitierungen
- [[Changelog]] — Versionshistorie

## Lizenz

GPLv3+ — siehe [LICENSE](https://github.com/MINIXJR/TTCut-ng/blob/master/LICENSE)

Tux the penguin im Programm-Logo und in den Screenshots: © Larry Ewing, Simon Budig, Garrett LeSage — erstellt mit [GIMP](https://www.gimp.org/). Siehe [README](http://www.home.unix-ag.org/simon/penguin/README) und [CREDITS.md](https://github.com/MINIXJR/TTCut-ng/blob/master/CREDITS.md).

---
[[Home]] | [[Installation]] ▶

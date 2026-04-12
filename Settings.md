# Einstellungen

Der Einstellungsdialog wird über **Ansicht → Einstellungen** geöffnet und enthält vier Tabs.

## Allgemein

![Einstellungen — Allgemein](images/ttcutng-settings-common.png)

- **Logdatei erstellen**: Aktiviert eine Logdatei im Programmverzeichnis
- **Konsolenausgabe**: Ausführliche Meldungen in der Konsole
- **Erweiterte Logs**: Zusätzliche Debug-Informationen
- **AC3 Kanalformat normalisieren**: Bei Schnitten, an denen das AC3-Kanalformat wechselt (z.B. Stereo → 5.1), wird das Grenzframe automatisch umkodiert. Verhindert Wiedergabestottern.
- **Audio language preference**: Kommaseparierte Liste bevorzugter Audiosprachen (z.B. `deu,eng,fra`). Bestimmt die Reihenfolge der Audiospuren in der Audio-Liste. Akzeptiert 2- und 3-Buchstaben-Codes sowie alternative ISO 639-2 Varianten (`de`/`deu`/`ger` für Deutsch, `fr`/`fra`/`fre` für Französisch, etc.). Leer = System-Locale. Unbekannte Codes werden ignoriert. AC3-Spuren werden immer vor anderen Codecs einsortiert.

## Dateien

![Einstellungen — Dateien](images/ttcutng-settings-files.png)

- **Schnittverzeichnis**: Standardverzeichnis für Schnittergebnisse
- **Temporäres Verzeichnis**: Verzeichnis für temporäre Dateien (Vorschau, Re-Encoding)
- **Zuletzt geöffnete Dateien**: Maximale Anzahl in der Datei-Historie

## Encodierung

![Einstellungen — Encodierung](images/ttcutng-settings-encoding.png)

- **Codec**: Auswahl zwischen MPEG-2, H.264 und H.265 für die Re-Encodierung an Schnittpunkten
- **Qualitätsparameter**: Bitrate bzw. CRF-Wert für den Re-Encoding-Abschnitt

## Multiplexen

![Einstellungen — Multiplexen](images/ttcutng-settings-muxing.png)

- **Ausgabeformat**: MKV (Standard) oder MP4 (via ffmpeg)
- **Kapitelmarken**: Automatische Kapitel an jedem Schnittpunkt einfügen

---
◀ [[Keyboard Shortcuts]] | [[Home]] | [[Schnittdialog]] ▶

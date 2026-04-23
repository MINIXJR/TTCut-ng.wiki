# Schnittdialog

Der Schnittdialog wird über **Audio/Video schneiden** in der Schnittliste geöffnet. Er enthält drei Tabs mit den Schnittparametern.

## Allgemein

![Schnittdialog — Allgemein](images/ttcutng-cutdlg-common.png)

- **Ausgabedatei**: Dateiname für das geschnittene Video (Endung wird automatisch angepasst)
- **Ausgabepfad**: Zielverzeichnis für die Schnittergebnisse
- **Suffix "_cut" anhängen**: Fügt dem Dateinamen automatisch `_cut` hinzu
- **Freier Speicherplatz**: Zeigt verfügbaren Speicher auf Root- und Zielpartition
- **Schnitt-Optionen**:
  - Max. Bitrate in erste Sequenz schreiben (MPEG-2)
  - Sequenz-Ende-Code schreiben (MPEG-2)

## Encodierung

![Schnittdialog — Encodierung](images/ttcutng-cutdlg-encoding.png)

Einstellungen für die Re-Encodierung an den Schnittpunkten:

- **Codec**: MPEG-2, H.264 oder H.265
- **Qualitätsparameter**: Bitrate/CRF für die Re-Encoding-Abschnitte

> **Hinweis:** Bei H.264/H.265 Smart Cut werden nur ~0,5% der Frames neu kodiert (die GOPs an den Schnittkanten). Der Rest wird verlustfrei kopiert.

## Multiplexen

![Schnittdialog — Multiplexen](images/ttcutng-cutdlg-muxing.png)

- **Ausgabeformat**: MKV (Standard) oder MPG (nur MPEG-2-Quellen)
- **Kapitelmarken**: Automatische Kapitelmarken an Schnittgrenzen (nur MKV)

## Schnittvorgang

Nach dem Klick auf **Starten**:

1. Video wird geschnitten (Stream-Copy + Re-Encode an Grenzen)
2. Audio wird geschnitten (Stream-Copy, optional mit AC3-Normalisierung)
   - Ein in der Audio-Liste gesetzter **Delay** (ms) verschiebt die Audio-Schnittgrenzen entsprechend
3. SRT-Untertitel werden geschnitten (falls vorhanden)
4. Alles wird in eine MKV-Datei gemultiplext

Ein Fortschrittsbalken zeigt den Status an.

---
◀ [[Einstellungen|Settings]] | [[Home]] | [[Unterstützte Formate|Supported Formats]] ▶

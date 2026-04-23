# Einstellungen

Der Einstellungsdialog wird über **Ansicht → Einstellungen** geöffnet und enthält vier Tabs.

## Allgemein

![Einstellungen — Allgemein](images/ttcutng-settings-common.png)

- **Logdatei erstellen**: Aktiviert eine Logdatei im Programmverzeichnis
- **Konsolenausgabe**: Ausführliche Meldungen in der Konsole
- **Erweiterte Logs**: Zusätzliche Debug-Informationen
- **AC3 Kanalformat normalisieren**: Bei Schnitten, an denen das AC3-Kanalformat wechselt (z.B. Stereo → 5.1), wird das Grenzframe automatisch umkodiert. Verhindert Wiedergabestottern.

### Audio-Sprachpräferenz

Kommaseparierte Liste bevorzugter Audiosprachen (z.B. `deu,eng,fra`). Bestimmt die Reihenfolge der Audiospuren in der Audio-Liste.

**Sortier-Priorität:**

1. **AC3 vor anderen Codecs** — AC3-Spuren werden immer oberhalb von MP2/MP3 einsortiert
2. **Sprach-Präferenz** — innerhalb der Codec-Gruppe gewinnt die Sprache mit dem niedrigsten Index in der Liste
3. **Entdeckungs-Reihenfolge** — alphabetisch nach Dateinamen

Wenn das Feld leer ist, wird die System-Locale als Präferenz verwendet (bei deutschem Desktop → `deu` zuerst).

**Akzeptierte Eingabeformate:**

- **2-Buchstaben ISO 639-1**: `de`, `en`, `fr`, `it`, ...
- **Kanonische 3-Buchstaben Codes**: `deu`, `eng`, `fra`, ...
- **Alternative ISO 639-2 Varianten**: `ger`→`deu`, `fre`→`fra`, `nld`→`dut`, `ces`→`cze`, `zho`→`chi`, `ell`→`gre`, `slk`→`slo`, `ron`→`rum`, `mkd`→`mac`, `fas`→`per`

Die Eingabe wird beim Speichern normalisiert; unbekannte Codes werden stillschweigend verworfen. Beispiel: `de, DEU, fre, XX` wird zu `deu,fra`.

**Beispiele:**

Material: `show_deu.ac3`, `show_deu.mp2`, `show_eng.ac3`, `show_fra.mp2`

| Präferenz      | Reihenfolge in der Audio-Liste |
|----------------|--------------------------------|
| leer (de_DE Locale) | `deu.ac3`, `eng.ac3`, `deu.mp2`, `fra.mp2` |
| `eng,deu`      | `eng.ac3`, `deu.ac3`, `deu.mp2`, `fra.mp2` |
| `fra`          | `deu.ac3`, `eng.ac3`, `fra.mp2`, `deu.mp2` *(AC3-Regel sticht Präferenz)* |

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

- **Ausgabeformat**: MKV (Standard, via libav matroska muxer) oder MPG (nur MPEG-2, via mplex)
- **Kapitelmarken**: Automatische Kapitel an jedem Schnittpunkt einfügen (nur MKV)

---
◀ [[Keyboard Shortcuts]] | [[Home]] | [[Schnittdialog]] ▶

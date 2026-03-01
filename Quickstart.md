# Quickstart

Schritt-für-Schritt-Anleitung zum Schneiden einer DVB-Aufnahme.

## 1. Demuxen

DVB-Aufnahmen liegen als MPEG-TS (Transport Stream) vor. TTCut-ng arbeitet mit Elementary Streams — die TS-Datei muss zuerst demuxed werden.

### H.264/H.265 (empfohlen: ttcut-demux)

```bash
ttcut-demux -e Aufnahme.ts
```

Erzeugt:
- `Aufnahme.264` oder `Aufnahme.265` (Video ES)
- `Aufnahme_deu.ac3`, `Aufnahme_eng.ac3` usw. (Audio-Spuren)
- `Aufnahme.info` (Metadaten: Framerate, Auflösung, Audio-Tracks, A/V-Offset)

Siehe [[ttcut-demux]] für alle Optionen.

### MPEG-2 (Alternative: ProjectX)

```bash
projectx Aufnahme.ts
```

> **Hinweis:** ProjectX erzeugt keine `.info`-Datei. Funktionen wie A/V-Sync-Korrektur stehen ohne `.info` nicht zur Verfügung. `ttcut-demux -e` wird auch für MPEG-2 empfohlen.

## 2. Dateien in TTCut-ng laden

```bash
QT_QPA_PLATFORM=xcb ttcut-ng   # Unter Wayland
```

1. **Video öffnen**: Datei → Video öffnen → `.264` / `.265` / `.m2v` auswählen
2. **Audio hinzufügen**: Datei → Audio hinzufügen → `.ac3` / `.mp2` auswählen
3. **SRT-Untertitel**: Werden automatisch geladen wenn eine `.srt`-Datei mit gleichem Dateinamen existiert

![TTCut-ng mit geladenem Projekt](images/ttcutng-main.png)

## 3. Navigieren und Schneiden

### Navigation

- **Frame vor/zurück**: Pfeiltasten oder `j`/`k`
- **I-Frame springen**: `I` (vor) / `Ctrl+I` (zurück)
- **Größere Sprünge**: `Ctrl+Pfeiltaste` (200 Frames), `Page Up/Down` (80 Frames)
- **Zum Anfang/Ende**: `Home`/`g` bzw. `End`/`G`

Alle Tastaturkürzel: [[Keyboard Shortcuts]] oder `?` im Programm.

### Schnittpunkte setzen

1. Zum gewünschten **Cut-In** navigieren → `[` drücken (oder "Set Cut-In" Button)
2. Zum gewünschten **Cut-Out** navigieren → `]` drücken (oder "Set Cut-Out" Button)
3. Der Schnitt erscheint in der Cut-Liste

Wiederholen für weitere Segmente (z.B. Werbepausen überspringen).

![Cut-In/Cut-Out Frames und Navigation](images/ttcutng-frames.png)

![Schnittliste mit 4 Segmenten](images/ttcutng-cutlist.png)

### Vorschau

- **Einzelner Schnitt**: Schnitt in der Liste anklicken → Preview-Button
- **Play-Button**: Im "Current Frame"-Widget → spielt ab aktueller Position mit Audio (via mpv)

## 4. Schneiden und MKV erzeugen

**AV Cut** → startet den Schneidvorgang:

- **H.264/H.265**: Smart Cut (~99,5% Stream-Copy, ~0,5% Re-Encode an Grenzen)
- **MPEG-2**: Re-Encode an Schnittpunkten, Stream-Copy dazwischen

Das Ergebnis ist eine MKV-Datei mit:
- Geschnittenes Video
- Alle ausgewählten Audio-Spuren
- SRT-Untertitel (falls vorhanden)
- Kapitelmarken (konfigurierbar)

## 5. Projekt speichern

Datei → Projekt speichern → `.prj`-Datei. Enthält:
- Pfade zu Video/Audio/Untertitel
- Alle Schnittpunkte
- Marker

Kann später mit Datei → Projekt öffnen wieder geladen werden.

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

Die Tabs **Videodatei**, **Audiodateien** und **Untertitel** zeigen die geladenen Dateien:

![Tabs: Videodatei, Audiodateien, Untertitel](images/ttcutng-tabs.png)

![TTCut-ng mit geladenem Projekt](images/ttcutng-main.png)

## 3. Navigieren und Schneiden

### Navigation

Das **Navigation**-Panel (rechts) enthält Buttons zum Springen nach Frame-Typ:

![Navigations-Panel: I/P/B/F Buttons, Cut-In/Out setzen, Marker](images/ttcutng-nav-panel.png)

- **I◀ / I▶**: Vorheriger / Nächster I-Frame
- **P◀ / P▶**: Vorheriger / Nächster P-Frame
- **B◀ / B▶**: Vorheriger / Nächster B-Frame
- **F◀ / F▶**: Vorheriger / Nächster Frame (beliebig)

Alternativ per Tastatur: `j`/`k` (Frame), `I`/`Ctrl+I` (I-Frame), `Ctrl+Pfeiltaste` (200 Frames).

Alle Tastaturkürzel: [[Keyboard Shortcuts]] oder `?` im Programm.

### Schnittpunkte setzen

1. Zum gewünschten **Cut-In** navigieren → `[` drücken (oder **Cut-In setzen** Button)
2. Zum gewünschten **Cut-Out** navigieren → `]` drücken (oder **Cut-Out setzen** Button)
3. **Bereich zur Schnittliste hinzufügen** klicken (oder automatisch bei `]`)
4. Der Schnitt erscheint in der Schnittliste

Wiederholen für weitere Segmente (z.B. Werbepausen überspringen).

Links das **Cut-Out Frame** (zeigt den Cut-Out des selektierten Schnitts), rechts das **Aktuelle Frame** (aktuelle Navigator-Position):

![Cut-In/Cut-Out Frames und Navigation](images/ttcutng-frames.png)

Die **Positions-Leiste** zeigt Zeitcode, Frame-Nummer und Frame-Typ. Der Slider und die Segment-Leiste visualisieren die Schnittpunkte:

![Positions-Leiste, Slider und Segment-Anzeige](images/ttcutng-controls.png)

Die **Schnittliste** zeigt alle definierten Segmente mit Cut-In, Cut-Out, Länge und Audio-Versatz:

![Schnittliste mit 4 Segmenten](images/ttcutng-cutlist-detail.png)

### Vorschau

- **Einzelner Schnitt**: Schnitt in der Liste anklicken → **Vorschau** Button
- **Play-Button** (▶): In der Positions-Leiste → spielt ab aktueller Position mit Audio (via mpv)

## 4. Schneiden und MKV erzeugen

Die Aktions-Buttons rechts neben der Schnittliste:

![Aktions-Buttons: Vorschau, Audio/Video schneiden, Auswahl schneiden](images/ttcutng-action-buttons.png)

**Audio/Video schneiden** → startet den Schneidvorgang:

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

## 6. Automatische Schnittpunkte (Landezonen)

Die **Landezonen**-Funktion analysiert den Stream automatisch und erkennt:
- Schwarzbilder (black frames)
- Stille (silence)
- Audioformatwechsel (AC3 Stereo/5.1)
- Szenenwechsel (scene changes)
- Seitenverhältnisänderungen (MPEG-2 4:3/16:9)

Die erkannten Punkte werden im Landezonen-Widget angezeigt. Aus den erkannten Punkten werden automatisch Schnittvorschläge abgeleitet. Per Doppelklick auf einen Eintrag springt man direkt zum entsprechenden Frame.

## 7. Schnelle Navigation (Zeitsprung)

Der **Zeitsprung**-Browser zeigt Thumbnails aller Keyframes:
- Seitenweise Navigation durch das gesamte Video
- Dynamische Seitenverhältnisanpassung der Thumbnails
- Intervallfilter (z.B. jeden 5./10./30. Keyframe anzeigen)
- Doppelklick auf ein Thumbnail springt zum entsprechenden Frame

---
◀ [[Installation]] | [[Home]] | [[Landezonen]] ▶

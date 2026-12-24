# Quickstart

Schritt-für-Schritt-Anleitung zum Schneiden einer DVB-Aufnahme.

## 1. Demuxen

DVB-Aufnahmen liegen als MPEG-TS (Transport Stream) vor. TTCut-ng arbeitet mit Elementary Streams — die TS-Datei muss zuerst demuxed werden.

### H.264/H.265 (empfohlen: ttcut-demux)

```bash
ttcut-demux Aufnahme.ts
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

> **Hinweis:** ProjectX erzeugt keine `.info`-Datei. Funktionen wie A/V-Sync-Korrektur stehen ohne `.info` nicht zur Verfügung. `ttcut-demux` wird auch für MPEG-2 empfohlen.

## 2. Dateien in TTCut-ng laden

```bash
ttcut-ng                       # leer starten
ttcut-ng film.264              # Video- oder Projektdatei direkt öffnen
ttcut-ng --project film.ttcut  # Projektdatei laden
ttcut-ng --help                # alle Optionen anzeigen
```

**Kommandozeilenoptionen:**

| Option | Wirkung |
|--------|---------|
| `<datei>` | Positionsargument: öffnet eine Video- (`.264`/`.h264`, `.265`/`.h265`/`.hevc`, `.m2v`/`.mpv`) oder Projektdatei (`.ttcut`) |
| `--project <datei>` | Lädt eine `.ttcut`-Projektdatei |
| `--help` | Zeigt die Hilfe mit allen Optionen |

> Die Flags `--screenshots` (samt `--screenshot-set`) und `--auto-cut` sind interne Entwickler-/QC-Optionen und nicht für den normalen Gebrauch gedacht.

1. **Video öffnen**: Datei → Video öffnen → `.264` / `.265` / `.m2v` auswählen (alle Endungen: [[Unterstützte Formate|Supported Formats]])
2. **Audio öffnen**: Datei → Audio öffnen → `.ac3` / `.mp2` / `.mpa` / `.mp3` auswählen
3. **SRT-Untertitel**: Werden automatisch geladen wenn eine `.srt`-Datei mit gleichem Dateinamen existiert

In der **Audio-Liste** (Tab *Audiodateien*) kann pro Spur editiert werden:
- **Verzögerung** (±9999 ms): Manuelle A/V-Sync-Korrektur, wird beim Audio-Schnitt angewendet — positiv = Ton spielt später (mkvmerge-Konvention)
- **Sprache**: ISO 639-2/B Code (`deu`, `eng`, ...) — wird automatisch aus Dateinamen (`_deu.ac3`) oder `.info`-Datei erkannt
- **Name**: Spurname in der MKV (z.B. „Hörfilm"); leer = kein Name
- **Original**, **Sehbehindert**, **Schwerhörig**: Kennzeichen der Spur in der MKV

![Audio-Liste mit Name und Kennzeichen](images/ttcutng-audiolist.png)

Alle Werte werden in der `.ttcut`-Projektdatei gespeichert und beim Schnitt in die MKV geschrieben (bei „Audio schneiden" mit dem Format Matroska Audio in die MKA).

**Vorbelegung aus der Aufnahme:** Eine Tonspur mit der Sprachkennung `mis` (Audiodeskription) bekommt „Sehbehindert", eine mit `qks` (ARD „Klare Sprache") „Schwerhörig"; beide bekommen die Sprache Deutsch. Der Tooltip des Kästchens nennt den Grund. Die Vorbelegung lässt sich von Hand ändern; eine im Projekt gespeicherte Sprache hat Vorrang. „Original" wird nie vorbelegt.

Der Fenstertitel zeigt bei geöffnetem Projekt dessen Namen (`<Projekt> -
TTCut-ng - <Version>`); ein Stern (`*`) hinter der Versionsnummer markiert
ungespeicherte Änderungen — an den Schnitten ebenso wie an Verzögerung,
Sprache, Name, Kennzeichen, Reihenfolge oder Entfernen einer Spur. Ohne geöffnetes Projekt steht dort nur die
Versionszeile (`TTCut-ng - <Version>`).

In der **Untertitel-Liste** (Tab *Untertitel*) gibt es ebenfalls eine editierbare **Verzögerung** (±9999 ms): Sie verschiebt die Untertitel im Vorschau-Overlay, bei der Wiedergabe und im Schnitt — positiv = Untertitel erscheinen später (mkvmerge-Konvention). Dazu kommen **Sprache**, **Name** und die Kennzeichen **Original**, **Schwerhörig** und **Anzeige erzwingen** (MKV-Flag „forced"). Auch diese Werte werden in der `.ttcut`-Projektdatei gespeichert.

![Untertitel-Liste mit Name und Kennzeichen](images/ttcutng-subtitlelist.png)

DVB-Untertitel, die der Sender für Hörgeschädigte kennzeichnet, bekommen „Schwerhörig" vorbelegt (über `ttcut-demux` und die `.info`). „Anzeige erzwingen" wird nie vorbelegt.

![TTCut-ng mit geladenem Projekt](images/ttcutng-main.png)

## 3. Navigieren und Schneiden

### Navigation

Das **Navigation**-Panel (rechts) enthält Buttons zum Springen nach Frame-Typ:

![Navigations-Panel: I/P/B Buttons, Cut-In/Out setzen, Marker](images/ttcutng-nav-panel.png)

- **I◀ / I▶**: Vorheriger / Nächster I-Frame (nur Keyframes)
- **P◀ / P▶**: Vorheriger / Nächster P- oder I-Frame
- **B◀ / B▶**: Vorheriger / Nächster Frame (B, P oder I)

Alternativ per Tastatur: `Links`/`Rechts` (Frame), `I`/`Strg+I` (I-Frame), `Strg+Pfeiltaste` (Standard 200 Frames).

Alle Tastaturkürzel: [[Keyboard Shortcuts]] oder im Programm über das Menü **Hilfe → Tastenkürzel**.

### Schnittpunkte setzen

1. Zum gewünschten **Cut-In** navigieren → `[` drücken (oder **Cut-In setzen** Button)
2. Zum gewünschten **Cut-Out** navigieren → `]` drücken (oder **Cut-Out setzen** Button)
3. **Bereich zur Schnittliste hinzufügen** klicken
4. Der Schnitt erscheint in der Schnittliste

Wiederholen für weitere Segmente (z.B. Werbepausen überspringen).

Links das **Cut-Out Frame** (zeigt den Cut-Out des selektierten Schnitts), rechts das **Aktuelle Frame** (aktuelle Navigator-Position):

![Cut-In/Cut-Out Frames und Navigation](images/ttcutng-frames.png)

> **Gleichen Frame suchen:** Der **Suche**-Button unter dem Cut-Out-Frame sucht
> ausgehend vom Cut-Out die Frame-Position im aktuellen Stream, die demselben
> Bild entspricht. Praktisch, um an einer zweiten Stelle (oder in einer anderen
> Aufnahme desselben Materials) den passenden Frame präzise wiederzufinden.

Die **Positions-Leiste** zeigt Zeitcode, Frame-Nummer und Frame-Typ. Der Slider und die Segment-Leiste visualisieren die Schnittpunkte:

Beim **Ziehen** des Sliders folgt das Bild in Keyframe-Schritten — schnell
genug, um die Position live zu verfolgen. Beim **Loslassen** wird das exakte
Zielbild dekodiert und angezeigt; die Positionsanzeige zeigt immer das
tatsächlich dargestellte Bild. Übersprungene Zwischenpositionen werden nicht
dekodiert — auch ein weiter Sprung kostet nur einen Dekodiervorgang.

![Positions-Leiste, Slider und Segment-Anzeige](images/ttcutng-controls.png)

### Zu einem Frame oder Zeitpunkt springen

Ein Klick auf die Positionsanzeige öffnet einen kleinen Dialog mit zwei
Feldern, die miteinander gekoppelt sind: der Frame-Nummer und dem Zeitcode.
Wer eines der beiden ändert, sieht das andere sofort mitlaufen — man kann also
`63376` eintippen oder `01:28:01` und landet beim selben Bild. Ein deutsches
Dezimalkomma (`01:28:01,500`) wird ebenso akzeptiert wie der Punkt. Werte
hinter dem Ende der Aufnahme werden auf den letzten Frame begrenzt.

![Zu Frame oder Zeitpunkt springen](images/ttcutng-goto-frame.png)

Vorbelegt ist die Position, von der aus der Dialog geöffnet wurde.

Die **Schnittliste** zeigt alle definierten Segmente mit Cut-In, Cut-Out, Länge, Audio-Drift und Hinweis:

![Schnittliste mit 4 Segmenten](images/ttcutng-cutlist-detail.png)

Die **Audio-Drift**-Spalte zeigt den akkumulierten Audio-Frame-Boundary-Drift pro Schnitt (berechnet bei der Vorschau, bezogen auf die erste Audiospur). Vor der Vorschau steht dort "—".

Die **Hinweis**-Spalte warnt vor drei Auffälligkeiten an den Schnittgrenzen. Der Tooltip nennt jeweils die Details; treten mehrere zugleich auf, stehen sie nebeneinander (z.B. `Burst Ende + AC3 Ende`).

| Eintrag | Bedeutung |
|---|---|
| `Burst Anfang` / `Burst Ende` / `Burst Anfang+Ende` | Ein lautes Audio-Fragment (Werbe-Burst) liegt am Cut-In, am Cut-Out oder an beiden. Der Tooltip nennt Pegel und Umgebungspegel in dB. Korrigieren lässt sich das in der [[Vorschau|Preview]]. Siehe [[Grenzen der Burst-Erkennung|Troubleshooting#grenzen-der-burst-erkennung]]. |
| `Format Anfang` / `Format Ende` / `Format Anfang+Ende` | Nur MPEG-2: Das Seitenverhältnis (4:3/16:9) am Rand des Schnitts weicht vom Format ab, das im Schnitt überwiegt – typisch, wenn der Cut-In noch ein Bild des Sender-Trailers erwischt. Der Tooltip nennt den Frame, ab dem das überwiegende Format beginnt, und den Abstand, etwa `Beginnt in 4:3, der Schnitt ist ab Frame 23976 16:9 (+1)`. Das ist mehr als ein Schönheitsfehler: Die MKV-Datei übernimmt das Seitenverhältnis des ersten Frames für die ganze Datei, ein 16:9-Film wird dann gestaucht abgespielt. Korrigieren lässt sich das in der [[Vorschau|Preview]]. |
| `AC3 Anfang` / `AC3 Ende` / `AC3 Anfang+Ende` | Das AC3-Kanalformat am Rand des Schnitts weicht vom Format des übrigen Segments ab (z.B. Stereo statt 5.1, weil der Sender zu früh umgeschaltet hat). Der Tooltip nennt den Wechsel, etwa `Audioformatwechsel am Ende: 3/2 → 2/0`. Ist [[AC3 Kanalformat normalisieren|Settings]] aktiv, ergänzt er `(Wird beim Schnitt normalisiert)`. |

### Vorschau

- **Einzelner Schnitt**: Schnitt in der Liste anklicken → **Vorschau** Button
- Die Vorschau öffnet mit einem Standbild, **Start** spielt ab. **Vor** wechselt zum nächsten Schnitt und spielt ihn gleich ab; **Zurück** springt an den Anfang und beim nächsten Klick zum vorherigen Schnitt, beides als Standbild. Am Ende eines Clips bleibt das Bild auf dem letzten Frame stehen. Einzelheiten: [[Vorschau|Preview]]
- Die Wiedergabe im Hauptfenster ist unter [[Wiedergabe]] beschrieben

## 4. Schneiden und MKV erzeugen

**A/V schneiden** (rechts neben der Schnittliste) → startet den [[Schnittdialog]]:

- **H.264/H.265**: Smart Cut (~99,5% Stream-Copy, ~0,5% Re-Encode an Grenzen)
- **MPEG-2**: Re-Encode an Schnittpunkten, Stream-Copy dazwischen

Das Ergebnis ist eine MKV-Datei mit:
- Geschnittenes Video
- Alle ausgewählten Audio-Spuren
- SRT-Untertitel (falls vorhanden)
- Kapitelmarken (konfigurierbar)

## 5. Projekt speichern

Datei → Projekt speichern → `.ttcut`-Datei. Enthält:
- Pfade zu Video/Audio/Untertitel
- Alle Schnittpunkte
- Marker und Landezonen
- Logo-Profil
- Per-Track Audio- und Untertitel-Delay, Sprache
- Projekt-spezifische Einstellungen: Ausgabepfad, Dateiname, Encoder- und Muxer-Optionen

Beim Laden überschreiben die Projekt-Einstellungen temporär die globalen Defaults. Beim Schließen des Projekts werden die Globals wiederhergestellt — die Projekt-Werte bleiben nur im Projekt.

Siehe [[Projektdatei-Format]] für die vollständige XML-Spezifikation. Kann später mit Datei → Projekt öffnen wieder geladen werden.

## 6. Automatische Schnittpunkte (Landezonen)

Die **Landezonen**-Funktion analysiert den Stream automatisch und erkennt:
- Schwarzbilder (black frames)
- Stille (silence)
- Audioformatwechsel (AC3 Stereo/5.1)
- Szenenwechsel (scene changes)
- Seitenverhältnisänderungen (MPEG-2 4:3/16:9)
- Pillarbox-Erkennung (4:3 in 16:9, alle Codecs)

Die erkannten Punkte werden im Landezonen-Widget angezeigt. Per Doppelklick auf einen Eintrag springt man direkt zum entsprechenden Frame; per Rechtsklick → **Als Schnittanfang setzen** / **Als Schnittende setzen** wird die Stelle zum Cut-In bzw. Cut-Out.

## 7. Schnelle Navigation (Zeitsprung)

Der **Zeitsprung**-Browser zeigt Thumbnails aller Keyframes:
- Seitenweise Navigation durch das gesamte Video
- Dynamische Seitenverhältnisanpassung der Thumbnails
- Intervallfilter (z.B. alle 5/10/30 Sekunden)
- Doppelklick auf ein Thumbnail springt zum entsprechenden Frame

---
◀ [[Installation]] | [[Home]] | [[Landezonen]] ▶

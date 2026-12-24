# ttcut-demux

Demux-Tool für TS-Dateien mit MPEG-2-, H.264- oder H.265-Video und der empfohlene Weg für alle drei Codecs (ProjectX kann nur MPEG-2 und schreibt keine `.info`).

## Verwendung

```bash
ttcut-demux Aufnahme.ts
```

ttcut-demux extrahiert Elementary Streams (Video + Audio + Untertitel + `.info`-Metadaten) — das ist der einzige Betriebsmodus.

### Optionen

| Option | Beschreibung |
|--------|-------------|
| `-e` | Ohne Funktion — ES-Extraktion ist der Standard. Wird aus Kompatibilität zu bestehenden Skripten weiter akzeptiert. |
| `-A` | AC3-Header-Reparatur deaktivieren (Standard: aktiv) |
| `-n NAME` | Ausgabe-Basisnamen setzen (Standard: Eingabedateiname) |
| `--subs` / `--no-subs` | Untertitel-Export ein-/ausschalten (Standard: aus) — siehe [Untertitel-Export](#untertitel-export) |
| `-h` | Zeigt die Hilfe an |

### Beispiele

```bash
# Elementary Streams extrahieren
ttcut-demux input.ts output_dir/

# VDR-Aufnahme (Multi-File wird automatisch erkannt)
ttcut-demux /video/rec/00001.ts .

# VDR-Aufnahme mit benutzerdefiniertem Ausgabenamen
ttcut-demux -n Tatort /video/rec/00001.ts output_dir/

# Ohne AC3-Header-Reparatur
ttcut-demux -A input.ts output_dir/
```

### Ausgabedateien

```
Aufnahme.264          # Video Elementary Stream (oder .265 für HEVC)
Aufnahme_deu.ac3      # Audio (deutsch)
Aufnahme_eng.ac3      # Audio (englisch, falls vorhanden)
Aufnahme_deu.srt      # Text- oder OCR-Untertitel (nur mit --subs)
Aufnahme_deu.mks      # DVB-Bitmap-Untertitel, Matroska (nur mit --subs)
Aufnahme.info         # Metadaten
Aufnahme.logo.pgm     # markad Senderlogo (falls vorhanden)
```

Untertitelspuren werden nur auf Wunsch exportiert (`--subs`) — Details siehe [Untertitel-Export](#untertitel-export).

Mit `-n Tatort` werden die Dateien entsprechend benannt: `Tatort.264`, `Tatort_deu.ac3`, `Tatort.info`, `Tatort.logo.pgm`.

Die Logo-Datei wird automatisch aus dem VDR-Aufnahmeverzeichnis kopiert, wenn markad dort eine `*-P0.pgm` erzeugt hat. TTCut-ng lädt sie beim Öffnen automatisch für die [[Logo-Erkennung]].

## VDR Multi-File-Aufnahmen

VDR teilt Aufnahmen in 2-GB-Segmente auf:

```
/video/Tatort/2025-01-15.20.15.rec/
├── 00001.ts    (2.0 GB)
├── 00002.ts    (2.0 GB)
├── 00003.ts    (1.3 GB)
├── info
└── marks
```

### Automatische Erkennung

Wenn die Eingabedatei dem VDR-Namensschema entspricht, erkennt ttcut-demux automatisch alle Geschwister-Segmente:

- **VDR >= 1.7.x**: `00001.ts`, `00002.ts`, ... (5-stellig)
- **VDR < 1.7.x**: `001.vdr`, `002.vdr`, ... (3-stellig)

```bash
# Einfach das erste Segment übergeben — der Rest wird automatisch gefunden
ttcut-demux -n Tatort /video/Tatort/2025-01-15.20.15.rec/00001.ts output/
```

Ausgabe:
```
[INFO] VDR multi-file recording detected: 3 segments (5.3 GB total)
[INFO]   00001.ts (2.0G)
[INFO]   00002.ts (2.0G)
[INFO]   00003.ts (1.3G)
[INFO] Total duration across 3 segments: 5372.840000s
```

### Technischer Hintergrund

ttcut-demux liest die Segmente über eine Liste für den ffmpeg **concat-Demuxer**; sie liegt als temporäre Datei im Ausgabeverzeichnis und wird nach dem Demux entfernt. Vorher prüft `ttcut-pts-analyze --boundaries` jede Dateigrenze: VDR teilt nach Größe, ein Ton-Paket kann deshalb in einer Datei beginnen und in der nächsten enden. Setzt sich die nächste Datei Byte für Byte fort, werden beide als ein Stream gelesen (`concat:`-Protokoll) — das geteilte Paket bleibt ganz, an der Grenze entsteht keine Stille. Eine Schnittstelle von VDR bleibt dagegen ein eigener Listeneintrag, weil dort das letzte Paket angeschnitten sein kann.

Ein Aufnahmepfad mit `|` oder `'` lässt sich derzeit nicht lesen (Trennzeichen der `concat:`-Angabe bzw. der Liste).

Die Dauer wird durch Summierung der Einzelsegment-Dauern berechnet (ffprobe liefert beim Verketten nur die Dauer des ersten Segments).

## .info Datei

Die `.info`-Datei enthält Metadaten die TTCut-ng für optimales Schneiden benötigt. Detaillierte Formatbeschreibung: [["info" Dateiformat|Info File Format]]

| Feld | Beschreibung |
|------|-------------|
| Framerate | z.B. 25 fps (PAL) oder 29.97 fps (NTSC) |
| Auflösung | z.B. 1920x1080 |
| Audio-Tracks | Datei, Codec, Sprache und erster Zeitstempel pro Track, dazu der Versatz unter einem Audio-Frame (`audio_N_start_offset_ms`) |
| A/V-Offset | Audio-Video Sync-Offset in Millisekunden |
| Duration Mismatch | Unterschied zwischen Video- und Audio-Dauer |
| VDR Marks | Markierungen aus `.marks`-Datei (falls vorhanden) |
| Extra-Frames | Frame-Indices mit doppelter PTS aus der PTS-Analyse — Feldpaar-Bilder oder TS-Korruption (falls erkannt) |

## Defekt-Erkennung und -Reparatur

Beschädigte Aufnahmen — etwa durch TS-Paket-Korruption oder einen VDR-Signalverlust an einer Segmentgrenze — erkennt und repariert `ttcut-demux` automatisch beim Demux, statt sie unbemerkt durchzureichen.

### Was passiert

ttcut-demux legt jeden Audio-Frame auf das Bild, das sein Zeitstempel nennt — gelesen aus der Original-Aufnahme, vom ersten bis zum letzten Bild, über alle Segmente einer VDR-Mehrteil-Aufnahme und über jede Störung hinweg:

- **Audio-Frames ohne Bild** — vor dem ersten Bild, hinter dem letzten oder in einer Bildlücke (Bilder fehlen, meist bei Signalverlust) — werden weggelassen. Als Lücke zählt ein Abstand von mehr als anderthalb Bilddauern; dass einzelne Bilder einen Zeitstempel-Tick zu früh oder zu spät kommen, wie bei manchen HD-Sendern, ist keine Lücke. Hinter der Lücke sitzt der Ton wieder auf seinem Bild.
- **Fehlende Audio-Frames** (z.B. ein Empfangsaussetzer nur im Ton, auch am Anfang und am Ende der Aufnahme) werden durch Stille im Format der Spur ersetzt: gleicher Codec, gleiche Abtastrate, Kanalbelegung und Bitrate (z.B. 5.1 statt fälschlich Stereo), damit kein hörbarer Bruch entsteht.
- **Beschädigte Ton-Pakete** (ein Paket, das nicht genau einen Frame enthält, etwa Müll neben dem Frame): Steckt darin ein ganzer, gültiger Frame, wird er behalten und auf sein Bild gelegt, sonst tritt Stille an seine Stelle. Jedes solche Paket innerhalb der Aufnahme wird gemeldet und erscheint als „Ton-Datenfehler"-Marker.
- **Strukturschäden im Audio-ES** (Fremdbytes zwischen gültigen Frames, CRC-defekte Frames): `ttcut-audiofix` läuft pro Tonspur über den extrahierten Elementary Stream, entfernt Fremdbytes und meldet CRC-defekte Frames, ohne sie zu verändern. Ohne diese Bereinigung konnte ein Bruch in der Frame-Kette den libav-Demuxer die Spur vorzeitig aufgeben lassen — der Ton endete dann weit vor dem Bild.

Die Audio-Frames werden kopiert, nie neu kodiert — erhaltener Ton bleibt bitgenau unverändert, und ein Wechsel der Kanalbelegung mitten in einer AC3-Spur (Stereo ↔ 5.1) bleibt erhalten. Weil nur ganze Audio-Frames gesetzt werden, bleibt je Tonspur ein Rest unterhalb eines Audio-Frames. Er steht als `audio_N_start_offset_ms` in der `.info`-Datei, und TTCut-ng rechnet ihn beim Schnitt zur Verzögerung der Spur dazu. Jeder Frame wird an dieser Lage der Spur ausgerichtet, auch hinter Schadstellen und VDR-Schnittstellen: keiner liegt mehr als einen halben Audio-Frame neben der Stelle, die TTCut-ng mit dieser Verzögerung annimmt. Dafür fallen an solchen Stellen einzelne Frames weg oder werden durch Stille ersetzt.

Lässt sich eine Tonspur nicht auf das Bild legen (ihr Codec ist weder MP2 noch AC3/E-AC3, oder die extrahierte Datei passt nicht zu den gelesenen Paketen), bleibt sie, wie sie extrahiert wurde, und das Log warnt mit `left as extracted (NOT aligned to the picture)`.

Fehlt `audio_N_start_offset_ms` in der `.info`, weil die Aufnahme mit einem älteren ttcut-demux demuxt wurde, behält sie ihren Versatz zwischen Ton und Bild — solche Aufnahmen neu demuxen.

### Meldungen und .info-Felder

Jede gefundene und reparierte Stelle wird in der .info-Datei vermerkt:

| Feld | Bedeutung |
|------|-----------|
| `es_missing_frames` / `es_missing_ranges` | Video-Bildlücken (Frame-Bereiche, die in der Aufnahme fehlen) |
| `corrupt_frame_ranges` | Bildbereiche, die zwar vorhanden, aber als beschädigt erkannt sind |
| `audio_N_trimmed_ms` | Pro Audiospur: am Anfang weggelassener Ton (Audio-Frames vor dem ersten Bild) |
| `audio_N_silence_ms` / `audio_N_removed_ms` | Pro Audiospur: wie viel Stille eingefügt wurde (am Anfang, in Tonlücken, am Ende) bzw. wie viel Ton in Bildlücken weggelassen wurde |
| `audio_N_start_offset_ms` | Pro Audiospur: der Rest unterhalb eines Audio-Frames, den TTCut-ng beim Schnitt zur Verzögerung der Spur rechnet |
| `audio_N_corrupt_ranges` / `audio_N_junk_bytes` / `audio_N_dropped_frames` | Pro Audiospur: Video-Frame-Bereiche mit Audio-Strukturschäden (`S-E,...`, ≤2 s gebündelt), entfernte Fremdbytes, dabei verworfene Audio-Frames |

Zusätzlich prüft ttcut-demux die Gesamtzahl der Bilder im Ergebnis gegen die erwartete Anzahl und warnt laut, falls ein stilles Loch (ohne erkennbaren Zeitstempel-Sprung) übrig geblieben sein sollte.

### Wenn eine Aufnahme nicht mehr zu retten ist

Übersteigt der Schaden ein Maß, bei dem das Ergebnis voraussichtlich unbrauchbar
ist, meldet ttcut-demux das ausdrücklich — ausgelöst von einer der beiden
Kennzahlen:

- mehr als **5 % fehlende Bilder** (gezählt gegen die Bildzahl, die die
  Zeitstempel-Spanne erwarten lässt), oder
- mehr als **20 Tonlücken pro Minute und Tonspur**.

Die Meldung steht im Demux-Log; wer über das Beispielskript
([[VDR-Demux-Workflow]]) demuxt, bekommt sie am Ende zusätzlich im
Abschlussdialog, mit den gemessenen Werten je Aufnahme.

Der Lauf wird trotzdem zu Ende geführt und erzeugt seine Dateien. Ob eine
Aufnahme noch brauchbar ist, entscheidest du am Ergebnis — das Werkzeug sagt
nur, woran es zweifelt.

### Materialverlust

Davon unabhängig meldet ttcut-demux, **wie viel Sendezeit im Ergebnis fehlt**,
sobald es mehr als eine Sekunde ist:

```
[WARN] Material loss: 135.5 s missing at 1 position(s) - picture jumps there, audio stays in sync
```

Das ist keine Schadensbewertung, sondern eine Tatsache über das Material: an
diesen Stellen sind Bilder nie aufgezeichnet worden, und das Bild springt dort.
Der Ton bleibt synchron — hinter der Lücke sitzt jeder Audio-Frame wieder auf
dem Bild, das sein Zeitstempel nennt. Beide Angaben
können zugleich zutreffen: eine Aufnahme kann Materialverlust haben und
trotzdem als brauchbar durchgehen, oder umgekehrt.

Der Wert steht als `es_lost_ms` in der `.info`-Datei (siehe
[[Info-File-Format]]), die betroffenen Stellen als `es_missing_ranges`.
TTCut-ng zeigt sie als Landezonen an.

Die Tonreparatur meldet währenddessen ihren Fortschritt je Spur. Bei einer
Aufnahme mit tausenden Lücken dauert sie einige Minuten; die Prozentangabe
zeigt, dass sie arbeitet und nicht hängt.

### Anzeige in TTCut-ng

Beim Öffnen des Videos importiert TTCut-ng diese Bereiche automatisch als [[Landezonen]] — siehe dort den Abschnitt „Videoverlust und Bildstörungen" für die genauen Marker-Texte und ihre Bedeutung.

Schäden in den Tondaten erscheinen dabei als eigene Marker „Ton-Datenfehler: X–Y (Dateiname)" — mit dem Dateinamen der betroffenen Tonspur, wie er in der Tonliste steht, statt als Bildfehler. Der Marker ist ein Hinweis zum Reinhören: Er steht für entfernten Müll oder für einen Frame mit falscher Prüfsumme, und ein solcher Frame kann ohne hörbaren Unterschied abspielen.

Dieselben Bereiche stehen zusätzlich direkt im Demux-Log — als Frame-Bereiche mit ungefährem Zeitstempel und je Art in einer eigenen Zeile: `junk removed (418 bytes) at video frame(s) 224910-224910 (~1:14:58)` für Müll, der zwischen zwei Frames entfernt wurde, und `bad checksum, frame(s) left untouched, at video frame(s) 151322-151322 (~1:40:52)` für Frames mit falscher Prüfsumme, die unverändert bleiben. So lassen sich Defekte auch ohne Blick in die `.info`-Datei einordnen.

**Der angeschnittene Frame am Anfang und Ende ist kein Schaden.** Jede Aufnahme beginnt und endet mitten in einem Audio-Frame; dieser Rest ist kein gültiger Frame und wird entfernt, erzeugt aber weder einen „Ton-Datenfehler"-Marker noch einen `audio_N_corrupt_ranges`-Eintrag. Im Log erscheint stattdessen eine Info-Zeile der Form `structure OK (trimmed 520 bytes of partial frame at the recording edges)` — oder, wenn dieselbe Spur auch einen echten Schaden hat, `trimmed 520 bytes of partial frame at the recording edges` —, und die entfernte Menge steht weiterhin in `audio_N_junk_bytes`. Ist am Rand mehr als ein Frame betroffen, war das kein sauberer Schnitt — dann wird wie bei jedem anderen Schaden gewarnt und markiert.

Dasselbe gilt eine Ebene tiefer für das **PES-Paket**: Auch das letzte Paket der Aufnahme ist angeschnitten, worauf ffmpeg mit `PES packet size mismatch` und `Packet corrupt` reagiert. Liegen alle diese Meldungen einer Tonspur in den äußeren zwei Sekunden der Aufnahme, ersetzt eine Info-Zeile sie: `Audio: partial packet at the recording edge (normal, recording cut mid-packet)`. Liegt auch nur eine weiter innen, erscheinen wieder alle Meldungen — von den drei Zeilen, die ffmpeg je Paket ausgibt, trägt nur eine eine Zeitangabe, sie lassen sich also nicht einzeln zuordnen. Meldungen zur **Bildspur** bleiben davon unberührt; die werden weiterhin zu `corrupt_frame_ranges` und damit zu „Bildstörungen"-Markern.

Bei sauberen, unbeschädigten Aufnahmen bleibt es bei dieser einen Info-Zeile — der Toninhalt ist unverändert.

## Untertitel-Export

Mit `--subs` exportiert ttcut-demux die Untertitelspuren der Aufnahme (Standard: aus). Quelle ist der Original-TS — die reparierte Zwischenfassung führt keine Untertitelströme.

- **DVB-Bitmap-Untertitel** → `<Basename>_<lang>.mks` (Matroska, Stream-Copy, verlustfrei) und zusätzlich — wenn `ccextractor` installiert ist — eine per OCR erzeugte, schneidbare Text-SRT `<Basename>_<lang>.srt`. TTCut-ng lädt die SRT automatisch für Vorschau-Overlay und Schnitt.
- **Eingebettete Text-Untertitel (SubRip)** → `<Basename>_<lang>.srt`.

Kennzeichnet der Sender einen DVB-Untertitel für Hörgeschädigte, vermerkt ttcut-demux das in der `.info` (`sub_N_hearing_impaired=1`); TTCut-ng belegt die Spur damit als „Schwerhörig" vor.

Beide Ausgaben liegen auf der Zeitleiste der Elementary Streams (erster Video-PTS = 0) und passen damit direkt zu den demuxten Streams.

### OCR und Glyph-Reparatur

Die OCR läuft über ccextractor mit dem deutschen tesseract-Sprachmodell. Zeichen außerhalb des tesseract-Zeichensatzes — etwa die Note ♪, die die OCR zu `>`, `}` oder `$` verstümmelt — repariert der Helfer `ttcut-ocr-glyphs` deterministisch: Er vergleicht die Randglyphen jeder Untertitelzeile pixelweise mit einer Template-Bibliothek (`/usr/share/ttcut-ng/ocr-glyphs/`). Neue Glyphen lassen sich ohne Code-Änderung mit dem `learn`-Modus des Helfers als PNG-Template ergänzen.

Bei manchen Aufnahmen stürzt ccextractor auf der Untertitelspur ab; dann entstand früher nur die Bitmap-Spur und keine SRT. In diesem Fall kodiert `ttcut-demux` die Untertitelspur einmal mit ffmpeg neu und wiederholt die OCR damit. Im Log steht dazu `OCR failed (ccextractor exit …) - retrying with a re-encoded subtitle stream` und bei Erfolg `OCR via re-encoded stream succeeded`. Aufnahmen, bei denen die OCR direkt durchläuft, nehmen den Umweg nicht.

Die Templates sind sender-spezifisch: Dieselbe Note wird unterschiedlich groß gerendert (etwa 15×24 px gegenüber 16×30 px), und der Größenvergleich verwirft eine fremde Variante. Jede Rendering-Variante braucht deshalb ihren eigenen `learn`-Aufruf.

Welche Zeichen die OCR für ein Glyph rät, hängt ebenfalls vom Sender ab. Satzzeichen (`*`, `"`, `“`, `°`) ersetzt der Helfer immer, sobald das Bild die Note belegt. Buchstaben und Ziffern (`2`, `J`, `F`) sind mehrdeutig — sie können auch bedeuten, dass die OCR die Note übersehen hat und die Zeile wirklich so beginnt. Sie werden nur ersetzt, wenn eine gleichnamige `.txt`-Datei neben dem Template sie auflistet **und** das Zeichen allein steht — in `J Weine nicht` wird das `J` ersetzt, in `Ja, ich komme` bleibt es stehen:

```
/usr/share/ttcut-ng/ocr-glyphs/
  note_thin__♪.png
  note_thin__♪.txt      Inhalt: 2JF
```

Fehlt der Eintrag, bleibt das geratene Zeichen stehen und die Note wird davor eingefügt (`♪ 2 Du bist nicht allein,`) — der Text geht also nie verloren.

### Voraussetzungen: Installation von ccextractor und tesseract

Der Untertitel-Export braucht keine eigene Konfiguration — die Werkzeuge müssen nur installiert sein. ttcut-demux findet sie über den `PATH`; das deutsche tesseract-Sprachmodell nutzt ccextractor automatisch.

| Paket | Zweck | Quelle |
|-------|-------|--------|
| `ccextractor` | OCR der DVB-Bitmap-Untertitel | nicht in Debian main — [deb-multimedia.org](https://www.deb-multimedia.org/) |
| `tesseract-ocr-deu` | deutsches OCR-Sprachmodell | Debian |
| `python3-pil` | Glyph-Reparatur | Debian |

Für ccextractor zuerst das deb-multimedia-Repository einrichten — die aktuellen Schritte (Keyring-Paket installieren, Repo-Eintrag unter `/etc/apt/sources.list.d/` anlegen) beschreibt die [Startseite von deb-multimedia.org](https://www.deb-multimedia.org/). Danach:

```bash
sudo apt install ccextractor tesseract-ocr-deu python3-pil
```

Fehlt eines der Pakete, entfällt nur der jeweilige Schritt (mit Hinweis im Log): ohne ccextractor wird nur die verlustfreie `.mks` geschrieben, ohne PIL entfällt die Glyph-Reparatur. Der übrige Demux läuft unverändert.

## Interne Tools

ttcut-demux nutzt intern weitere Tools, die automatisch mitinstalliert werden:

| Tool | Aufgabe |
|------|---------|
| **ttcut-pts-analyze** | Analysiert die TS-Datei auf Extra-Frames (Bilder mit doppelter PTS) via PTS-Grid-Analyse. Solche Bilder sind entweder legitime Feldpaar-Bilder (MPEG-2 field pictures) oder Folge von TS-Korruption — beides inflationiert die Frame-Anzahl. Die erkannten Positionen werden in der `.info`-Datei gespeichert (`es_doubled_pts_aus`, dazu `es_total_aus` als Prüfwert — siehe [[Info-Datei-Format|Info-File-Format]]); TTCut-ng klassifiziert sie beim Öffnen (siehe [[Landezonen]]) und korrigiert die Audio-Schnittzeiten. Prüft außerdem bei Mehrteil-Aufnahmen jede Dateigrenze (siehe „Technischer Hintergrund"). |
| **ttcut-ac3fix** | Repariert AC3-Header, die Stereo melden, obwohl die Spur 5.1 trägt (`acmod`-Feld). Das Tool zählt dafür Stereo-Header ab 384 kbit/s — das trifft auch gültiges Stereo, deshalb entscheidet ttcut-demux: Nur wenn die Spur nicht fehlerfrei dekodiert, wird repariert, und die reparierte Fassung ersetzt die Spur nur, wenn sie mit weniger Fehlern dekodiert. Alles andere bleibt unverändert. Abschaltbar mit `-A`. |
| **ttcut-audiofix** | Frame-Walk-Sanitizer für MP2/AC3/E-AC3-Audio-ES: entfernt Fremdbytes zwischen gültigen Frames, meldet CRC-defekte Frames (siehe „Defekt-Erkennung und -Reparatur"). |
| **ttcut-ocr-glyphs** | Deterministische Glyph-Reparatur für OCR-Untertitel (siehe „Untertitel-Export"). Läuft nur mit `--subs`. Ein direkter Aufruf mit `--selftest` prüft die Ersetzungsregeln ohne Testmaterial. |

Die Tools werden nicht direkt aufgerufen — ttcut-demux integriert sie automatisch in den Demux-Workflow.

Die Tools gehören zur selben Version wie ttcut-demux: Findet es beim Start ein älteres `ttcut-audiofix` oder `ttcut-pts-analyze`, bricht es mit einer Meldung ab. Wer die Tools von Hand installiert, kopiert sie immer gemeinsam.

## Features

- **Multi-Core**: Paralleles Audio/Video-Demuxing
- **VDR Multi-File**: Automatische Erkennung und Verkettung von VDR-Split-Aufnahmen
- **Filler-NALUs**: Automatisch entfernt bei H.264/H.265 (via ffmpeg `filter_units`)
- **Ton auf dem Bild**: Jeder Audio-Frame wird nach seinem Zeitstempel auf das Bild gelegt; fehlender Ton wird Stille, Ton ohne Bild entfällt. Frame-Kopie statt Re-Encoding — der Wechsel der AC3-Kanalbelegung (Stereo/5.1) bleibt erhalten.
- **Audio-Sanitize**: Frame-Walk-Bereinigung defekter Audio-ES via ttcut-audiofix
- **Untertitel-Export**: optional per `--subs` (verlustfreie `.mks` + OCR-Text-SRT)
- **Duration-Mismatch-Erkennung**: Wird in `.info` dokumentiert
- **VDR-Marks**: Lädt `.marks`-Datei automatisch
- **Bitrate-Autoerkennung**: ffprobe-basiert für Original-Bitrate/Channels

## Installation

`ttcut-demux` ist im Debian-Paket enthalten und wird automatisch nach `/usr/bin/ttcut-demux` installiert:

```bash
sudo dpkg -i ../ttcut-ng_*.deb
```

Mit installierten Debug-Symbolen gilt der Befehl aus [[Installation]], Abschnitt „Debian-Paket“.

Bei Entwicklung ohne Debian-Paket: `cmake --build build` baut die Hilfsprogramme neben ihre Quellen. Dann entweder alle gemeinsam kopieren

```bash
sudo cp tools/ttcut-demux/ttcut-demux \
  tools/ttcut-pts-analyze/ttcut-pts-analyze tools/ttcut-audiofix/ttcut-audiofix \
  tools/ttcut-ac3fix/ttcut-ac3fix /usr/bin/
```

oder ttcut-demux direkt aus dem Quellbaum starten und die Hilfsprogramme über den `PATH` finden lassen:

```bash
PATH="$PWD/tools/ttcut-audiofix:$PWD/tools/ttcut-pts-analyze:$PWD/tools/ttcut-ac3fix:$PATH" \
  tools/ttcut-demux/ttcut-demux Aufnahme.ts
```

## Vergleich mit ProjectX

| Feature | ttcut-demux | ProjectX |
|---------|------------|----------|
| H.264/H.265 | Ja | Nein |
| MPEG-2 | Ja | Ja |
| .info Metadaten | Ja | Nein |
| A/V-Sync-Korrektur | Ja | Teilweise |
| VDR-Marks | Ja | Nein |
| VDR Multi-File | Ja | Nein |
| Multi-Core | Ja | Nein |

## Siehe auch

- [[VDR Demux Workflow]] — Beispielskript für automatisiertes VDR-Demuxing
- [h264bitstream](https://github.com/aizvorski/h264bitstream) — H.264/H.265 Bitstream-Analyse-Tools (optional, für tiefergehende Stream-Analyse)

---
◀ [[Smart Cut]] | [[Home]] | [[VDR Demux Workflow]] ▶

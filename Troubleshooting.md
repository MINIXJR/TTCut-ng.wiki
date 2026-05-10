# Troubleshooting

## Wayland

TTCut-ng benötigt das XCB-Backend unter Wayland-Systemen:

```bash
QT_QPA_PLATFORM=xcb ttcut-ng
```

Ohne diese Umgebungsvariable kann es zu Darstellungsproblemen oder Abstürzen kommen.

## Bekannte Limitierungen

### B-Frame Reorder Leak (Case B)

Bei bestimmten Schnittpunkten (wenn der B-Frame Reorder Delay den Display-Order CutIn über die Stream-Copy-Grenze verschiebt) können bis zu `reorder_delay` Frames (~3-4 Frames / ~120-160ms) vom vorherigen Segment sichtbar sein. Dies betrifft nur Streams ohne IDR-Frames an den Schnittpunkten und ist visuell kaum wahrnehmbar.

### Audio-Boundary-Burst

DVB-Werbe-Audio kann ~28ms vor dem Video-Übergang beginnen. An CutOut-Punkten kann ein einzelner Audio-Frame der Werbung hörbar sein. TTCut-ng zeigt ein Burst-Icon in der Cut-Liste und bietet in der Preview einen "Shift -1 Frame" Button.

### Multi-Frame Audio-Burst

Die Burst-Erkennung prüft die letzten 2 Audio-Frames am CutOut. Bei mehrfachen Burst-Frames muss mehrmals geshiftet werden.

### Video-Wiedergabe-Verzögerung (H.264/H.265)

Beim Abspielen von H.264/H.265 Video über den Play-Button muss TTCut-ng zuerst eine temporäre MKV-Datei erstellen (Video + Audio muxen). Dies verursacht eine kurze Verzögerung. MPEG-2 hat diese Einschränkung nicht.

### Nicht unterstützte Audio-Formate

AAC, EAC3 und DTS werden noch nicht nativ unterstützt. Workaround:

```bash
ffmpeg -i input.eac3 -c:a ac3 -b:a 384k output.ac3
```

## Log-Dateien

TTCut-ng schreibt zwei voneinander unabhängige Log-Streams:

- **Strukturiertes Log** (`infoMsg`/`warningMsg`/`errorMsg` über TTMessageLogger):
  Default `~/.cache/ttcut-ng/logfile.log` (XDG-Cache). Enthält UI-Aktionen,
  Cut-Pipeline-Status, Warnungen/Fehler mit Datei:Zeile-Hinweis.
- **Console-Output** (`qDebug`, `qWarning`):
  Erscheint auf stderr, kann mit `tee` mitgeschnitten werden. Enthält
  z.B. FFmpeg-Decoder-Traces (nur wenn unter Einstellungen → Dateien
  die Option **„FFmpeg decoder information"** aktiviert ist).

Beide gleichzeitig erfassen:

```bash
QT_QPA_PLATFORM=xcb ttcut-ng 2>&1 | tee debug.log
# strukturiertes Log liegt parallel unter ~/.cache/ttcut-ng/logfile.log
```

## Fehlerbehebung

### "Kein Video geladen"

- Stellen Sie sicher, dass eine Elementary Stream-Datei geladen wurde (`.m2v`, `.264`, `.265`)
- Container-Dateien (`.ts`, `.mkv`, `.mp4`) müssen zuerst demuxed werden

### Smart Cut dauert lange

- Die Schnittzeit ist hauptsächlich I/O-gebunden (Stream-Copy von Frame zu Frame)
- Bei einem 93-Minuten-Film (6 GB): ~130 Sekunden ist normal
- Re-Encode nutzt alle CPU-Kerne, aber nur ~0,04% der Frames werden re-encoded

### Stutter an Schnittpunkten

TTCut-ng behandelt mehrere Ursachen automatisch:
- Non-IDR I-Frame Streams: Automatisches Re-Encode mit IDR-Erzeugung
- B-Frame Reorder Crossing: Case A/B Differenzierung
- EOS NAL an jeder Transition für DPB-Flush

Falls dennoch Stutter auftritt:
1. Settings → Dateien: „FFmpeg decoder information" aktivieren
2. Debug-Log mitschneiden: `QT_QPA_PLATFORM=xcb ttcut-ng 2>&1 | tee debug.log`
3. Nach „Case A" / „Case B" im Log suchen
4. `ffmpeg -v warning -i output.mkv -f null -` für Decoder-Warnungen

### Frame-Anzeige stimmt nicht

- Die `.idd` Index-Cache-Datei kann veraltet sein — löschen und Video neu laden
- Bei H.264/H.265: Frame-Threading des Decoders ist deaktiviert (single-threaded) um PTS-Korrektheit zu garantieren

### A/V Desync bei defekten MPEG-2 Aufnahmen

Defekte DVB-Aufnahmen können Extra-Frames enthalten (Frames mit anomaler PTS). Diese verursachen A/V-Desync, weil die Video-Frame-Anzahl nicht der realen Zeitdauer entspricht.

**Lösung:** `ttcut-demux` mit der Option `-e` verwenden — erkennt Extra-Frames automatisch per PTS-Analyse und speichert sie in der `.info`-Datei. TTCut-ng liest die Extra-Frame-Liste und korrigiert die Audio-Schnittzeiten automatisch.

Falls der A/V-Sync trotzdem nicht stimmt:
1. Prüfen ob die `.info`-Datei `es_extra_frames=...` enthält
2. `ttcut-quality-check` mit `--info` ausführen — A/V Sync sollte ≤ 50ms sein
3. Der Defect Regions Test zeigt welche Extra-Frames im Schnitt enthalten sind

### Quality-Check: Visual WARN bei defekten Streams

Bei defekten MPEG-2 Streams zeigt `ttcut-quality-check` den Visual-Test als WARN (übersprungen). Ursache: die Extra-Frames verursachen eine Frame-Zählung-Divergenz zwischen mkvmerge (Referenz-MKV) und TTCut-ng. Der visuelle Vergleich ist in diesem Fall nicht zuverlässig möglich. Alle anderen Tests (A/V Sync, PTS, Duration, Waveform) funktionieren korrekt.

### PAFF Smart Cut: Kurzfristiges Artefakt am Schnittpunkt (1080i50)

Bei H.264 PAFF-Quellen (1080i50, z.B. kabel eins, ProSieben) können 2-3 Frames (~80-120ms) am Re-Encode→Stream-Copy Übergang leichte visuelle Artefakte zeigen. Danach ist der Stream bit-identisch mit dem Original.

**Ursache:** x264 produziert MBAFF-Ausgabe (frame-basiertes Interlacing), die Quell-Streams sind aber PAFF (field-basiertes Interlacing). Am Übergang hat der Decoder MBAFF-Referenzen im DPB, die PAFF-B-Frames erwarten aber PAFF-Referenzen. Nach 3 Frames hat der DPB die MBAFF-Frames verdrängt und alles ist korrekt.

**Betroffene Übergänge:** Nur Re-Encode→Stream-Copy Grenzen (nach Werbung). Das erste Segment (Filmanfang) und reine Stream-Copy Bereiche sind nicht betroffen.

**Workaround:** Keiner möglich — x264 unterstützt kein PAFF. Ein PAFF-fähiger Encoder existiert nicht als Open-Source-Library.

---
◀ [[ttcut-quality-check]] | [[Home]] | [[Changelog]] ▶

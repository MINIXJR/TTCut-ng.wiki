# Troubleshooting

## Wayland

TTCut-ng läuft nativ unter Wayland — die Wiedergabe nutzt ein in-process
libmpv-Render-Backend (OpenGL), kein eingebettetes mpv-Fremdfenster. Die
Umgebungsvariable `QT_QPA_PLATFORM=xcb` ist nicht erforderlich.

Sollte es auf einem bestimmten System dennoch zu Darstellungsproblemen kommen,
lässt sich als Notlösung weiterhin das XCB-Backend erzwingen:

```bash
QT_QPA_PLATFORM=xcb ttcut-ng
```

### Absturz beim Schließen eines Meldungsfensters (KDE Plasma)

Mit plasma-integration 6.7.4 stürzt TTCut-ng — wie andere Qt-Programme —
beim Schließen eines Meldungsfensters ab, sobald vorher ein Dateidialog offen
war. Das betrifft auch die Rückfrage „Änderungen vor dem Schließen
speichern?“: der Absturz kommt, **bevor** gespeichert ist. Ursache ist
KDE-Bug [523039](https://bugs.kde.org/show_bug.cgi?id=523039), behoben in
plasma-integration 6.7.5. Bis dahin: vor dem Beenden mit **Strg+S**
speichern.

### Standbild bleibt stehen (KWin, fraktionale Skalierung)

Unter KWin mit einer fraktionalen Bildschirmskalierung (150 %, 175 %) frischt
der Compositor ab einer bestimmten Fenstergröße große gezeichnete Flächen nicht
mehr auf: Das Standbild zeigt weiter das vorherige Bild, während Bildnummer und
Zeitcode weiterlaufen. Kleine Flächen kommen normal an, und Dialoge über dem
betroffenen Bereich scheinen zu zittern. Das sieht aus wie eine eingefrorene
Oberfläche, ist aber ein Fehler der Fensterverwaltung, nicht der Anwendung.

**Schnelltest:** Die Fenstervorschau beim Umschalten mit Alt-Tab zeigt das
**richtige** Bild, während der Bildschirm das alte zeigt. Der Bildspeicher
stimmt also — nur seine Darstellung nicht.

**Ab welcher Größe?** Bei Skalierung 150 % wurde die Grenze ausgemessen (jeder
Punkt mehrfach bestätigt): Bei einer Fensterbreite von **1774** bleibt das Bild
in jeder getesteten Höhe sauber; bei **1819** tritt der Fehler ab einer Höhe von
1128 auf, darunter nicht. Es hängt also an **beiden** Kantenlängen — weder die
Breite allein noch die Fläche allein erklärt es. Wichtig: Maximieren ist nicht
die Bedingung, ein ausreichend großes *nicht* maximiertes Fenster zeigt den
Fehler ebenso.

**Auswege:**

- das Fenster schmaler als etwa 1800 Punkte halten (bei 150 % Skalierung); die
  Höhe darf dabei voll ausgenutzt werden
- ganzzahlige Skalierung verwenden (100 %, 200 %)
- oder das XCB-Backend erzwingen: `QT_QPA_PLATFORM=xcb ttcut-ng`

Tritt es erneut auf, lohnt zuerst ein Blick auf eine neuere KWin-Version
(`apt policy kwin-wayland`).

## Bekannte Limitierungen

### Schnittpunkt-Artefakte bei Aufnahmen ohne IDR-Frames (H.264/H.265)

Streams ohne IDR-Frames (etwa Das Erste HD und ONE HD, 720p50 — dort fand sich
in den geprüften Aufnahmen kein einziger IDR) sind am Übergang vom neu
kodierten Schnittanfang zur Stream-Kopie heikel: Der erste kopierte Keyframe
verweist auf Material vor der Schnittstelle. TTCut-ng bereitet die Naht
deshalb auf — bei H.264 so, dass die Referenzen aufgehen, bei H.265 so, dass
das Bildfenster nach der Naht erhalten bleibt (siehe
[[Smart Cut|Smart-Cut]], Abschnitt „Segment-Transitionen").

Zwei Randfälle bleiben:

- **H.265:** Lässt sich die Quelle nicht zur Deckung bringen, fällt TTCut-ng
  auf das einfache Nahtverfahren zurück und meldet die betroffene Naht im
  Schnitt-Fortschritt. Dort — und nur dort — bleibt ein kurzes Standbild von
  ~100–200 ms.
- **H.264:** Auf Material mit regelmäßigen Referenz-Umschaltungen kann pro
  Naht eine `mmco: unref short failure`-Zeile im Decoder-Log stehen. Sie ist
  harmlos: die Referenzkette setzt an dieser Stelle neu auf, das Bild ändert
  sich dadurch nicht.

### Audio-Boundary-Burst

DVB-Werbe-Audio kann ~28ms vor dem Video-Übergang beginnen. An CutOut-Punkten kann ein einzelner Audio-Frame der Werbung hörbar sein. TTCut-ng zeigt ein Burst-Icon in der Cut-Liste und bietet in der Preview den Knopf **„1 Frame"**: Er legt den Cut-Out ein Bild früher beziehungsweise den Cut-In ein Bild später.

### Grenzen der Burst-Erkennung

Die Burst-Erkennung ist ein **Hinweis, kein Urteil**. Sie meldet zuverlässig, wofür sie gebaut wurde: einen lauten Werbe-Burst, der die Schnittgrenze erreicht, während das Programm leise ist. Außerhalb dieses Falls ist ihre Auflösung begrenzt. **Eine fehlende Warnung bedeutet nicht, dass der Schnitt sauber ist** — prüfe im Zweifel die Vorschau mit den Ohren.

- **Zeitliche Auflösung: ein Audioframe (32 ms bei AC3).** Ein sehr kurzer Knacks von wenigen Millisekunden geht im Mittelwert unter und wird nicht erkannt.
- **Geprüft wird nur der äußerste Rand** (etwa 64 ms) des 200 ms langen Analysefensters: am Cut-Out die letzten beiden Audioframes, am Cut-In die ersten beiden. Ein lautes Fragment weiter innen wird nicht gemeldet — und es hebt zusätzlich den Vergleichspegel an, wodurch die Erkennung am Rand sogar *unempfindlicher* wird.
- **Ein kurzer Knacks und ein dauerhafter Pegelsprung werden nicht unterschieden.** Beide lösen dieselbe Warnung aus.
- **Sehr leise Bursts werden verworfen.** Unterhalb von −40 dB gilt ein Fragment als praktisch unhörbar, gleich wie stark es aus seiner Umgebung heraussticht. Reale Werbe-Bursts liegen teils nur knapp über dieser Grenze.

Ein Burst, der sich über mehrere Frames erstreckt, erfordert weiterhin mehrfaches Schieben in der Vorschau — der Korrektur-Button bewegt den Schnitt um jeweils einen Videoframe.

### Navigation auf UHD-Material wirkt zäh

Auf 4K/UHD-HEVC dauert das Dekodieren eines **genauen** Bilds gut eine
Sekunde — die ehrliche Dekodierzeit einer Bildergruppe in 4K, kein Hänger.
Beim Ziehen und Festhalten des Schiebers folgt die Vorschau in
Keyframe-Schritten, etwa fünf Bilder pro Sekunde. Für flüssige Klicks und
ein flüssiges Mausrad *Einstellungen → Navigation → Schieber und Mausrad nur
zu I-Frames springen* einschalten: dann kommt jedes Bild nach etwa 0,2 s.

### Video-Wiedergabe-Verzögerung (H.264/H.265)

Beim erstmaligen Abspielen eines H.264/H.265-Videos über den Play-Button muss TTCut-ng zuerst eine temporäre MKV-Datei erstellen (Video + Audio muxen). Dies verursacht eine kurze Verzögerung. Die MKV wird zwischengespeichert: erneutes Abspielen derselben Datei startet sofort, ohne neue Verzögerung. MPEG-2 hat diese Einschränkung nicht.

### Standbild-Versatz beim Stoppen (H.264/H.265/MPEG-2)

Beim Stoppen der Wiedergabe kann das angezeigte Standbild um wenige Frames (~5 Frames / ~200 ms) gegenüber dem zuletzt sichtbaren Bild abweichen. Ursache ist eine feste Puffer-Tiefe des in-process libmpv-Render-Backends, das die native Wayland-Wiedergabe ermöglicht: Die mpv-Wiedergabe-Uhr läuft dem tatsächlich angezeigten Bild um diesen Puffer voraus. Die Wiedergabe selbst ist flüssig, und die Schnitt-Position ist davon nicht betroffen — nur das eingefrorene Standbild. Die verbleibenden Frames sind technisch bedingt und ohne einen eigenen Render-Thread nicht zu beseitigen.

### Nicht unterstützte Audio-Formate

AAC, EAC3 und DTS werden noch nicht nativ unterstützt. Workaround:

```bash
ffmpeg -i input.eac3 -c:a ac3 -b:a 384k output.ac3
```

## Log-Dateien

Alle Meldungen landen in **einer** Logdatei, Standard
`~/.cache/ttcut-ng/logfile.log` (XDG-Cache, Pfad unter Einstellungen → Pfade).
Jede Zeile nennt Art, Uhrzeit und Quelldatei:Zeile, z.B.
`[warning][14:05:12][ttcurrentframe:588] …`. Meldungen von Qt selbst tragen
`[qt]`, Meldungen von libav `[libav]`.

- **Arten**: `info`, `warning`, `error`, `fatal`, `debug`. Fehler von libav
  stehen immer im Log; alles darunter nur mit **„libav-Decoder/Muxer-Informationen"** unter Einstellungen →
  Logging.
- **Konsole**: `error`- und `fatal`-Zeilen gehen zusätzlich auf stderr, mit
  **„Ausgabe auf Konsole"** alle Zeilen.
- **Frühere Sitzungen**: Jeder Start schiebt die Datei weiter —
  `logfile.log.1` (letzte Sitzung), `logfile.log.2.gz` … `logfile.log.10.gz`.
  Ist **„Logfile erstellen"** aus, bleibt die Datei ganz unberührt.

Konsole und Logdatei gleichzeitig erfassen:

```bash
ttcut-ng 2>&1 | tee debug.log
# die Logdatei liegt parallel unter ~/.cache/ttcut-ng/logfile.log
```

## Fehlerbehebung

### "Kein Video geladen"

- Stellen Sie sicher, dass eine Elementary Stream-Datei geladen wurde (`.m2v`, `.264`, `.265`)
- Container-Dateien (`.ts`, `.mkv`, `.mp4`) müssen zuerst demuxed werden

### "Videodateien, die zusammen geschnitten werden sollen, müssen …"

Diese Meldung erscheint, wenn ein Projekt mehrere Videos enthält und Sie einen
Schnittbereich anlegen. Alle Videos eines Projekts landen in **einer**
Ausgabedatei, deshalb müssen sie zusammenpassen. Geprüft wird beim Anlegen
jedes Schnitts:

- gleicher Codec (MPEG-2, H.264 oder H.265 — nicht gemischt),
- gleiche Bildrate,
- gleiche Anzahl Tonspuren, jeweils mit gleicher Bitrate, Abtastrate und
  Version,
- bei MPEG-2 zusätzlich gleiches Seitenverhältnis und gleiche Bildgröße.

Der Schnitt wird dann nicht angelegt. Abhilfe: die Aufnahmen einzeln
schneiden, oder die abweichende Aufnahme vorher auf dasselbe Format bringen.

### Smart Cut dauert lange

- Die Schnittzeit ist hauptsächlich I/O-gebunden (Stream-Copy von Frame zu Frame)
- Bei einem 93-Minuten-Film (6 GB): ~130 Sekunden ist normal
- Re-Encode nutzt alle CPU-Kerne, aber nur ~0,04% der Frames werden re-encoded

### Stutter an Schnittpunkten

TTCut-ng behandelt mehrere Ursachen automatisch:
- Non-IDR I-Frame Streams: Automatisches Re-Encode mit IDR-Erzeugung
- B-Frame-Reorder über die Kopiergrenze: Neu-Kodieren bis zum nächsten Keyframe
- EOS NAL an jeder Transition für DPB-Flush

Falls dennoch Stutter auftritt:
1. Einstellungen → Logging: „Erweiterte Meldungen" und „Smart-Cut-Engine-Informationen" aktivieren
2. Debug-Log mitschneiden: `ttcut-ng 2>&1 | tee debug.log`
3. Im Log nach „Smart Cut: Re-encode" suchen — die Zeile nennt je Schnitt den neu kodierten Bereich und das Bild, ab dem kopiert wird
4. `ffmpeg -v warning -i output.mkv -f null -` für Decoder-Warnungen

### Frame-Anzeige stimmt nicht

- Bei H.264/H.265: Frame-Threading des Decoders ist deaktiviert (single-threaded) um PTS-Korrektheit zu garantieren

### A/V Desync bei defekten MPEG-2 Aufnahmen

DVB-Aufnahmen können Extra-Frames enthalten (Bilder mit doppelter PTS) — legitime Feldpaar-Bilder oder TS-Korruption. In beiden Fällen entspricht die Video-Frame-Anzahl nicht der realen Zeitdauer, was ohne Korrektur A/V-Desync verursacht.

**Lösung:** `ttcut-demux` verwenden — erkennt Extra-Frames automatisch per PTS-Analyse und speichert sie in der `.info`-Datei. TTCut-ng klassifiziert die Positionen beim Öffnen (bestätigte Feldpaare: stiller Import als „Feldpaare:"; unbestätigte: „Defekt:"-Warnung) und korrigiert die Audio-Schnittzeiten automatisch.

Falls der A/V-Sync trotzdem nicht stimmt:
1. Prüfen ob die `.info`-Datei `es_doubled_pts_aus=...` enthält. Ältere Demux-Ergebnisse haben stattdessen `es_extra_frames` — dieses Feld liest TTCut-ng nicht mehr (seine Zählung passte bei PAFF nicht); solche Aufnahmen neu demuxen
2. `ttcut-quality-check` mit `--info` ausführen — A/V Sync sollte ≤ 50ms sein
3. Der Defect Regions Test zeigt welche Extra-Frames im Schnitt enthalten sind

### Warnung „Stream Integrity Warning" beim Öffnen

Meldet TTCut-ng beim Öffnen eine Anzahl Dekodierungsfehler mit einer Liste
betroffener Regionen, stammt diese Angabe aus der `.info`-Datei einer
**älteren** `ttcut-demux`-Version — aktuelle Fassungen schreiben das
zugehörige Feld nicht mehr, der Hinweis erscheint also nur bei alten
Demux-Ergebnissen.

Der empfohlene Weg ist, die Aufnahme mit dem aktuellen `ttcut-demux` neu zu
demuxen: es erkennt Lücken aus TS-Korruption und Signalverlust und repariert
sie zeitachsen-treu (siehe [[ttcut-demux]]). Über **Als Landezonen
übernehmen** lassen sich die gemeldeten Stellen alternativ direkt in die
[[Landezonen]] importieren, um sie beim Schneiden gezielt anzusteuern.

![Warnung zur Stream-Integrität](images/ttcutng-integrity-warning.png)

### Quality-Check: Visual WARN bei defekten Streams

Bei defekten MPEG-2 Streams zeigt `ttcut-quality-check` den Visual-Test als WARN (übersprungen). Ursache: die Extra-Frames verursachen eine Frame-Zählung-Divergenz zwischen mkvmerge (Referenz-MKV) und TTCut-ng. Der visuelle Vergleich ist in diesem Fall nicht zuverlässig möglich. Alle anderen Tests (A/V Sync, PTS, Duration, Waveform) funktionieren korrekt.

### PAFF Smart Cut: Artefakte nach der Naht (1080i)

Bei H.264-PAFF-Quellen (1080i, Halbbilder als getrennte Bilder kodiert) weichen nach einem Übergang Re-Encode → Stream-Copy auch **kopierte** Bilder vom Original ab, obwohl die Kopie an einem IDR-Bild beginnt. Gemessen am künstlichen PAFF-Testvideo (Schnitt bei Frame 310 und 690, Stand v0.88.1):

- rund 45 Bilder (etwa 1,8 Sekunden) nach der Naht weichen ab, sichtbar als Zeilen- und Blockfehler;
- die ersten vier Bilder jeder Bildgruppe sind fehlerfrei, ab dem Ende des Bereichs ist der Stream wieder bitgleich mit dem Original;
- MBAFF- und progressives H.264-Material sind in derselben Messung nicht betroffen.

**Betroffene Übergänge:** Nur Re-Encode → Stream-Copy (der Übergang hinter einem neu kodierten Schnittanfang). Reine Stream-Copy-Bereiche sind nicht betroffen.

**Stand:** Die Ursache ist noch nicht geklärt. Echte DVB-PAFF-Aufnahmen sind auf diesen Fehler noch nicht nachgemessen.

## Sicherheitslücken melden

Eine Sicherheitslücke bitte nicht als öffentliches Issue melden, sondern über das [private Meldeformular](https://github.com/MINIXJR/TTCut-ng/security/advisories/new) auf GitHub. Was die Meldung enthalten soll und welche Versionen Sicherheitskorrekturen bekommen, steht in der [SECURITY.md](https://github.com/MINIXJR/TTCut-ng/blob/master/SECURITY.md).

---
◀ [[ttcut-quality-check]] | [[Home]] | [[Changelog]] ▶

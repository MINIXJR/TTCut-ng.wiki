# Landezonen (Stream Point Detection)

Die Landezonen-Funktion analysiert Audio- und Videostreams automatisch und erkennt Punkte, an denen typischerweise Schnitte gesetzt werden — zum Beispiel Schwarzbilder zwischen Sendung und Werbung.

| Erkannte Landezonen | Einstellungen |
|:---:|:---:|
| ![Landezonen](images/ttcutng-landezonen.png) | ![Einstellungen](images/ttcutng-settings-streampoints.png) |

## Erkannte Typen

| Typ | Beschreibung | Stream |
|-----|-------------|--------|
| Schwarzbild | Vollständig schwarze Frames | Video |
| Stille | Abschnitte unter dem Schwellwert | Audio |
| Audioformatwechsel | AC3-Kanalzahl-Wechsel, etwa Stereo ↔ 5.1 | Audio |
| Szenenwechsel | Histogramm-basierte Erkennung | Video |
| Seitenverhältnis | 4:3 ↔ 16:9 Wechsel (nur MPEG-2) | Video |
| Pillarbox | 4:3 Inhalt in 16:9 Container (schwarze Balken links/rechts, alle Codecs) | Video |
| Defekte Frames | Extra-Frames aus PTS-Analyse | Video |
| Videoverlust / Signalverlust | Bildlücken durch TS-Korruption oder Signalausfall (ttcut-demux-Reparatur) | Video/Audio |
| Bildstörungen | Erhaltene, aber als beschädigt erkannte Bildbereiche (ttcut-demux-Reparatur) | Video |
| Tonanomalie | Kurze Störung im AC3-Ton, zwei Suchen: ein Center-Störimpuls zusammen mit einem LFE-Impuls in einer sonst digital stillen LFE-Spur, oder der Ton aller Kanäle bricht schlagartig ab („Ton bricht ab", wenn er wegbleibt; „Loch im Ton", wenn er gleich wieder da ist). Ein Hinweis zum Anhören, kein Urteil (nur erste AC3-Spur, nur 48 kHz) | Audio |
| Ton-Datenfehler | Schäden in den Tondaten, von `ttcut-audiofix` beim Demux gemeldet: entfernter Müll zwischen zwei Frames oder ein Frame mit falscher Prüfsumme. Ein Hinweis zum Reinhören, kein Urteil — ein Frame mit falscher Prüfsumme kann ohne hörbaren Unterschied abspielen | Audio |

> **Zur Begriffslage:** „Tonanomalie" bezeichnet durchgehend die Funde des Tonanomalie-Scans im AC3-Ton — die Einstellung im Dialog, den Scan und den daraus erzeugten Marker. Davon zu unterscheiden sind die unabhängigen **„Ton-Datenfehler"**-Marker aus `ttcut-audiofix` (Schäden in den Daten der Tonspur, nicht Störungen im Ton selbst) — beide Marker können nebeneinander auf demselben Stream erscheinen.

## Verwendung

1. Video und Audio laden
2. Über das Symbol neben der Überschrift **Landezonen** die Einstellungen öffnen
   und die gewünschten Erkennungstypen aktivieren (Haken setzen) — sie stehen im
   Einstellungsdialog unter **Landezonen**
3. **Analyse starten** klicken
4. Erkannte Punkte erscheinen in der Liste
5. Doppelklick auf einen Eintrag springt zum entsprechenden Frame
6. Rechtsklick auf einen Eintrag → **Als Schnittanfang setzen** / **Als Schnittende setzen** springt zum Frame und setzt dort Cut-In bzw. Cut-Out (siehe [In die Schnittliste übernehmen](#in-die-schnittliste-übernehmen))

## Manuelle Marker

Neben den automatisch erkannten Punkten lassen sich eigene Markierungen von Hand
setzen. Der **Marker setzen**-Button im Hauptfenster legt an der aktuell
angezeigten Frame-Position einen manuellen Marker an, der als **„Marker
(manuell)"** in derselben Landezonen-Liste erscheint.

Das ist nützlich für Stellen, die die automatische Erkennung nicht findet (z.B.
ein Werbeübergang ohne Schwarzbild). Manuelle Marker werden wie erkannte Punkte
behandelt — Doppelklick springt zum Frame, das Kontextmenü setzt dort Cut-In
oder Cut-Out. Manuelle Marker werden auch in der Projektdatei
gespeichert.

## Einstellungen

- **Stille — Schwellwert (dB):** Lautstärke unter der als Stille gilt (Standard: -75 dB)
- **Stille — Mindestdauer (s):** Minimale Dauer einer Stille-Passage (Standard: 0,3 s)
- **Schwarzbild:** Erkennung von vollständig schwarzen Frames
- **Audioformatwechsel:** Erkennung von Änderungen der AC3-Kanalzahl (z.B. Stereo → 5.1 bei Werbeübergängen). Ausgelöst wird ein Punkt, wenn sich die tatsächliche Kanalzahl ändert — nicht bei jedem acmod-Feldwechsel.
- **Szenenwechsel:** Histogramm-Vergleich aufeinanderfolgender Frames (siehe [Szenenwechsel-Erkennung](#szenenwechsel-erkennung))
- **Seitenverhältnis:** Erkennung von Aspect Ratio Änderungen in MPEG-2 Sequence Headers
- **Pillarbox-Erkennung:** Erkennung von 4:3-Inhalt in 16:9-Containern anhand der schwarzen Balken. Arbeitet auf dem Bild und damit bei MPEG-2, H.264 und H.265 — unabhängig von der Seitenverhältnis-Erkennung, die nur MPEG-2-Sequenzköpfe auswertet. Beide lassen sich getrennt ein- und ausschalten.
- **Pillarbox — Schwellwert (Luminanz):** Luminanz-Wert unter dem ein Pixel als schwarz gilt (Standard: 20). Höhere Werte erkennen mehr, riskieren aber Fehltreffer in dunklen Szenen.
- **Pillarbox — Stichprobenabstand (s):** Abstand zwischen zwei untersuchten Bildern (Standard: 1,0 s). Kleinere Werte verlängern den Suchlauf; die gemeldete Position ist in beiden Fällen bildgenau, weil der gefundene Wechsel anschließend nachgeschärft wird.

Ein Wechsel wird erst gemeldet, wenn der neue Zustand rund zehn Sekunden anhält — ein kurzer Einschub im anderen Format löst also keinen Punkt aus. Bilder, die keine Aussage zulassen (Schwarzbild, ungewöhnlich breite Balken durch dunklen Bildinhalt am Rand, Dekodierfehler), werden übersprungen statt als „kein Pillarbox" gewertet; eine dunkle Nachtszene beendet einen laufenden Abschnitt daher nicht.

- **Tonanomalie (AC3 5.1):** Schaltet den Tonanomalie-Scan der ersten AC3-Spur ein. Er führt zwei Suchen aus. Die erste findet kurze Center-Störimpulse, die zusammen mit einem LFE-Impuls in einer sonst digital stillen LFE-Spur auftreten; Stellen über etwa einer halben Sekunde meldet sie nicht (gemessen waren das tiefe Töne, eine Explosion und ein Schuss, keine Störungen). Die zweite findet Stellen, an denen der Ton aller Kanäle schlagartig abbricht: einen Knacks an einem harten Schnitt (Marker „Ton bricht ab") oder ein kurzes, tiefes Loch (Marker „Loch im Ton"). Beide erzeugen „Tonanomalie"-Marker; ein Marker ist ein Hinweis, wo sich das Anhören lohnt, kein Urteil. Standard: an. Arbeitet nur mit 48 kHz AC3-Material; MP2-Spuren und weitere AC3-Spuren werden nicht untersucht. Ausschalten stoppt auch den automatischen Lauf nach dem Laden (siehe unten).
- **LFE-Schwellwert (dB):** Lautstärke, ab der ein AC3-Frame als „LFE aktiv" gilt (Standard: -55 dB). Höhere Werte melden weniger.
- **Center-Kontrastfaktor:** Wie deutlich der Center-Kanal-Sprung den lokalen Median überschreiten muss, um als Fund bestätigt zu werden (Standard: 4,0). Niedrigere Werte melden mehr.
- **LFE-Stilleanteil (%):** Vorbedingung — mindestens dieser Anteil der 5.1-Frames muss eine stille LFE-Spur haben, sonst gilt die Spur als ungeeignet und es wird nichts gemeldet (Standard: 99 %).
- **LFE-Mindestspitze (dB):** Ein Fund muss mindestens diese LFE-Spitzenlautstärke erreichen — verhindert, dass unhörbare Reste gemeldet werden (Standard: -22 dB).
- Die vier Werte darüber gelten nur für die Suche nach Center+LFE-Störimpulsen. Die Suche nach Tonabbrüchen hat feste Schwellen und keine Einstellungen: ein Abfall um mindestens 30 dB, der anhält („Ton bricht ab"), oder ein Loch (der Ton ist nach höchstens 32 ms wieder da) von mindestens 45 dB („Loch im Ton"). Sie läuft auch auf Stereo-Abschnitten der AC3-Spur und unabhängig vom LFE-Stilleanteil.
- **Auf Standard zurücksetzen:** Setzt nur die fünf Tonanomalie-Werte auf ihre Werkseinstellung zurück, nicht die übrigen Landezonen-Einstellungen. Wirksam erst nach **Speichern**.

Der Tonanomalie-Scan läuft, sofern aktiviert, automatisch im Hintergrund direkt nach dem Laden von Video und Audio — kein manueller Start nötig. Er lässt sich wie jede Landezonen-Analyse jederzeit abbrechen und wird beim Laden eines Projekts übersprungen, das bereits Tonanomalie-Marker trägt (kein doppelter Satz beim Wiederöffnen).

## Szenenwechsel-Erkennung

Die Szenenwechsel-Erkennung basiert auf dem Vergleich von Frame-Histogrammen:

1. Für jeden dekodierten Frame wird ein Helligkeits-Histogramm berechnet
2. Das Histogramm wird mit dem des vorherigen Frames verglichen
3. Überschreitet die Differenz einen Schwellwert, wird ein Szenenwechsel erkannt

Dies funktioniert für **alle unterstützten Codecs** (MPEG-2, H.264, H.265) und erkennt:
- Harte Schnitte (Bild wechselt abrupt)
- Überblendungen mit starkem Helligkeitswechsel (z.B. Schwarzblende)

**Typischer Einsatz:** Werbeblöcke beginnen und enden häufig mit einem harten Szenenwechsel. In Kombination mit Schwarzbild- und Audio-Erkennung lassen sich die Grenzen eines Werbeblocks schnell finden.

Die erkannten Szenenwechsel erscheinen in der Landezonen-Liste und können über die Navigationsbuttons im Navigationswidget direkt angesprungen werden.

## Defekte Frames (Extra-Frames)

`ttcut-demux` erkennt Bilder mit doppelter PTS per PTS-Analyse. Diese werden in der `.info`-Datei gespeichert und beim Öffnen des Videos als Landezonen importiert. Doppelte PTS haben zwei mögliche Ursachen: legitime Feldpaar-Bilder (MPEG-2 field-picture-Encoding) oder TS-Korruption.

- **Erkennung:** Frames mit halbem PTS-Abstand (off-grid im PTS-Raster) werden als Extra-Frames identifiziert
- **Klassifikation:** Beim Öffnen gleicht TTCut-ng die Positionen mit dem eigenen MPEG-2-Parser ab. Vom Parser bestätigte Feldpaare werden still importiert und als „Feldpaare:" beschriftet; nur unbestätigte Positionen (mögliche TS-Korruption) erscheinen als „Defekt:" mit Warndialog
- **Gruppierung:** Einzelne Extra-Frames werden zu Regionen zusammengefasst (Einstellungen: Gruppierung und Vorlauf, siehe unten)
- **Audio-Korrektur:** TTCut-ng korrigiert die Audio-Schnittzeiten automatisch (`(frame - extras_vor_frame) / fps`). Die Extra-Frames selbst bleiben im Video enthalten — korrigiert wird nur die Zeitrechnung für den Audio-Schnitt

### Einstellungen (Defekte Frames)

| Einstellung | Beschreibung | Standard |
|-------------|-------------|----------|
| Gruppierung (Sekunden) | Max. Abstand zwischen Extra-Frames für eine Region | 5 |
| Vorlauf (Sekunden) | Zeitliche Verschiebung des Regionsstarts nach vorn | 2 |

## Videoverlust und Bildstörungen (Demux-Defektreparatur)

`ttcut-demux` erkennt und repariert beim Demux Löcher aus TS-Paket-Korruption oder VDR-Signalverlust (siehe [[ttcut-demux]], Abschnitt „Defekt-Erkennung und -Reparatur"). Die gefundenen Bereiche werden beim Öffnen des Videos automatisch als Landezonen importiert:

- **„Videoverlust: X–Y (T s) — Audio angepasst"**: An dieser Stelle fehlen Videobilder; die Audiospur wurde bereits passend gekürzt, damit Bild und Ton synchron bleiben.
- **„Signalverlust-Ende (≈T s fehlen)"**: Zusätzlicher Marker am Ende einer größeren Lücke (über 2 Sekunden), damit auch das Ende eines längeren Signalausfalls als eigener Punkt sichtbar ist.
- **„Bildstörungen: X–Y"**: Bildbereich ist vorhanden, wurde aber beim Demux als beschädigt erkannt (z.B. sichtbare Blockartefakte).

Diese Marker sind reine Information — sie helfen, beschädigte Stellen beim Sichten schnell zu finden.

## In die Schnittliste übernehmen

Landezonen erzeugen **keine** Schnitte von selbst — welche Fundstelle eine Werbegrenze ist, entscheidet der Nutzer:

- Ein Schwarzbild oder Audioformatwechsel markiert typischerweise den **Anfang** einer Werbepause, ein späterer Punkt ihr **Ende**
- Rechtsklick auf einen Eintrag → **Als Schnittanfang setzen** oder **Als Schnittende setzen**: TTCut-ng springt zum Frame und setzt dort Cut-In bzw. Cut-Out, genau wie die gleichnamigen Knöpfe im Hauptfenster
- Automatisch in die Schnittliste gelangen nur die Schnittmarken einer VDR-Aufnahme: `ttcut-demux` übernimmt die `marks`-Datei in die `.info`, TTCut-ng legt daraus beim Öffnen Schnitte an (siehe [[VDR-Demux-Workflow]])

## Alle löschen

Über den Button **Alle löschen** oder das Kontextmenü (Rechtsklick) können alle erkannten Landezonen entfernt werden.

## Projektpersistenz

Erkannte Landezonen werden in der Projektdatei (`.ttcut`-Datei) gespeichert und beim nächsten Öffnen des Projekts wiederhergestellt. Eine erneute Analyse ist nicht nötig.

## Navigation

Im Navigationswidget stehen zusätzliche Buttons zur Verfügung:

| Button | Funktion |
|--------|----------|
| ◀ ◧ | Vorheriges Schwarzbild suchen |
| ◧ ▶ | Nächstes Schwarzbild suchen |

Diese durchsuchen den Stream ab der aktuellen Position.

---
◀ [[Quickstart]] | [[Home]] | [[Tonanomalie-Reparatur]] ▶

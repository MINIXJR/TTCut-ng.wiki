# Einstellungen

Der Einstellungsdialog wird über **Ansicht → Einstellungen** geöffnet. Eine Seitenleiste links wählt eine von acht Kategorien; die zuletzt geöffnete Kategorie wird beim nächsten Öffnen wiederhergestellt.

Jede Kategorie besitzt einen **Auf Standard zurücksetzen**-Knopf, der ausschließlich die Werte der aktuellen Kategorie auf die Vorgaben zurücksetzt.

Unten im Dialog liegen **Speichern** und **Abbrechen**. **Speichern** übernimmt alle Änderungen sofort — einen getrennten Übernehmen-Schritt gibt es nicht — und schließt den Dialog; **Abbrechen** (ebenso die Esc-Taste) verwirft sie. Die Eingabetaste (Enter) speichert bewusst **nicht**, damit ein Enter beim Bearbeiten eines Feldes nicht versehentlich den ganzen Dialog beendet; zum Speichern den **Speichern**-Knopf anklicken.

## Navigation

![Einstellungen — Navigation](images/ttcutng-settings-navigation.png)

**Schrittweiten (Frames)** — wie viele Frames die jeweilige Eingabe vor- bzw. zurückspringt:

- **Pfeiltasten**, **Slider-Klick**, **Bild auf/ab**, **Alt-Taste**, **Strg-Taste**, **Mausrad**

**Zeitsprung** — zwei Einstellungen für den Keyframe-Thumbnail-Browser:

- *Intervall (Sekunden)* — Abstand der angezeigten Keyframes (`0` = alle Keyframes anzeigen)
- *Vorschaubild-Höhe (Pixel)* — Höhe der Kacheln, 60 bis 300, Vorgabe 100. Die Breite ergibt sich aus dem Seitenverhältnis des Videos, Bilder werden also nie verzerrt. Größere Bilder bedeuten weniger Kacheln pro Seite und damit häufigeres Blättern. Beide Werte greifen beim nächsten Öffnen des Dialogs.

**Position-Slider** — *Schieber und Mausrad nur zu I-Frames springen*: Klick, Ziehen und Tastatur am Positionsslider sowie das Mausrad über „Aktueller Frame“ springen nur zu I-Frames. Das ist schnell, auch bei UHD-Material (ein Bild nach etwa 0,2 s statt nach rund einer Sekunde). Hinter dem letzten I-Frame geht es zum letzten I-Frame; das allerletzte Bild erreicht man mit der Taste **Ende**, wenn die Tastatur nicht auf dem Schieber liegt. Ausgeschaltet (Vorgabe) zeigen Klick und Mausrad das genaue Bild — auf Material, das sich schnell dekodieren lässt, sofort, auf UHD erst nach dem Dekodieren.

## Suche & Vorschau

![Einstellungen — Suche & Vorschau](images/ttcutng-settings-search.png)

**Suche**

- **Suchbereich (Sekunden)**: Zeitfenster, das die Schwarzbild-/Szenenwechsel-/Logo-Suche um die aktuelle Position absucht
- **Such-Worker-Threads**: Anzahl paralleler Dekoder für die Suche (`0` = automatisch)

**Vorschau**

- **Vorschau-Länge (Sekunden)**: Dauer der Schnittvorschau-Clips
- **Encoder-Preset (nur H.264/H.265)**: libx264/libx265-Preset für die Vorschau-Erzeugung

**Gruppierung defekter Frames**

- **Gruppierungsabstand (Sekunden)**: defekte Frames innerhalb dieses Abstands werden zu einer Region zusammengefasst
- **Start-Offset (Sekunden)**: Offset vor dem Beginn einer defekten Region

## Audio & Sprache

![Einstellungen — Audio & Sprache](images/ttcutng-settings-audio.png)

**Audio-Optionen**

- **AC3 Kanalformat an Schnitten normalisieren**: Bei Schnitten, an denen das AC3-Kanalformat wechselt (z.B. Stereo → 5.1), wird das Grenzframe automatisch umkodiert. Verhindert Wiedergabestottern.
- **Minimaler Burst-Sprung über der Umgebung (dB, 0 = aus)**: Wie viele Dezibel ein Audio-Fragment an einer Schnittgrenze über seiner unmittelbaren Umgebung liegen muss, damit es als Werbe-Burst gemeldet wird. Höhere Werte = unempfindlicher. `0` schaltet die Burst-Erkennung vollständig ab — es erscheinen dann weder Icons in der Schnittliste noch Warnungen in Vorschau und Schnittdialog. Standard: 20. Siehe auch [[Grenzen der Burst-Erkennung|Troubleshooting#grenzen-der-burst-erkennung]].
- **Kanalaufteilung bei der Wiedergabe**: Betrifft nur die Wiedergabe in TTCut-ng, nicht den Schnitt. Wechselt eine AC3-Spur ihre Kanalzahl mitten in der Aufnahme (5.1 ↔ 2.0, bei DVB üblich), baut mpv den Ausgabeweg an jeder Wechselstelle neu auf — der Audio-Ausgang wird geschlossen und neu geöffnet, je nach Ausgabegerät als Knacksen hörbar. `Original` (Vorgabe) ändert daran nichts; `5.1` hält die Ausgabe bei AC3-Spuren fest, dann entfällt der Wechsel. Stereo-Material belegt dabei einfach die vorderen Kanäle, es geht nichts verloren; Spuren, die von Haus aus nur Stereo können (MP2), werden nie festgehalten. Die fertige MKV ist nicht betroffen — der Schnitt vereinheitlicht das Kanalformat ohnehin (siehe die Option darüber).

### Audio-Sprachpräferenz

Kommaseparierte Liste bevorzugter Audiosprachen (z.B. `deu,eng,fra`). Bestimmt die Reihenfolge der Audiospuren in der Audio-Liste **beim Öffnen einer Aufnahme**.

**Sortier-Priorität:**

1. **AC3 vor anderen Codecs** — AC3-Spuren werden immer oberhalb von MP2/MP3 einsortiert
2. **Sprach-Präferenz** — innerhalb der Codec-Gruppe gewinnt die Sprache mit dem niedrigsten Index in der Liste. Eine Spur mit dem Kennzeichen „Sehbehindert" oder „Schwerhörig" (etwa die vorbelegte `mis`- oder `qks`-Spur, die die Sprache Deutsch bekommt) zählt wie eine nicht gelistete Sprache und landet damit hinter der Hauptspur
3. **Ankunfts-Reihenfolge** — bei gleichem Rang die Spur, deren Öffnen zuerst fertig ist (die Spuren werden parallel geöffnet; das ist nicht zwingend die Reihenfolge der Dateinamen)

Die Sortierung wird nur einmal beim Laden angewendet. Danach gehört die
Reihenfolge dem Benutzer: Wer die Spuren mit den Rauf-/Runter-Knöpfen der
Audio-Liste umsortiert, behält diese Anordnung für die gesamte Sitzung —
auch über Hintergrund-Operationen (Suche, Vorschau, Schnitt) hinweg. Beim
Speichern eines Projekts wird die sichtbare Reihenfolge in die `.ttcut`-Datei
übernommen und beim Wiederladen exakt wiederhergestellt; die Sprachpräferenz
greift dann nicht mehr. Die erste Spur der Liste ist zugleich die Spur, auf
der die Burst-Hinweise der Schnittliste, der Warndialog vor dem Schnitt und
die Audio-Drift-Anzeige arbeiten. Die Burst-Warnung der [[Vorschau|Preview]]
prüft die dort gewählte Spur.

**Standardspur im Ausgabe-MKV:** Alle Audiospuren werden in der fertigen MKV-Datei als Standardspur (Default-Track) markiert. Die tatsächliche Auswahl beim Abspielen überlässt TTCut-ng damit dem Player, der die Spur nach seinen eigenen Sprach- und Codec-Einstellungen wählt.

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

## Encoder

![Einstellungen — Encoder](images/ttcutng-settings-encoder.png)

Parameter für die Neu-Encodierung an Schnittpunkten. Alle Codecs nutzen libavcodec (mpeg2video, libx264, libx265), unabhängig vom späteren Container-Format.

- **Encoder-Modus verwenden**: Aktiviert die Neu-Encodierung an Schnittpunkten
- **MPEG-2 — Qualität (qscale)**: Quantisierungsfaktor für den Re-Encoding-Abschnitt
- **H.264/AVC** und **H.265/HEVC** — je **Voreinstellung** (libx264/libx265-Preset), **Profil** und **Qualität (CRF)**

Die hier gesetzten Werte sind die anwendungsweiten Vorgaben. Im [[Schnittdialog]] kann pro Schnitt davon abgewichen werden, ohne diese Vorgaben zu verändern.

## Multiplexen

![Einstellungen — Multiplexen](images/ttcutng-settings-muxer.png)

**Container je Codec** — Zielcontainer für MPEG-2, H.264 und H.265 getrennt wählbar (MKV via libav, MPG via mplex nur für MPEG-2).

**Container-Optionen**

- **MPG (mplex)** — *Mux-Ziel* (z.B. DVD mit NAV-Sektoren) und *Mux-Modus*
- **MKV (libav)** — *Kapitel erstellen alle X Minuten*: fügt automatische Kapitelmarken im gewählten Intervall ein

**Nach dem Multiplexen** — *ES-Dateien nach Mux löschen*: entfernt die temporären Elementarstrom-Dateien nach dem erfolgreichen Multiplexen.

## Landezonen

![Einstellungen — Landezonen](images/ttcutng-settings-streampoints.png)

Die Erkennungsparameter für Landezonen — Stille, Audioformat-Wechsel,
Bildformat, Pillarbox, Schwarzbilder, Szenenwechsel und defekte Frames. Der
Navigationsbereich im Hauptfenster zeigt nur die gefundenen Punkte; eingestellt
wird hier.

Erreichbar auch direkt aus dem Navigationsbereich: über das Symbol neben der
Überschrift **Landezonen** springt der Dialog sofort in diese Kategorie.

Die einzelnen Werte und ihre Wirkung sind bei den [[Landezonen]] beschrieben —
dort steht auch, welche Erkennung für welchen Codec arbeitet.

## Pfade

![Einstellungen — Pfade](images/ttcutng-settings-paths.png)

- **Tmp-Verzeichnis**: Verzeichnis für temporäre Dateien (Vorschau, Re-Encoding)
- **Ausgabepfad**: Standard-Zielverzeichnis für Schnittergebnisse
- **Logfile-Pfad**: Pfad der Logdatei (leer = Standard `~/.cache/ttcut-ng/logfile.log`)

## Logging

![Einstellungen — Logging](images/ttcutng-settings-logging.png)

**Basis-Logging**

- **Logfile erstellen**: Schreibt eine Logdatei (Pfad in der Kategorie *Pfade*); aus = keine Datei, auch keine Rotation früherer Sitzungen
- **Ausgabe auf Konsole**: Meldungen zusätzlich auf der Konsole
- **Erweiterte Meldungen**: Ausführlichere Meldungen

**Erweiterte Logging-Optionen** — schaltet die `qDebug`-Trace-Ausgabe einzelner Teilsysteme frei: Video-Index, FFmpeg-Decoder, Smart-Cut-Engine, MKV-Mux, Cut-Pipeline, AV-Stream-Parser, UI-Ereignisse und libav-Decoder/Muxer. Alle Trace-Optionen sind standardmäßig aus; Fehlermeldungen – auch die von libav – stehen unabhängig davon im Log.

---
◀ [[Keyboard Shortcuts]] | [[Home]] | [[Schnittdialog]] ▶

# Landezonen (Stream Point Detection)

Die Landezonen-Funktion analysiert Audio- und Videostreams automatisch und erkennt Punkte, an denen typischerweise Schnitte gesetzt werden — zum Beispiel Schwarzbilder zwischen Sendung und Werbung.

| Erkannte Landezonen | Einstellungen |
|:---:|:---:|
| ![Landezonen](images/ttcutng-landezonen.png) | ![Einstellungen](images/ttcutng-landezonen-settings.png) |

## Erkannte Typen

| Typ | Beschreibung | Stream |
|-----|-------------|--------|
| Schwarzbild | Vollständig schwarze Frames | Video |
| Stille | Abschnitte unter dem Schwellwert | Audio |
| Audioformatwechsel | AC3 Stereo ↔ 5.1 Wechsel (acmod) | Audio |
| Szenenwechsel | Histogramm-basierte Erkennung | Video |
| Seitenverhältnis | 4:3 ↔ 16:9 Wechsel (nur MPEG-2) | Video |

## Verwendung

1. Video und Audio laden
2. Im **Landezonen**-Widget rechts die gewünschten Erkennungstypen aktivieren (Haken setzen)
3. **Analyse starten** klicken
4. Erkannte Punkte erscheinen in der Liste
5. Doppelklick auf einen Eintrag springt zum entsprechenden Frame
6. Aus erkannten Punkten werden automatisch **Schnittvorschläge** abgeleitet und in die Schnittliste übernommen

## Einstellungen

- **Stille — Schwellwert (dB):** Lautstärke unter der als Stille gilt (Standard: -40 dB)
- **Stille — Mindestdauer (s):** Minimale Dauer einer Stille-Passage (Standard: 0.5 s)
- **Schwarzbild:** Erkennung von vollständig schwarzen Frames
- **Audioformatwechsel:** Erkennung von AC3 acmod-Änderungen (z.B. Stereo → 5.1 bei Werbeübergängen)
- **Szenenwechsel:** Histogramm-Vergleich aufeinanderfolgender Frames
- **Seitenverhältnis:** Erkennung von Aspect Ratio Änderungen in MPEG-2 Sequence Headers

## Schnittvorschläge

Die erkannten Landezonen werden paarweise zu Schnittpunkten kombiniert:
- Ein Schwarzbild oder Audioformatwechsel markiert typischerweise den **Anfang** einer Werbepause
- Der nächste erkannte Punkt markiert das **Ende**
- Die daraus abgeleiteten Schnitte (Cut-In/Cut-Out) werden automatisch in die Schnittliste eingefügt

## Alle löschen

Über den Button **Alle löschen** oder das Kontextmenü (Rechtsklick) können alle erkannten Landezonen entfernt werden.

## Projektpersistenz

Erkannte Landezonen werden in der Projektdatei (.prj) gespeichert und beim nächsten Öffnen des Projekts wiederhergestellt. Eine erneute Analyse ist nicht nötig.

## Navigation

Im Navigationswidget stehen zusätzliche Buttons zur Verfügung:

| Button | Funktion |
|--------|----------|
| ◀ ◧ | Vorheriges Schwarzbild suchen |
| ◧ ▶ | Nächstes Schwarzbild suchen |

Diese durchsuchen den Stream ab der aktuellen Position.

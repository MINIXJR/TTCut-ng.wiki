# Zeitsprung (Keyframe-Thumbnail-Browser)

Der Zeitsprung-Dialog bietet einen visuellen Überblick über das gesamte Video anhand von Keyframe-Thumbnails. Er ermöglicht schnelle Navigation zu beliebigen Stellen im Video.

![Zeitsprung Dialog](images/ttcutng-zeitsprung.png)

## Öffnen

Den Zeitsprung-Dialog öffnet man über den **Zeitsprung**-Button im Hauptfenster.

## Funktionen

### Thumbnail-Übersicht
- Jeder Keyframe wird als Vorschaubild mit Zeitstempel und Frame-Nummer angezeigt
- Thumbnails werden im Hintergrund dekodiert
- Das Seitenverhältnis der Thumbnails passt sich dynamisch an das Video an

### Intervallfilter
Mit dem **Intervall**-Spinner unten links kann die Anzeige gefiltert werden:
- **1 s** — jeden Keyframe anzeigen (detailliert)
- **5 s** — jeden 5. Keyframe
- **10 s** — jeden 10. Keyframe
- **30 s** — jeden 30. Keyframe (Übersicht)

Größere Intervalle eignen sich für lange Aufnahmen, um schnell eine bestimmte Szene zu finden.

### Seitennavigation
Bei vielen Keyframes werden die Thumbnails auf mehrere Seiten verteilt:
- **Zurück** / **Vorwärts** Buttons zum Blättern
- Aktuelle Seite wird als "Seite X / Y" angezeigt

### Frame-Navigation
- **Doppelklick** auf ein Thumbnail springt im Hauptfenster direkt zum entsprechenden Frame
- Der Dialog bleibt geöffnet, sodass man mehrere Positionen nacheinander anspringen kann

## Typischer Workflow

1. Video laden
2. Zeitsprung öffnen
3. Intervall auf 30s stellen für groben Überblick
4. Zur ungefähren Position blättern
5. Intervall auf 1s oder 5s reduzieren für Feinnavigation
6. Doppelklick auf gewünschten Frame
7. Im Hauptfenster Schnitt setzen

## Fenstergeometrie

Die Fenstergröße und -position wird gespeichert und beim nächsten Öffnen wiederhergestellt.

---
◀ [[Landezonen]] | [[Home]] | [[Keyboard Shortcuts]] ▶

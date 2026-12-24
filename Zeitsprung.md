# Zeitsprung (Keyframe-Thumbnail-Browser)

Der Zeitsprung-Dialog bietet einen visuellen Überblick über das gesamte Video anhand von Keyframe-Thumbnails. Er ermöglicht schnelle Navigation zu beliebigen Stellen im Video.

![Zeitsprung Dialog](images/ttcutng-zeitsprung.png)

## Öffnen

Den Zeitsprung-Dialog öffnet man über den **Zeitsprung**-Button im Hauptfenster oder mit `Strg+G`.

## Funktionen

### Thumbnail-Übersicht
- Jeder Keyframe wird als Vorschaubild mit Zeitstempel und Frame-Nummer angezeigt
- Thumbnails werden im Hintergrund dekodiert
- Solange ein Thumbnail noch dekodiert wird, zeigt die Kachel eine **graue**
  Fläche mit der Frame-Nummer. Eine **dunkelrote** Fläche bedeutet dagegen, dass
  die Dekodierung dieses Bildes fehlgeschlagen ist — die Kachel bleibt dann leer,
  der Sprung zu diesem Frame funktioniert trotzdem
- Das Seitenverhältnis der Thumbnails passt sich dynamisch an das Video an
- Der Keyframe der aktuellen Frame-Position wird mit einem **blauen Rahmen** hervorgehoben und in der **Mitte** des Dialogs angezeigt

### Intervallfilter
Mit dem **Intervall**-Spinner unten links kann die Anzeige gefiltert werden. Das Intervall ist frei einstellbar von **0 bis 600 Sekunden**:
- **0 s** — zeigt alle Keyframes an (im Spinner als "All" dargestellt, detailliert)
- größere Werte zeigen nur Keyframes im entsprechenden Sekunden-Abstand, z.B. 5 s, 10 s oder 30 s für eine grobe Übersicht

Das Intervall wird **vom aktuellen Frame ausgehend** berechnet: Der nächstgelegene Keyframe zur aktuellen Position ist immer sichtbar, und die Abstände strahlen von dort in beide Richtungen aus.

Größere Intervalle eignen sich für lange Aufnahmen, um schnell eine bestimmte Szene zu finden.

### Bildgröße
Die Höhe der Vorschaubilder lässt sich unter **Einstellungen → Navigation → Zeitsprung** einstellen (60 bis 300 Pixel, Vorgabe 100). Die Breite ergibt sich automatisch aus dem Seitenverhältnis des Videos.

Größere Bilder bedeuten weniger Kacheln pro Seite — der Dialog rechnet die Aufteilung selbst aus. Die Änderung wirkt beim nächsten Öffnen des Dialogs.

### Seitennavigation
- **Zurück** / **Vorwärts** Buttons zum Blättern (jeweils eine Bildschirmseite)
- Aktuelle Seite wird als "Seite X / Y" angezeigt

### Frame-Navigation
- **Doppelklick** auf ein Thumbnail springt im Hauptfenster direkt zum entsprechenden Frame

## Typischer Workflow

1. Video laden
2. Zeitsprung öffnen
3. Intervall auf 30s stellen für groben Überblick
4. Zur ungefähren Position blättern
5. Intervall auf 1s oder 5s reduzieren für Feinnavigation
6. Doppelklick auf gewünschten Frame
7. Im Hauptfenster Schnitt setzen

## Fenstergeometrie

Die Fenstergröße wird gespeichert und beim nächsten Öffnen wiederhergestellt.

---
◀ [[Logo-Erkennung]] | [[Home]] | [[Wiedergabe]] ▶

# Logo-Erkennung

Die Logo-Erkennung findet Stellen im Video, an denen das Senderlogo erscheint oder verschwindet. Da Sender ihr Logo während der Werbung ausblenden, lassen sich damit Werbegrenzen zuverlässig lokalisieren.

## Funktionsweise

Die Suche vergleicht einen gespeicherten Logo-Fingerabdruck (Kantenprofil) mit dem aktuellen Frame. Wenn sich der Logo-Status ändert (vorhanden → verschwunden oder umgekehrt), wird die Position als Treffer gemeldet.

Es werden nur I-Frames geprüft (wie bei Schwarzbild- und Szenenwechsel-Suche).

## Logo-Profil laden

Es gibt drei Wege, ein Logo-Profil zu erstellen:

### 1. Automatisch (markad)

Wenn das VDR-Plugin **markad** eine Logo-Datei erzeugt hat und `ttcut-demux` diese als `<Basename>.logo.pgm` neben die Video-Datei kopiert hat, wird das Profil beim Öffnen des Videos automatisch geladen. In der Statusleiste erscheint:

> Logo-Profil geladen: Moon_Crash_(2022).logo.pgm

Das markad-Logo enthält eine binäre Kantenmaske und die Ecken-Position (`#C0`=oben links, `#C1`=oben rechts, `#C2`=unten links, `#C3`=unten rechts).

### 2. Logo-Datei manuell laden

**Rechtsklick** auf den ⌖-Button → **"Logo-Datei laden..."** öffnet einen Dateidialog. Damit lässt sich eine markad-PGM-Datei auch manuell auswählen, z.B. wenn sie nicht automatisch kopiert wurde.

### 3. Manuell auswählen (Rubber Band)

Falls keine PGM-Datei vorhanden ist:

1. Zu einem Frame navigieren, auf dem das Senderlogo sichtbar ist
2. ⌖-Button klicken → Cursor wechselt zum Fadenkreuz
3. Rechteck über das Logo ziehen
4. Das Profil wird aus 10 aufeinanderfolgenden I-Frames erstellt

Ist der gewählte Bereich zu klein (eine Seite kürzer als 5 Pixel) oder passt ein gespeicherter Bereich nicht zur Bildgröße, meldet TTCut-ng in der Statuszeile „Logo-Profil konnte nicht erstellt werden“; die Suchknöpfe bleiben dann aus.

**Wichtig:** Achten Sie darauf, dass das Logo in allen 10 Frames sichtbar ist. Kanten, die nicht in mindestens 70% der Frames auftreten, werden als Hintergrund-Rauschen herausgefiltert.

## Suche

| Button | Funktion |
|--------|----------|
| ◀ ⬦ | Vorherige Logo-Statusänderung suchen |
| ⬦ ▶ | Nächste Logo-Statusänderung suchen |
| ⌖ | Logo-Bereich auswählen (Klick) / Profil entfernen (nochmal Klick) |
| ✕ | Laufende Suche abbrechen |
| Spinner | NCC-Schwellwert (0.10–0.90, Standard 0.50) |

Die Suche bestimmt zuerst den aktuellen Logo-Status am Startframe (Logo vorhanden oder nicht) und sucht dann in der gewählten Richtung nach dem ersten Frame, bei dem sich der Status ändert.

## Profil entfernen

Den ⌖-Button erneut klicken entfernt das Logo-Profil und den Rahmen im Videobild. Die Such-Buttons werden deaktiviert.

## Schwellwert anpassen

Der NCC-Schwellwert (Normalized Cross-Correlation) bestimmt, ab wann das Logo als "vorhanden" gilt:

- **Höherer Wert** (z.B. 0.70): Strengere Erkennung, weniger False Positives
- **Niedrigerer Wert** (z.B. 0.30): Toleranter, erkennt auch teilweise verdeckte Logos

Der Standardwert 0.50 funktioniert für die meisten Sender gut.

## ttcut-demux Integration

`ttcut-demux` kopiert automatisch markad-Logo-Dateien (`*-P0.pgm`) aus dem VDR-Aufnahmeverzeichnis in den Ausgabeordner:

```
<Ausgabeverzeichnis>/<Basename>.logo.pgm
```

So steht das Logo beim Öffnen in TTCut-ng direkt zur Verfügung.

## Performance

- Typische Suche (nächster Werbeblock): **1–5 Sekunden**
- Worst Case (kompletter Stream-Durchlauf): ~90–110 Sekunden
- Abbruch jederzeit mit ✕-Button möglich

---
◀ [[Tonanomalie-Reparatur]] | [[Home]] | [[Zeitsprung]] ▶

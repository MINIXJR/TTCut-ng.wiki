# Wiedergabe (Aktueller Frame)

Unterhalb des **Aktueller Frame**-Fensters im Hauptfenster befindet sich die
Wiedergabe-Steuerung. Damit lässt sich das geladene Video ab der aktuellen
Position abspielen — mit normaler Geschwindigkeit, schnellem Vor- und Rücklauf
und einem live mitlaufenden Timecode.

![Aktueller Frame mit Wiedergabe-Steuerung](images/ttcutng-frames.png)

## Bedienelemente

Die Leiste unter dem Aktueller-Frame-Bild enthält von links nach rechts:

| Element | Funktion |
|---------|----------|
| ◀◀ | Langsamer / Rücklauf — eine Geschwindigkeitsstufe nach unten |
| ▶ / ⏹ | Wiedergabe starten; während der Wiedergabe Stopp (der Button wechselt sein Symbol) |
| ▶▶ | Schneller / Vorlauf — eine Geschwindigkeitsstufe nach oben |
| Tempo-Anzeige | Aktuelle Geschwindigkeit, z.B. `1×`, `2×`, `-4×` |
| Timecode | Laufende Position als `hh:mm:ss.zzz (Frame) [Typ]`, live während der Wiedergabe |
| Lesezeichen-Symbol | Setzt an der aktuellen Position einen manuellen Marker (erscheint als „Marker (manuell)" in den [[Landezonen]]) |
| ◀ / ▶ (Pfeile) | Einen Frame zurück / vor |

Per Tastatur: `Leertaste` startet und stoppt; `L` startet und macht danach
schneller, `J` langsamer bis in den Rücklauf, `K` stoppt — wie in
Schnittprogrammen. Aus dem Stand startet `J` nichts. Alle Tasten:
[[Tastaturkürzel|Keyboard Shortcuts]].

## Wiedergabe starten und stoppen

Ein Klick auf **▶** startet die Wiedergabe ab dem aktuell angezeigten Frame.
Während der Wiedergabe wird derselbe Button zum **Stopp**-Button (⏹). Ein
erneuter Klick hält an; das Standbild bleibt an der zuletzt gezeigten Position
stehen, und die Frame-Navigation steht wieder zur Verfügung.

## Schneller Vor- und Rücklauf

Mit **▶▶** und **◀◀** wird die Geschwindigkeit stufenweise verändert. Die
verfügbaren Stufen sind:

```
-4×   -2×   1×   2×   4×
```

- **▶▶** erhöht die Geschwindigkeit (1× → 2× → 4×).
- **◀◀** verringert sie und schaltet in den Rücklauf (1× → -2× → -4×).

Die Tempo-Anzeige zeigt die aktuelle Stufe. Bei jeder Geschwindigkeit außer
`1×` wird der Ton automatisch stummgeschaltet (schneller/rückwärts laufendes
Audio wäre nicht sinnvoll). Die Vor-/Rücklauf-Buttons sind nur **während** der
Wiedergabe aktiv; im gestoppten Zustand sind sie ausgegraut.

## Live-Timecode

Während der Wiedergabe läuft der Timecode rechts neben der Tempo-Anzeige live
mit und zeigt die aktuelle Position als Zeit, Frame-Nummer und Frame-Typ. Beim
Stoppen bleibt der Wert auf dem zuletzt gezeigten Frame stehen.

## H.264 / H.265: Vorbereitungszeit beim ersten Abspielen

H.264- und H.265-Elementarstreams enthalten keine Zeitstempel, die mpv zum
Suchen und für die A/V-Synchronisation braucht. TTCut-ng erzeugt daher vor der
Wiedergabe einmalig eine temporäre MKV-Datei (Video + Audio gemuxt). Das
verursacht beim **ersten** Abspielen einer Datei eine kurze Verzögerung von
einigen Sekunden.

Währenddessen erscheint ein Fortschrittsfenster („Wiedergabe wird
vorbereitet"). Das Hauptfenster bleibt bedienbar — Sie können weiter
navigieren, während die Datei entsteht. Mit **Abbrechen** brechen Sie die
Vorbereitung ab; die halbfertige Datei wird dabei entfernt, und die
Wiedergabe startet nicht. Wird währenddessen ein anderes Video geladen,
wird die Vorbereitung ebenfalls verworfen.

Seit v0.71.0 wird diese temporäre Datei zwischengespeichert: Erneutes Abspielen
derselben Quelle startet **sofort**, ohne neue Verzögerung. Wird ein anderes
Video geladen oder die Audio-Quelle gewechselt, wird die Datei automatisch neu
erzeugt. MPEG-2 ist nicht betroffen — dort wird direkt im Elementary Stream
positioniert.

## Hinweise

- **Standbild-Versatz beim Stoppen:** Das eingefrorene Standbild kann nach dem
  Stoppen um wenige Frames (~5 Frames / ~200 ms) vom zuletzt sichtbaren Bild
  abweichen. Die Wiedergabe selbst ist flüssig, die Schnitt-Position ist nicht
  betroffen. Details siehe [[Fehlerbehebung|Troubleshooting]].
- Die reine **Frame-für-Frame-Navigation** (I/P/B-Frames, Einzelschritte) ist
  unabhängig von der Wiedergabe und in [[Tastaturkürzel|Keyboard Shortcuts]]
  beschrieben.
- **Knacksen an einem Tonformat-Wechsel:** Wechselt die AC3-Spur mitten in der
  Aufnahme ihre Kanalzahl (5.1 ↔ 2.0), baut mpv den Ausgabeweg dort neu auf.
  Die Einstellung *Kanalaufteilung bei der Wiedergabe* im Reiter
  [[Audio & Sprache|Settings#audio--sprache]] hält die Ausgabe wahlweise fest,
  dann entfällt der Wechsel. Betrifft nur die Wiedergabe; die geschnittene
  Datei ist davon nicht berührt.

---
◀ [[Zeitsprung]] | [[Home]] | [[Tastaturkürzel|Keyboard Shortcuts]] ▶

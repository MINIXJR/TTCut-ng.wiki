# Vorschau

Die Vorschau-Funktion ermöglicht es, Schnitte vor dem endgültigen Schneidvorgang zu überprüfen.

## Einzelschnitt-Vorschau

1. Schnitt in der Schnittliste auswählen
2. **Vorschau** klicken
3. Der ausgewählte Schnitt wird temporär geschnitten; die Vorschau öffnet sich und zeigt den ersten Frame als Standbild
4. **Start** spielt den Clip ab, mit Audio (via mpv)

## Bedienleiste

Die Leiste unter dem Vorschau-Bild enthält von links nach rechts:

| Element | Funktion |
|---------|----------|
| Auswahlliste | Wählt den Schnitt aus; der gewählte Clip wird geladen und abgespielt |
| Tonspur | Wählt die Tonspur, die die Vorschau abspielt (nur bei mehr als einer Tonspur sichtbar) |
| ◀ Zurück | Zurück zum Anfang, bei erneutem Klick zum vorherigen Schnitt (siehe unten) |
| ▶ Start / ⏹ Stop | Wiedergabe starten; während der Wiedergabe Pause (der Knopf wechselt Text und Symbol) |
| Vor ▶ | Zum nächsten Schnitt; dieser wird geladen und abgespielt |
| Beenden | Schließt die Vorschau |

Die Eingabetaste (Enter) löst **Start/Stop** aus.

## Navigation zwischen den Schnitten

**Vor** wechselt zum nächsten Schnitt und spielt ihn sofort ab — dasselbe gilt, wenn ein Schnitt über die Auswahlliste gewählt wird.

**Zurück** arbeitet in zwei Stufen, wie die Sprungtaste an einem CD-Spieler:

1. Der erste Klick springt an den **Anfang des aktuellen Clips**
2. Steht die Wiedergabe schon am Anfang, führt der nächste Klick zum **vorherigen Schnitt**

Beide Stufen zeigen ein Standbild — **Zurück** startet nie von selbst die Wiedergabe. So hängt die Wirkung des Knopfes nicht davon ab, an welcher Stelle die Wiedergabe gerade steht. Zum Hören genügt danach ein Klick auf **Start**.

Beim ersten Schnitt bleibt **Zurück** benutzbar: Der Sprung an den Anfang ist dort genauso nützlich, ein Weiterspringen gibt es naturgemäß nicht.

## Ende der Wiedergabe

Läuft ein Clip durch, bleibt das Bild auf dem **letzten Frame** stehen. So lässt sich das Ende einer Schnittnaht in Ruhe betrachten. Ein Klick auf **Start** spielt den Clip erneut von vorn ab.

## Tonspurwahl

Jeder Vorschau-Clip enthält alle Tonspuren des Projekts. Hat das Projekt mehr als eine, steht neben der Schnittauswahl eine Liste mit Nummer, Sprache, Format und, falls vergeben, dem Namen der Spur. Beim Öffnen der Vorschau ist die oberste Spur der Tonliste gewählt. Ein Wechsel wirkt sofort, auch während der Wiedergabe; die Wahl bleibt beim Blättern durch die Schnitte und nach dem Verschieben eines Schnittpunkts erhalten. Die Audio-Burst-Warnung prüft die gewählte Spur.

Lässt sich eine Tonspur nicht schneiden, fehlt sie im Clip. Eine eigene Zeile nennt sie: „⚠ Fehlt in diesem Clip (Schnitt fehlgeschlagen): …“. Ist es die gewählte Spur, spielt der Clip ohne Ton; die Zeile ergänzt dann „Wiedergabe ohne Ton“. Auf eine andere Spur wird nicht von selbst umgeschaltet.

## Audio-Burst-Warnung

Wenn an einem Schnittpunkt ein **Audio-Burst** erkannt wurde (lautes Audio-Fragment an einer Schnittgrenze), zeigt die Vorschau eine Warnung an. Ein Burst kann sowohl am Cut-Out als auch am Cut-In auftreten. Die Warnung steht in einer eigenen Zeile unterhalb der Bedienleiste und nennt den gemessenen Pegel. Rechts daneben steht der Knopf **1 Frame**: Er verschiebt den betroffenen Schnittpunkt um einen Frame, um den Burst zu vermeiden — bei einem Burst am Cut-In nach hinten (Pfeil nach rechts), bei einem Burst am Cut-Out nach vorn (Pfeil nach links). Der Tooltip des Knopfes nennt den betroffenen Schnittpunkt und die Richtung.

## Seitenverhältnis-Wechsel am Schnittrand (MPEG-2)

Beginnt oder endet ein Schnitt mit Frames in einem anderen Seitenverhältnis als der Rest des Schnitts – etwa mit dem letzten 4:3-Frame eines Sender-Trailers vor einem 16:9-Film –, zeigt die Vorschau das in einer eigenen Zeile an: welcher Schnitt, welches Format am Rand, ab welchem Frame das überwiegende Format beginnt (bzw. bis zu welchem es reicht) und wie weit das entfernt ist. Ohne Burst am selben Übergang rückt die Zeile an den Platz der Burst-Zeile.

Der Knopf rechts daneben trägt die Frame-Nummer des Ziels und verschiebt den betroffenen Schnittpunkt **frame-genau** dorthin, auch über mehrere Frames: Cut-In nach hinten (Pfeil nach rechts), Cut-Out nach vorn (Pfeil nach links). Liegt das Ziel nicht auf einem I-Frame, wird der Anfang des Schnitts wie bei jedem solchen Cut-In neu kodiert. Danach wird der Clip neu erzeugt und die Zeile bestätigt die Verschiebung in Grün.

Warum das wichtig ist: Die MKV-Datei übernimmt das Seitenverhältnis des ersten Frames für die ganze Datei. Ein einzelner 4:3-Frame am Anfang lässt einen 16:9-Film gestaucht abspielen. Dieselben Fälle nennt die Hinweis-Spalte der Schnittliste (`Format Anfang`/`Format Ende`) und – zusammen mit Audio-Bursts – der Warndialog beim Start des Schnitts.

## AC3-Normalisierung

In der Vorschau wird die AC3-Kanalformat-Normalisierung angewendet, sofern in den [[Einstellungen|Settings]] aktiviert. So sieht und hört man genau das, was der finale Schnitt produzieren wird.

---

Die Wiedergabe im Hauptfenster ist unter [[Wiedergabe]] beschrieben.

---
◀ [[Schnittdialog]] | [[Home]] | [[Unterstützte Formate|Supported Formats]] ▶

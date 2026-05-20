# Vorschau

Die Vorschau-Funktion ermöglicht es, Schnitte vor dem endgültigen Schneidvorgang zu überprüfen.

## Einzelschnitt-Vorschau

1. Schnitt in der Schnittliste auswählen
2. **Vorschau** klicken
3. Der ausgewählte Schnitt wird temporär geschnitten und in mpv abgespielt
4. Mit **Zurück** / **Vor** kann zwischen den Schnitten navigiert werden

## Play-Button

Der Play-Button (▶) in der Positions-Leiste spielt ab der aktuellen Position mit Audio ab (via mpv).

Für H.264/H.265 muss hierfür eine temporäre MKV-Datei erzeugt werden (Video-ES + Audio → MKV). Dies verursacht eine kurze Verzögerung vor der Wiedergabe.

## Audio-Burst-Warnung

Wenn an einem Schnittpunkt ein **Audio-Burst** erkannt wurde (lautes Audio-Fragment an einer Schnittgrenze), zeigt die Vorschau eine Warnung an. Ein Burst kann sowohl am Cut-Out als auch am Cut-In auftreten. Mit dem Korrektur-Button lässt sich der betroffene Schnittpunkt um einen Frame verschieben, um den Burst zu vermeiden: bei einem Burst am Cut-Out heißt der Button **Shift -1 Frame**, bei einem Burst am Cut-In **Shift +1 Frame**.

## AC3-Normalisierung

In der Vorschau wird die AC3-Kanalformat-Normalisierung angewendet, sofern in den [[Einstellungen|Settings]] aktiviert. So sieht und hört man genau das, was der finale Schnitt produzieren wird.

---
◀ [[Schnittdialog]] | [[Home]] | [[Smart Cut]] ▶

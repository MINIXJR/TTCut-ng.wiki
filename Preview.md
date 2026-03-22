# Vorschau

Die Vorschau-Funktion ermöglicht es, Schnitte vor dem endgültigen Schneidvorgang zu überprüfen.

## Einzelschnitt-Vorschau

1. Schnitt in der Schnittliste auswählen
2. **Vorschau** klicken
3. Der ausgewählte Schnitt wird temporär geschnitten und in mpv abgespielt
4. Mit **Zurück** / **Vorwärts** kann zwischen den Schnitten navigiert werden

## Play-Button

Der Play-Button (▶) in der Positions-Leiste spielt ab der aktuellen Position mit Audio ab (via mpv).

Für H.264/H.265 muss hierfür eine temporäre MKV-Datei erzeugt werden (Video-ES + Audio → MKV). Dies verursacht eine kurze Verzögerung vor der Wiedergabe.

## Audio-Burst-Warnung

Wenn an einem Schnittpunkt ein **Audio-Burst** erkannt wurde (lautes Audio-Fragment am Schnittende), zeigt die Vorschau eine Warnung an. Mit **-1 Frame verschieben** kann der Cut-Out um einen Frame zurückgesetzt werden, um den Burst zu vermeiden.

## AC3-Normalisierung

In der Vorschau wird die AC3-Kanalformat-Normalisierung angewendet, sofern in den [[Einstellungen|Settings]] aktiviert. So sieht und hört man genau das, was der finale Schnitt produzieren wird.

---
◀ [[Schnittdialog]] | [[Home]] | [[Smart Cut]] ▶

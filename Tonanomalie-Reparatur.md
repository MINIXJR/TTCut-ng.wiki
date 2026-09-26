# Tonanomalie-Reparatur

Bei manchen DVB-Aufnahmen enthält der Ton eine kurze Übertragungsstörung: ein
lauter Center-Störimpuls tritt zusammen mit einem Impuls auf dem
LFE-Kanal (Subwoofer) auf, in einem AC3-5.1-Stream, dessen LFE sonst digital
still ist. Die Landezonen-Erkennung findet solche Stellen automatisch als
**Tonanomalie**-Marker (siehe [[Landezonen]]). Diese Seite beschreibt, wie
sich ein gefundener Störimpuls reparieren lässt.

## Was erkannt wird

Der Tonanomalie-Scan läuft automatisch im Hintergrund, sobald Video und Audio
geladen sind (abschaltbar in den Landezonen-Einstellungen). Er untersucht nur
die **erste AC3-Spur** und nur bei **48 kHz** — andere Formate (Stereo, MP2)
werden nicht geprüft. Jeder Fund erscheint als **„Tonanomalie"**-Eintrag in
der Landezonen-Liste, mit Sprung zum betroffenen Frame per Doppelklick wie
jeder andere Marker auch.

## Reparatur planen

**Rechtsklick** auf einen Tonanomalie-Eintrag → **„Reparieren…"** öffnet den
Reparatur-Dialog:

- **Kanalauswahl:** Welche der sechs 5.1-Kanäle (vorne links/rechts, Center,
  LFE, hinten links/rechts) stummgeschaltet werden sollen. Vorbelegt sind die
  Kanäle, in denen der Scan die Störung gefunden hat.
- **Start/Ende (ms):** Der zu reparierende Zeitbereich, vorbelegt aus dem
  Fund. Lässt sich von Hand nachjustieren.
- **Original abspielen** / **Reparatur abspielen:** Probehören vor und nach
  der geplanten Reparatur, direkt im Dialog.
- **Frame anspringen:** Springt im Hauptfenster zur Bildposition des Markers,
  für den visuellen Kontext.

**OK** prüft die Reparatur sofort: Ist kein Kanal ausgewählt, wechselt
das Kanalformat oder die Bitrate innerhalb des Bereichs, fehlt der Spur ein
ausgewählter Kanal (z.B. Center auf einer Stereo-Passage) oder reicht der
Bereich über das Dateiende, erscheint eine Meldung, und der Dialog bleibt
offen, damit sich der Bereich noch anpassen lässt.

Ist für diesen Fund bereits eine Reparatur geplant, zeigt das Kontextmenü
stattdessen **„Reparatur bearbeiten…"** und **„Reparatur entfernen"**.
**Entfernen** ist das Undo — es löscht die geplante Reparatur wieder.

Wird ein Tonanomalie-Marker gelöscht, an dem eine geplante Reparatur hängt
(auch über **„Alle löschen"**), fragt TTCut-ng nach: Marker und Reparatur
verschwinden nur gemeinsam, bei **„Nein"** bleiben beide erhalten. Marker
ohne Reparatur werden ohne Rückfrage gelöscht.

Reparaturen leben nur im Projekt. Die Quelldateien (die AC3-Datei) werden
dabei nie verändert; sie entstehen erst, wenn tatsächlich geschnitten wird.

## Wirkung beim Schnitt

Beim Schneiden werden die betroffenen AC3-Frames dekodiert, die markierten
Kanäle durch Stille mit einer kurzen Randüberblendung ersetzt und im
Ziel-Kanallayout neu kodiert. Alles außerhalb des geplanten Bereichs bleibt
unverändert — auch die übrigen Kanäle innerhalb des Bereichs, sofern sie
nicht ausgewählt wurden.

Kann eine geplante Reparatur nicht gebaut werden (z.B. weil sich die
Audiodatei seit der Planung geändert hat), **bricht der Schnitt ab, bevor
irgendetwas geschrieben wird** — die Störung wird nie stillschweigend
übernommen. Ein Reparaturbereich darf über eine Schnittgrenze hinausragen
(Cut-In/Cut-Out mitten im geplanten Bereich): repariert wird der Teil, der im
Schnitt landet — auch in den kurzen Ausschnitten der Schnitt-Vorschau. Nur
wenn der Bereich zwei Schnitte berührt, die mit **„AC3 Kanalformat an
Schnitten normalisieren"** (siehe [[Einstellungen|Settings]]) in verschiedene
Kanalformate umkodiert werden, bricht der Schnitt ab;
die Fehlermeldung nennt das konkret und schlägt vor, den Bereich oder die
Schnittpunkte anzupassen.

## Laden eines Projekts

Beim Öffnen eines Projekts prüft TTCut-ng jede gespeicherte Reparatur gegen
die tatsächlich vorliegende Audiodatei. Passt ein Bereich nicht mehr (Datei
seither ersetzt, Bereich liegt außerhalb der Datei) oder ist er unmöglich
(z.B. vertauschte Grenzen), wird die Reparatur **deaktiviert statt still
angewendet oder verworfen**. Der zugehörige Marker zeigt das in seinem Text
an, und der Schnitt protokolliert für jede übersprungene Reparatur eine
Warnung. Über das Kontextmenü lässt sich die deaktivierte Reparatur weiterhin
bearbeiten oder entfernen.

## Einschränkungen

- Nur die erste AC3-Spur, nur bei 48 kHz — Stereo- und MP2-Spuren werden
  bewusst nicht unterstützt.
- Speichert eine ältere TTCut-ng-Version das Projekt, geht die
  `<Repair>`-Information verloren (siehe [[Projektdatei-Format]]).

---
◀ [[Landezonen]] | [[Home]] | [[Logo-Erkennung]] ▶

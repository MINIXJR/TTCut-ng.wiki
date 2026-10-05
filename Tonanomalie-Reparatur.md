# Tonanomalie-Reparatur

Bei manchen DVB-Aufnahmen enthält der AC3-Ton kurze Störungen: einen lauten
Center-Störimpuls zusammen mit einem Impuls auf dem LFE-Kanal (Subwoofer),
einen Knacks an einem harten Tonschnitt oder ein kurzes Loch im Ton. Die
Landezonen-Erkennung meldet solche Stellen automatisch als
**Tonanomalie**-Marker (siehe [[Landezonen]]). Diese Seite beschreibt, was
gemeldet wird und wie sich ein Center+LFE-Störimpuls reparieren lässt. Für
„Ton bricht ab"-Marker gibt es keine Reparatur; sie sind ein Hinweis zum
Anhören.

## Was erkannt wird

Der Tonanomalie-Scan läuft automatisch im Hintergrund, sobald Video und Audio
geladen sind (abschaltbar in den Landezonen-Einstellungen). Er untersucht nur
die **erste AC3-Spur** und nur bei **48 kHz** — andere Formate (Stereo, MP2)
werden nicht geprüft. Jeder Fund erscheint als **„Tonanomalie"**-Eintrag in
der Landezonen-Liste, mit Sprung zum betroffenen Frame per Doppelklick wie
jeder andere Marker auch.

Der Scan führt zwei Suchen aus:

- **Center+LFE-Störimpuls:** ein kurzer Störimpuls im Center zusammen mit
  einem LFE-Impuls, in einer Spur, deren LFE sonst digital still ist
  (mindestens 99 % der 5.1-Frames, einstellbar). Ist der LFE öfter aktiv,
  gibt es für diese Suche keine Aussage. Stellen über etwa einer halben
  Sekunde werden nicht gemeldet.
- **Ton bricht ab:** der Ton aller Kanäle zusammen fällt schlagartig ab —
  entweder um mindestens 30 dB und bleibt weg (Knacks an einem harten
  Schnitt), oder er ist nach höchstens 32 ms wieder da (ein Loch); ein Loch
  wird erst ab 45 dB Tiefe gemeldet. Diese Suche läuft auch auf
  Stereo-Abschnitten der AC3-Spur. Die Stille, die `ttcut-demux` am Ende
  einer Spur anhängt, wird nicht gemeldet.

**Ein Marker ist ein Hinweis, wo sich das Anhören lohnt, kein Urteil.** Auf
der Referenzaufnahme meldet der Scan vier Stellen: drei sind nach Gehör
bestätigte Störungen, die vierte liegt in einem Werbeblock und wurde nicht
beurteilt. Auf zwei weiteren Aufnahmen meldet er nichts.

## Reparatur planen

**Rechtsklick** auf den Eintrag eines Center+LFE-Störimpulses →
**„Reparieren…"** öffnet den Reparatur-Dialog. Bei einem „Ton bricht
ab"-Eintrag fehlt dieser Menüpunkt: Die Reparatur schaltet Kanäle mit kurzer
Blende stumm, und das endet so hart wie der Abbruch selbst — beim Probehören
war zwischen Original und Reparatur kein Unterschied zu hören.

Der Dialog bietet:

- **Kanalauswahl:** Welche der sechs 5.1-Kanäle (vorne links/rechts, Center,
  LFE, hinten links/rechts) stummgeschaltet werden sollen. Vorbelegt sind
  Center und LFE.
- **Start/Ende (ms):** Der zu reparierende Zeitbereich, vorbelegt aus dem
  Fund. Lässt sich von Hand nachjustieren.
- **Original abspielen** / **Reparatur abspielen:** Probehören vor und nach
  der geplanten Reparatur, direkt im Dialog.

Beim Öffnen des Dialogs springt das Hauptfenster zur Bildposition des
Markers, damit das Bild zur Stelle zu sehen ist.

**Vormerken** merkt die Reparatur für den Schnitt vor; geändert wird dabei
noch nichts. Vorher wird sie geprüft: Ist kein Kanal ausgewählt, wechselt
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

Nach dem Schnitt nennt das Abschlussfenster je Tonspur, was aus den
vorgemerkten Reparaturen geworden ist: wie viele angewendet und wie viele
Frames ersetzt wurden, und wie viele nicht angewendet wurden, weil sie
außerhalb des Schnitts liegen oder deaktiviert sind. Dieselbe Zeile steht
im Log.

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

- Nur die erste AC3-Spur, nur bei 48 kHz — MP2-Spuren und weitere AC3-Spuren
  werden nicht untersucht.
- Reparieren lassen sich nur Center+LFE-Störimpulse. Für einen schlagartigen
  Tonabbruch oder ein Loch gibt es keine Reparatur.
- Nicht jede Störung wird gefunden. Auf der Referenzaufnahme bleiben zwei
  Stellen unentdeckt, die beim Anhören auffallen. Löcher unter 45 dB Tiefe
  werden nicht gemeldet; drei solche Löcher waren dort nicht zu hören.
- Die Schwellen der Suche „Ton bricht ab" stammen aus einer einzigen
  Aufnahme mit Störungen und zwei ohne.
- Speichert eine ältere TTCut-ng-Version das Projekt, geht die
  `<Repair>`-Information verloren (siehe [[Projektdatei-Format]]).

---
◀ [[Landezonen]] | [[Home]] | [[Logo-Erkennung]] ▶

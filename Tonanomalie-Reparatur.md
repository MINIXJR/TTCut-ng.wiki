# Tonanomalie-Reparatur

Bei manchen DVB-Aufnahmen enthält der AC3-Ton kurze Störungen: einen lauten
Center-Störimpuls zusammen mit einem Impuls auf dem LFE-Kanal (Subwoofer),
einen Knacks an einem harten Tonschnitt oder ein kurzes Loch im Ton. Die
Landezonen-Erkennung meldet solche Stellen automatisch als
**Tonanomalie**-Marker (siehe [[Landezonen]]). Diese Seite beschreibt, was
gemeldet wird und wie sich ein Center+LFE-Störimpuls, ein Tonabbruch und ein
Loch im Ton reparieren lassen.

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
- **Tonabbruch:** der Ton aller Kanäle zusammen fällt schlagartig ab. Die
  Suche meldet zwei Formen als eigene Marker:
  - **„Ton bricht ab"** — der Ton fällt um mindestens 30 dB und bleibt weg
    (Knacks an einem harten Schnitt).
  - **„Loch im Ton"** — der Ton ist nach höchstens 32 ms wieder da; ein
    Loch wird erst ab 45 dB Tiefe gemeldet.

  Diese Suche läuft auch auf Stereo-Abschnitten der AC3-Spur. Die Stille,
  die `ttcut-demux` am Ende einer Spur anhängt, wird nicht gemeldet.

**Ein Marker ist ein Hinweis, wo sich das Anhören lohnt, kein Urteil.** Auf
der Referenzaufnahme meldet der Scan vier Stellen: drei sind nach Gehör
bestätigte Störungen, die vierte liegt in einem Werbeblock und wurde nicht
beurteilt. Auf zwei weiteren Aufnahmen meldet er nichts.

## Reparatur planen

**Rechtsklick** auf den Eintrag → **„Reparieren…"** öffnet den
Reparatur-Dialog. Welche Reparatur er anbietet, folgt aus dem Marker:

| Marker | Reparatur |
|---|---|
| Center+LFE-Störimpuls | ausgewählte Kanäle stummschalten |
| Ton bricht ab | alle Kanäle vor dem Abbruch ausblenden |
| Loch im Ton | aus einer zweiten Tonspur füllen |

Für ein Loch braucht es eine zweite Tonspur mit zwei Kanälen und 48 kHz
(MP2 oder AC3 2.0), die denselben Ton trägt. Fehlt sie, bietet der Marker
keine Reparatur an.

### Center+LFE-Störimpuls: stummschalten

![Reparatur-Dialog: Kanäle stummschalten](images/ttcutng-repair-mute.png)

Der Dialog bietet:

- **Kanalauswahl:** Welche der sechs 5.1-Kanäle (vorne links/rechts, Center,
  LFE, hinten links/rechts) stummgeschaltet werden sollen. Vorbelegt sind
  Center und LFE.
- **Start/Ende (ms):** Der zu reparierende Zeitbereich, vorbelegt aus dem
  Fund. Lässt sich von Hand nachjustieren.
- **Original abspielen** / **Reparatur abspielen:** Probehören vor und nach
  der geplanten Reparatur, direkt im Dialog.

### Ton bricht ab: ausblenden

![Reparatur-Dialog: Ausblenden vor dem Abbruch](images/ttcutng-repair-fadeout.png)

Der Ton aller Kanäle wird vor dem Abbruch ausgeblendet, bleibt über den
Abbruch hinweg still und kehrt innerhalb von 5 ms zum Original zurück. Der
Dialog zeigt dazu die Zeile **„Reparatur: Ausblenden vor dem Abbruch"** und
bietet:

- **Ausblenden endet bei (ms):** die Stelle, an der der Ton auf null ist.
  TTCut-ng sucht den Abbruch selbst und belegt das Feld damit vor. Es lässt
  sich in Schritten von 1 ms verstellen, innerhalb der drei AC3-Frames des
  Markers.
- **Länge (ms):** Dauer der Ausblendung, vorbelegt mit 20 ms, einstellbar
  von 10 bis 100 ms.
- **Original abspielen** / **Reparatur abspielen** wie oben.

Eine Kanalauswahl gibt es hier nicht: ausgeblendet werden immer alle Kanäle.

Findet die Suche an der Stelle keinen Abbruch, steht das Feld auf dem
Anfang des mittleren Frames des Markers, und der Dialog meldet **„Kein
Abbruch gefunden. Bitte das Ende der Ausblendung nach Gehör einstellen."**

### Loch im Ton: aus zweiter Tonspur füllen

![Reparatur-Dialog: Loch aus zweiter Tonspur füllen](images/ttcutng-repair-fill.png)

Der Ton im Loch wird aus einer zweiten Tonspur derselben Aufnahme ersetzt.
In einer 5.1-Spur wird nur der Center gefüllt, aus der Mitte der beiden
Kanäle der Spenderspur; in einer Stereo-AC3-Spur links aus links und rechts
aus rechts. Vor und hinter dem Loch wird je 2 ms übergeblendet, alle
übrigen Kanäle bleiben unverändert. Der Dialog zeigt dazu die Zeile
**„Reparatur: Loch aus zweiter Tonspur füllen"** und bietet:

- **Spenderspur:** die Tonspur, aus der gefüllt wird. Vorbelegt ist die
  erste passende Spur mit derselben Sprache wie die reparierte Spur, sonst
  die erste passende. Das ist die einzige Einstellung.
- **Loch**, **Versatz**, **Übereinstimmung:** was TTCut-ng für diese
  Spenderspur gefunden hat — Lage und Länge des Lochs, der Abstand zur
  erwarteten Stelle in der Spenderspur und wie gut die Spenderspur neben
  dem Loch zum Original passt (1,00 = gleich). Nur Anzeige.
- **Original abspielen** / **Reparatur abspielen** wie oben.

Liegt die Übereinstimmung unter 0,80, meldet der Dialog **„Die Spenderspur
passt an dieser Stelle kaum, die Füllung bringt wenig."** Vormerken lässt
sich die Reparatur trotzdem.

Lässt sich nichts füllen, steht statt der Werte der Grund, und „Vormerken"
ist gesperrt:

- **„Kein Loch gefunden."**
- **„Das Loch liegt neben dem Marker."** — es wurde eines gefunden, aber
  außerhalb der drei AC3-Frames des Markers.
- **„Neben dem Loch fehlt Ton für den Vergleich."** — das Loch liegt am
  Anfang oder Ende der Spur, oder die Spenderspur reicht nicht bis dorthin.
- **„Das Tonformat wechselt neben dem Loch."**
- **„Dieses Tonformat lässt sich nicht füllen."** — die AC3-Spur ist an der
  Stelle weder 5.1 noch Stereo.
- **„Die Spenderspur lässt sich nicht lesen."** — die Datei fehlt oder
  beginnt nicht mit einem Ton-Frame; der Grund steht im Log.

Wird die Spenderspur später aus der Tonliste entfernt, bleibt die Reparatur
erhalten, wird aber nicht mehr angewendet; der Marker zeigt das mit
**„(Reparatur ABGESCHALTET – die Spenderspur fehlt)"** an. Über
**„Reparatur bearbeiten…"** lässt sich eine andere Spenderspur wählen,
solange es eine passende gibt.

### Für alle Reparaturen

Beim Öffnen des Dialogs springt das Hauptfenster zur Bildposition des
Markers, damit das Bild zur Stelle zu sehen ist.

**Vormerken** merkt die Reparatur für den Schnitt vor; geändert wird dabei
noch nichts. Vorher wird sie geprüft: Ist kein Kanal ausgewählt, wechselt
das Kanalformat oder die Bitrate innerhalb des Bereichs, fehlt der Spur ein
ausgewählter Kanal (z.B. Center auf einer Stereo-Passage), reicht der
Bereich über das Dateiende oder begänne eine Ausblendung vor dem Anfang der
Spur, erscheint eine Meldung, und der Dialog bleibt offen, damit sich die
Werte noch anpassen lassen.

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

Beim Schneiden werden die betroffenen AC3-Frames dekodiert, bearbeitet und
im Ziel-Kanallayout neu kodiert: Beim Stummschalten werden die markierten
Kanäle durch Stille mit einer kurzen Randüberblendung ersetzt, beim
Ausblenden wird der Ton aller Kanäle vor dem Abbruch heruntergeregelt, beim
Füllen eines Lochs wird der Ton der gefüllten Kanäle über das Loch durch
den der Spenderspur ersetzt. Alles
außerhalb des geplanten Bereichs bleibt unverändert — beim Stummschalten
auch die übrigen Kanäle innerhalb des Bereichs, sofern sie nicht ausgewählt
wurden.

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
seither ersetzt, Bereich liegt außerhalb der Datei), ist er unmöglich
(z.B. vertauschte Grenzen), kennt TTCut-ng das Reparaturverfahren nicht oder
passen die Werte einer Ausblendung nicht zu ihrem Bereich, wird die
Reparatur **deaktiviert statt still angewendet oder verworfen**. Der zugehörige Marker zeigt das in seinem Text
an, und der Schnitt protokolliert für jede übersprungene Reparatur eine
Warnung. Über das Kontextmenü lässt sich die deaktivierte Reparatur weiterhin
bearbeiten oder entfernen.

## Einschränkungen

- Nur die erste AC3-Spur, nur bei 48 kHz — MP2-Spuren und weitere AC3-Spuren
  werden nicht untersucht.
- Reparieren lassen sich Center+LFE-Störimpulse und bleibende Tonabbrüche.
  Ein Loch im Ton lässt sich nur füllen, wenn die Aufnahme eine zweite
  Tonspur hat (siehe „Loch im Ton: aus zweiter Tonspur füllen").
- Wo die Ausblendung ansetzt und wie lang sie ist, stützt sich auf einen
  einzigen echten Tonabbruch und auf erzeugte Tonproben. Probehören vor dem
  Vormerken lohnt sich.
- „Ton bricht ab"-Marker aus einem Projekt, das vor der Unterscheidung von
  Abbruch und Loch gespeichert wurde, bieten keine Reparatur. Eine neue
  Analyse ersetzt sie durch Marker, die die Form kennen.
- Nicht jede Störung wird gefunden. Auf der Referenzaufnahme bleiben zwei
  Stellen unentdeckt, die beim Anhören auffallen. Löcher unter 45 dB Tiefe
  werden nicht gemeldet; drei solche Löcher waren dort nicht zu hören.
- Die Schwellen der Suche nach Tonabbrüchen stammen aus einer einzigen
  Aufnahme mit Störungen und zwei ohne.
- Speichert eine ältere TTCut-ng-Version das Projekt, geht die
  `<Repair>`-Information verloren (siehe [[Projektdatei-Format]]).

---
◀ [[Landezonen]] | [[Home]] | [[Logo-Erkennung]] ▶

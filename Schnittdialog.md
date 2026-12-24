# Schnittdialog

Der Schnittdialog wird über die Schnitt-Knöpfe rechts neben der Schnittliste geöffnet:

- **A/V schneiden** — alle Einträge der Schnittliste, Bild und Ton
- **Auswahl schneiden** (neben A/V schneiden) — nur die markierten Einträge, Bild und Ton; ebenso über das Kontextmenü der Schnittliste
- **Audio schneiden** — alle Einträge, nur der Ton; das Format wählt der Dialog (Originalcodec je Spur, Matroska Audio `.mka`, MP3 oder AAC `.m4a`)
- **Auswahl schneiden** (neben Audio schneiden) — nur die markierten Einträge, nur der Ton

Er enthält zwei Tabs mit den Schnittparametern. Am unteren Rand zeigt er den freien Speicherplatz auf der Root- und der Zielpartition an.

Ein **Auf Standard zurücksetzen**-Knopf stellt die Vorgabewerte des Dialogs wieder her. Rechts unten liegen **Abbrechen** und **Starten**; **Starten** ist die vorbelegte Aktion und wird auch von der Eingabetaste (Enter) ausgelöst.

Mit **Starten** werden Ausgabepfad, Suffix, die Container-Wahl (je Codec) und der Schalter **Encoder-Modus verwenden** dauerhaft gespeichert — sie gelten damit auch für die nächste Aufnahme und den nächsten Programmstart. Voreinstellung, Profil und CRF sowie die Multiplexen-Optionen gelten nur für den aktuellen Schnitt (siehe unten). **Abbrechen** verwirft alle Änderungen.

## Schnitt

![Schnittdialog — Schnitt](images/ttcutng-cutdlg-common.png)

**Ausgabe-Optionen**

- **Ausgabedatei**: Dateiname für das geschnittene Video (Endung wird automatisch an den Container angepasst)
- **Ausgabepfad**: Zielverzeichnis für das Schnittergebnis
- **Suffix „_cut" an Dateinamen anhängen**: Hängt dem Dateinamen automatisch `_cut` an
- **Container**: Zielcontainer für die Ausgabe (MKV via libav, MPG via mplex nur für MPEG-2-Quellen)

**Multiplexen-Optionen**

- **MKV-Kapitel erstellen** mit **Intervall (Min)**: Fügt automatische Kapitelmarken im gewählten Minutenabstand ein (nur MKV)
- **ES-Dateien nach Mux löschen**: Entfernt die temporären Elementarstrom-Dateien nach erfolgreichem Multiplexen

## Encodieren

![Schnittdialog — Encodieren](images/ttcutng-cutdlg-encoding.png)

Einstellungen für die Neu-Encodierung an den Schnittpunkten:

- **Encoder-Modus verwenden**: Aktiviert die Neu-Encodierung an Schnittpunkten
- **Codec**: Wird vom Quellmaterial bestimmt und nur angezeigt
- **Voreinstellung** und **Profil**: libx264/libx265-Preset und -Profil (bei H.264/H.265)
- **Qualität (CRF)**: Niedrigere Werte bedeuten bessere Qualität und größere Dateien

> **Hinweis:** Bei H.264/H.265 Smart Cut werden nur ~0,5 % der Frames neu kodiert (die GOPs an den Schnittkanten). Der Rest wird verlustfrei kopiert.

Die Vorgabewerte stammen aus der Encoder-Kategorie der [[Einstellungen|Settings]]; Änderungen im Schnittdialog gelten nur für den aktuellen Schnitt und verändern die anwendungsweiten Vorgaben nicht.

## Schnittvorgang

Nach dem Klick auf **Starten**:

1. Video wird geschnitten (Stream-Copy + Re-Encode an Grenzen)
2. Audio wird geschnitten (Stream-Copy, optional mit AC3-Normalisierung)
   - Ein in der Audio-Liste gesetzter **Delay** (ms) wird dabei eingerechnet — positiv = Spur spielt später (mkvmerge-Konvention)
3. SRT-Untertitel werden geschnitten (falls vorhanden)
   - Ein in der Untertitel-Liste gesetzter **Delay** (ms) wird in die Zeitstempel der geschnittenen SRT eingerechnet (gleiche Konvention)
4. Alles wird in den gewählten Container gemultiplext
   - Name, Sprache und Kennzeichen (Original, Sehbehindert, Schwerhörig, Anzeige erzwingen) jeder Spur aus den Spurlisten gehen in die MKV, bei „Audio schneiden" mit dem Format Matroska Audio in die MKA; der MPG-Weg über mplex kennt keine Spurnamen und Kennzeichen

## Der Fortschrittsdialog

Während des Schnitts zeigt ein eigener Dialog den Verlauf:

- **Balken und Prozentanzeige** folgen dem Gesamtfortschritt. Meldet ein
  Arbeitsschritt länger als fünf Sekunden nichts, wechselt der Balken in einen
  laufenden **Puls** — „arbeitet weiter, Ende offen" — und springt beim
  nächsten Fortschritt zurück zur Prozentanzeige.
- Die **Restzeit** erscheint im Uhrformat (etwa „noch ca. 01:30") und passt
  sich dem tatsächlichen Tempo an; am Ende steht dort die Gesamtdauer. Die
  Schätzung lernt pro Rechner aus früheren Läufen.
- Der aufklappbare **Detailbereich** protokolliert jeden Schritt mit
  Zeitstempel: was gerade läuft, übersprungene Analysen samt Grund und die
  Abschlussmeldungen. Wiederholte gleichlautende Meldungen erscheinen nur
  einmal. Der Bereich lässt sich nach dem Ende offen halten, um das Protokoll
  zu lesen.
- **Abbrechen** (auch Fenster-Schließen oder Esc) stoppt den Vorgang an der
  nächsten möglichen Stelle — auch mitten in einem langen Einzelschnitt.
  Ein Abbruch räumt die Dateien dieses Laufs wieder weg. Ein **Fehlschlag**
  dagegen lässt die bereits fertigen Elementarströme absichtlich liegen,
  damit ein zweiter Anlauf nicht von vorn beginnen muss; die Fehlermeldung
  nennt den Grund.

Zum Schluss meldet ein Dialog den Ausgabepfad und die Längen: die Dauer der
Quelle, die Dauer des Ergebnisses und wie viel dazwischen weggefallen ist. So
lässt sich ohne Nachmessen prüfen, ob ungefähr die erwartete Menge entfernt
wurde. Bei einem reinen Audio-Schnitt erscheint dieselbe Angabe.

![Meldung nach dem Schnitt](images/ttcutng-cut-complete.png)

Schlägt der Schnitt fehl — etwa weil sich die Ausgabedatei nicht anlegen lässt
oder das Multiplexen scheitert —, erscheint stattdessen eine Warnung, die den
Grund nennt. Ausführlicheres steht dann in der Logdatei.

---
◀ [[Einstellungen|Settings]] | [[Home]] | [[Vorschau|Preview]] ▶

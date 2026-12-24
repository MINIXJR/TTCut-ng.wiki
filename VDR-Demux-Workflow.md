# VDR Demux Workflow

Beispielskript für automatisiertes Demuxing mehrerer VDR-Aufnahmen mit [[ttcut-demux]].

## Problemstellung

VDR-Aufnahmen liegen in einer Verzeichnisstruktur:

```
/video/
├── Tatort/
│   └── 2025-01-15.20.15.rec/
│       ├── 00001.ts   (2.0 GB)
│       ├── 00002.ts   (2.0 GB)
│       ├── 00003.ts   (1.3 GB)
│       ├── info
│       └── marks
├── Tagesschau/
│   └── 2025-01-15.20.00.rec/
│       ├── 00001.ts   (0.5 GB)
│       └── info
```

Manuell jede Aufnahme einzeln zu demuxen ist umständlich. Das Beispielskript `tools/vdr-demux-example.sh` automatisiert den kompletten Workflow.

## Workflow

```
VDR-Aufnahmen → Auswahldialog → ttcut-demux -n → ES-Dateien → TTCut-ng
```

1. **Aufnahmen suchen**: Findet alle `.rec`-Verzeichnisse im Quellpfad
2. **Auswahldialog**: kdialog/dialog Checklist zur Auswahl (alle vorausgewählt)
3. **Demuxen**: Für jede Aufnahme wird `ttcut-demux -n "Sendungsname" 00001.ts` aufgerufen
4. **Aufräumen**: Optionales Löschen unerwünschter Audio-Spuren
5. **TTCut starten**: Optional TTCut-ng mit den demuxten Dateien starten

### Sendungsname

Der Sendungsname wird automatisch aus der VDR-Verzeichnisstruktur abgeleitet:

```
/video/Tatort/2025-01-15.20.15.rec/00001.ts
       ^^^^^^
       → Sendungsname: "Tatort"
```

Durch den `-n`-Parameter von ttcut-demux werden die Ausgabedateien entsprechend benannt:

```
Tatort.264
Tatort_deu.ac3
Tatort.info
```

### Multi-File-Aufnahmen

ttcut-demux erkennt automatisch alle Segmente (00001.ts, 00002.ts, ...) im selben Verzeichnis. Das Skript muss nur das erste Segment (00001.ts) übergeben.

## Beispielskript

Das Beispielskript liegt im Repository unter `tools/vdr-demux-example.sh`:

```bash
# Pfade anpassen und ausführen
cp tools/vdr-demux-example.sh ~/bin/vdr-demux.sh
chmod +x ~/bin/vdr-demux.sh

# Pfade im Skript editieren:
#   IN_PFAD="$HOME/Videos/VDR"              → Quellverzeichnis mit VDR-Aufnahmen
#   OUT_PFAD="$HOME/Videos/TTCut_Output"    → Zielverzeichnis für ES-Dateien

# Ausführen
~/bin/vdr-demux.sh
```

### Konfiguration

Die ersten Zeilen des Skripts enthalten die anzupassenden Pfade:

```bash
IN_PFAD="$HOME/Videos/VDR"              # VDR-Aufnahmen
OUT_PFAD="$HOME/Videos/TTCut_Output"    # Ausgabe ES-Dateien
TTCUT_SRC="/usr/local/src/TTCut-ng"     # Quellbaum, falls nichts installiert ist
```

`ttcut-demux` und `ttcut-ng` sucht das Skript zuerst im `PATH` (installiertes
Paket) und greift sonst auf den Quellbaum unter `TTCUT_SRC` zurück
(`tools/ttcut-demux/ttcut-demux` bzw. `build/ttcut-ng`). Im zweiten Fall
müssen die Hilfsprogramme von ttcut-demux im `PATH` liegen (siehe
[[ttcut-demux]], Abschnitt „Installation").

### Features

- **kdialog/dialog-Unterstützung**: Grafischer Auswahldialog (KDE) oder Terminal-Dialog
- **Fortschrittsanzeige**: kdialog-Fortschrittsbalken während des Demuxens,
  gespeist von ttcut-demux selbst — samt laufender Uhr und der jeweils
  letzten Meldung. Der Balken bewegt sich von der ersten Phase an: auch die
  Zeitstempel-Reparatur am Anfang meldet ihren Fortschritt, nicht erst die
  minutenlange Tonreparatur einer schwer beschädigten Aufnahme
- **Schadensmeldung**: Aufnahmen, die ttcut-demux als voraussichtlich
  unbrauchbar einstuft, stehen am Ende im Abschlussdialog — mit fehlendem
  Bildanteil und Tonlücken pro Minute (siehe [[ttcut-demux]])
- **Materialverlust**: Fehlt einer Aufnahme mehr als eine Sekunde Sendezeit,
  steht sie mit der fehlenden Dauer im Abschlussdialog — das Bild springt an
  diesen Stellen, der Ton bleibt synchron (siehe [[ttcut-demux]])
- **VDR-Marks-Erkennung**: Zeigt an welche Aufnahmen markad-Marker haben
- **Log-Dateien**: Pro Aufnahme wird eine `.log`-Datei geschrieben
- **TTCut-Start**: Optional TTCut-ng direkt nach dem Demuxen starten

## Voraussetzungen

- `ttcut-demux` installiert (im Debian-Paket enthalten)
- `ffmpeg` und `ffprobe` installiert
- Optional: `kdialog` (KDE) oder `dialog` (Terminal) für den Auswahldialog

## Siehe auch

- [[ttcut-demux]] — Demux-Tool Dokumentation
- [[Quickstart]] — TTCut-ng Schnellstart

---
◀ [[ttcut-demux]] | [[Home]] | [[Projektdatei-Format]] ▶

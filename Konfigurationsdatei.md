# Konfigurationsdatei

TTCut-ng speichert alle Einstellungen in einer INI-Textdatei:

```
~/.config/TTCut-ng/TTCut-ng.conf
```

Sie wird beim Beenden geschrieben und beim Start gelesen. Alles darin lässt
sich auch über den [[Einstellungsdialog|Settings]] setzen — die Datei ist der
Weg, wenn man einen Wert nachschlagen, sichern oder in einem Rutsch anpassen
möchte.

> **Nur bei geschlossener Anwendung bearbeiten.** TTCut-ng hält die Werte im
> Speicher und schreibt die Datei beim Beenden komplett neu. Änderungen an
> einer laufenden Instanz gehen dabei verloren.

## Aufbau

Die Datei hat fünf Abschnitte:

| Abschnitt | Inhalt |
|---|---|
| `[Settings]` | Alle Einstellungen des Einstellungsdialogs, nach Gruppen benannt (`Common\…`, `Navigation\…`, `StreamPoints\…`, `Encoder\…`, `Muxer\…`, `CutOptions\…`, `Preview\…`, `Search\…`, `LogFile\…`, `IndexFiles\…`, `RecentFiles\…`, `Screenshot\…`) |
| `[MainWindow]` | Position, Größe und Maximierungszustand des Hauptfensters |
| `[QuickJumpDialog]` | Größe des Zeitsprung-Dialogs |
| `[SettingsDialog]` | Zuletzt geöffnete Kategorie des Einstellungsdialogs |
| `[progressCalibration]` | Gelernte Zeitwerte für die Fortschrittsanzeige (je Ton-, Video- und Mux-Stufe); TTCut-ng schreibt sie nach einem fertigen Schnitt selbst |

Alle Werte stehen als lesbarer Text — Zahlen als Zahlen, Wahrheitswerte als
`true`/`false`, Listen mit Komma getrennt. Es gibt keine kodierten Blöcke.

## Fenstergeometrie

```ini
[MainWindow]
width=1774
height=1412
x=0
y=0
maximized=false
```

`width` und `height` beziehen sich auf den Fensterinhalt ohne Titelleiste. Ein
von Hand eingetragener Wert, der nicht auf den Bildschirm passt, wird beim Start
auf dessen Größe verkleinert.

**`x` und `y` wirken nur unter X11.** Ein Wayland-Client darf sein Fenster nicht
selbst platzieren; die Werte werden dort zwar gespeichert, aber vom Compositor
ignoriert. Mit `QT_QPA_PLATFORM=xcb` greifen sie.

Gibt es den Abschnitt nicht — etwa beim ersten Start —, öffnet sich das Fenster
mit 80 % der Bildschirmgröße.

## Schwellwerte

Die Schwellwerte der Suche, mit ihren Vorgabewerten:

```ini
[Settings]
Navigation\BlackThreshold=0.98      ; Schwarzbild-Suche (Dezimalzahl)
Navigation\SceneThreshold=0.3       ; Szenenwechsel-Suche (Dezimalzahl)
Navigation\LogoThreshold=0.5        ; Logo-Erkennung (Dezimalzahl)
StreamPoints\SilenceThresholdDb=-75 ; Stille-Erkennung in dB (ganze Zahl)
StreamPoints\PillarboxThreshold=20  ; Pillarbox-Erkennung, Helligkeit (ganze Zahl)
```

Die drei Dezimalzahlen rundet TTCut-ng beim Lesen auf drei Nachkommastellen —
so fein, wie auch die Drehfelder neben den Suchknöpfen sie einstellen (bei der
Logo-Schwelle zeigt das Drehfeld nur zwei).

Der Dezimaltrenner ist **immer der Punkt**, unabhängig von der Spracheinstellung
des Systems. Ein Komma wird nicht etwa abgelehnt, sondern als **0** gelesen —
`0,98` ergibt also 0.98 nicht wieder, sondern schaltet den Schwellwert faktisch
ab, ohne dass eine Meldung erscheint. Wer die Datei von Hand bearbeitet, sollte
den Wert anschließend im Einstellungsdialog gegenprüfen.

Was die Werte bewirken, steht bei den [[Landezonen]] und unter
[[Einstellungen|Settings]].

## Sichern und übertragen

Die Datei ist selbstgenügsam: Kopieren genügt, um die Einstellungen auf einen
anderen Rechner zu übernehmen. Sinnvoll ist, vorher die Pfadangaben zu prüfen
(`Common\TempDirPath`, `CutOptions\DirPath`, `LogFile\LogFilePath`) — sie zeigen
sonst auf Verzeichnisse, die dort nicht existieren.

Zum Zurücksetzen auf den Auslieferungszustand reicht es, die Datei bei
geschlossener Anwendung zu löschen; einzelne Kategorien lassen sich bequemer
über **Auf Standard zurücksetzen** im Einstellungsdialog zurückstellen.

## Andere Dateien

- Projekte: [[Projektdatei-Format]] (`.ttcut`)
- Metadaten aus dem Demux: [[".info" Dateiformat|Info File Format]]
- Protokoll: `~/.cache/ttcut-ng/logfile.log` (Pfad einstellbar, siehe
  [[Einstellungen|Settings]])

---
◀ [[".info" Dateiformat|Info File Format]] | [[Home]] | [[ttcut-quality-check]] ▶

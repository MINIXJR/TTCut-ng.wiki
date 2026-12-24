# Tastaturkürzel

Die Shortcuts-Hilfe ist im Programm über **Hilfe → Tastenkürzel** oder `F1`
erreichbar. Buchstaben stehen groß wie auf der Taste; wird `Umschalt` gebraucht,
ist es mit angegeben (`Umschalt+G`, nicht `G`).

Die Buchstaben-Tasten unten (`I`, `P`, `B`, `F`, `J`, `K`, `L`, `G`, `[`, `]`)
wirken auch, wenn eine Liste den Fokus hat. Andere Buchstaben springen in der
Liste wie gewohnt zum passenden Eintrag.

## Datei und Programm

| Taste | Funktion |
|-------|----------|
| `Strg+N` | Neues Projekt |
| `Strg+O` | Projekt öffnen |
| `Strg+S` | Projekt speichern |
| `Strg+Umschalt+S` | Projekt speichern unter |
| `Strg+Umschalt+,` | Einstellungen |
| `F1` | Tastenkürzel-Hilfe |
| `Strg+Q` | Beenden |
| `Alt`+unterstrichener Buchstabe | Menü öffnen, z.B. `Alt+D` für **Datei** |

Die Tasten der ersten sieben Zeilen sind die Standardbelegung des Desktops; die
Werte oben gelten für KDE Plasma. Andere Desktops können abweichen, die
Tastenkürzel-Hilfe zeigt immer die tatsächliche Belegung.

## Wiedergabe

Wie in Schnittprogrammen üblich (siehe [[Wiedergabe]]):

| Taste | Funktion |
|-------|----------|
| `Leertaste` | Wiedergabe starten / stoppen — wie der Knopf ▶ / ⏹ |
| `L` | Wiedergabe starten; während der Wiedergabe eine Stufe schneller |
| `J` | Während der Wiedergabe eine Stufe langsamer, bis in den Rücklauf (-2×, -4×) |
| `K` | Wiedergabe stoppen |

Die `Leertaste` wirkt im ganzen Fenster, auch wenn ein Knopf den Fokus hat. In
Eingabefeldern (z.B. Ton-Delay, Schwellwerte) bleibt sie beim Feld und startet
keine Wiedergabe.

## Navigation

| Taste | Funktion |
|-------|----------|
| `Links` / `Rechts` | Vorheriger / Nächster Frame |
| `Strg+Links` / `Strg+Rechts` | 200 Frames springen |
| `Umschalt+Links` / `Umschalt+Rechts` | 200 Frames springen |
| `Alt+Links` / `Alt+Rechts` | 100 Frames springen |
| `Bild↑` / `Bild↓` | 80 Frames springen |
| `Pos1` / `G` | Zum ersten Frame |
| `Ende` / `Umschalt+G` | Zum letzten Frame |
| `Strg+G` | [[Zeitsprung]] öffnen: Vorschaubilder der Keyframes, ein Klick springt zum Bild |

## Frame-Typen

Die Tastaturkürzel entsprechen den Buttons im Navigations-Panel:

![Navigations-Panel mit I/P/B Buttons](images/ttcutng-nav-panel.png)

| Taste | Funktion | Button |
|-------|----------|--------|
| `I` | Nächster I-Frame (nur Keyframes) | I▶ |
| `Strg+I` | Vorheriger I-Frame | ◀I |
| `P` | Nächster P- oder I-Frame | P▶ |
| `Strg+P` | Vorheriger P- oder I-Frame | ◀P |
| `B` | Nächster Frame (B, P oder I) | B▶ |
| `Strg+B` | Vorheriger Frame (B, P oder I) | ◀B |
| `F` / `Strg+F` | Wie B / Strg+B | — |

## Schneiden

| Taste | Funktion |
|-------|----------|
| `[` | Cut-In setzen — wie der Knopf **Cut-In setzen**: ohne Encoder-Modus nur an gültigen Schnittpunkten |
| `]` | Cut-Out setzen — ebenso wie der Knopf **Cut-Out setzen** |
| `Entf` | Markierten Schnitt löschen — nur wenn die Schnittliste den Fokus hat |

## Maus

| Aktion | Funktion |
|--------|----------|
| Mausrad | Frames navigieren (mit *Schieber und Mausrad nur zu I-Frames springen*: zum nächsten bzw. vorigen I-Frame) |
| `Strg+Mausrad` | Schneller navigieren |

## Schwarzbild- und Szenenwechsel-Navigation

Diese Buttons befinden sich im Navigationswidget und durchsuchen den Stream ab der aktuellen Position. Sie haben keine Tastaturkürzel und sind nur per Mausklick erreichbar.

| Button | Funktion |
|--------|----------|
| ◀ ◧ | Vorheriges Schwarzbild suchen |
| ◧ ▶ | Nächstes Schwarzbild suchen |
| ◀ ⬨ | Vorherigen Szenenwechsel suchen |
| ⬨ ▶ | Nächsten Szenenwechsel suchen |

## Sprungweiten anpassen

Die Sprungweiten (Standard: Strg=200, Alt=100, Bild↑/↓=80) können in den [[Settings|Einstellungen]] unter "Navigation" geändert werden. Für die Umschalt-Taste (Standard 200) gibt es dort kein Feld; der Wert steht nur in der [[Konfigurationsdatei]].

---
◀ [[Wiedergabe]] | [[Home]] | [[Einstellungen|Settings]] ▶

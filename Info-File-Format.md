# .info Dateiformat

Die `.info`-Datei enthält Metadaten über demuxte Elementary Streams. Sie wird von `ttcut-demux` automatisch erzeugt und von TTCut-ng beim Laden einer Videodatei gesucht.

Die `.info`-Datei ist **optional** — TTCut-ng funktioniert auch ohne. Funktionen wie A/V-Sync-Korrektur, Framerate-Erkennung aus Metadaten und VDR-Marker stehen dann aber nicht zur Verfügung.

## Dateisuche

TTCut-ng sucht die `.info`-Datei automatisch im selben Verzeichnis wie die Videodatei:

1. `video.info` (gleicher Basisname wie die Videodatei)
2. `video.info` ohne `_video`-Suffix (z.B. `Film_video.264` → `Film.info`)
3. Erste `.info`-Datei im Verzeichnis deren Basisname zum Video passt

## Format

INI-ähnliches Textformat mit Sektionen (`[section]`) und `key=value`-Paaren. Kommentare beginnen mit `#`.

### Beispiel

```ini
# TTCut Elementary Stream Info File
# Generated: 2026-03-02T14:30:00+01:00
# Source: /media/video/Aufnahme.ts

[video]
file=Aufnahme.264
codec=h264
width=1920
height=1080
frame_rate=25/1
start_pts=1234567.890
filler_stripped=true

[timing]
first_video_pts=1234567.890
first_audio_pts=1234568.123
audio_trimmed_ms=23
video_duration_ms=5400000
audio_duration_ms=5399978
duration_drift_ms=22
drift_rate_ms_per_min=0.24
av_offset_ms=23

[audio]
count=2
audio_0_file=Aufnahme_deu.ac3
audio_0_codec=ac3
audio_0_lang=deu
audio_1_file=Aufnahme_eng.ac3
audio_1_codec=ac3
audio_1_lang=eng

[subtitles]
count=1
sub_0_file=Aufnahme_deu.srt
sub_0_hearing_impaired=1

[markers]
count=4
marker_0=0:00:00.00|0|start|*
marker_1=0:15:58.14|23964|stop|*
marker_2=0:21:12.00|31800|start|*
marker_3=1:30:00.00|135000|stop|*
```

## Sektionen

### [video]

| Feld | Typ | Erforderlich | Beschreibung |
|------|-----|-------------|-------------|
| `file` | String | Ja | Dateiname des Video-ES (z.B. `Film.264`) |
| `codec` | String | Ja | Video-Codec: `h264`, `hevc`, `h265`, `mpeg2video` |
| `width` | Integer | Nein | Breite in Pixel (z.B. `1920`) |
| `height` | Integer | Nein | Höhe in Pixel (z.B. `1080`) |
| `frame_rate` | String | Ja | Framerate als Bruch oder Dezimalzahl (siehe unten) |
| `start_pts` | Float | Nein | Erster Video-PTS im Original-TS (für Offset-Korrektur) |
| `filler_stripped` | Boolean | Nein | `true` wenn Filler-NALUs entfernt wurden |

**frame_rate Formate:**
- Bruch: `25/1`, `50/1`, `30000/1001` (bevorzugt)
- Dezimal: `25`, `29.97`, `23.976`

Gängige Werte:

| Standard | frame_rate |
|----------|-----------|
| PAL 25fps | `25/1` |
| PAL 50fps | `50/1` |
| NTSC 29.97fps | `30000/1001` |
| NTSC 23.976fps | `24000/1001` |

### [timing]

A/V-Sync-Informationen. Alle Zeitangaben in Millisekunden (sofern nicht anders angegeben).

| Feld | Typ | Beschreibung |
|------|-----|-------------|
| `first_video_pts` | Float | Erster Video-PTS (in Sekunden) |
| `first_audio_pts` | Float | Erster Audio-PTS (in Sekunden) |
| `audio_trimmed_ms` | Integer | Am Anfang weggelassener Ton der ersten Tonspur: Audio-Frames vor dem ersten Bild (ms); derselbe Wert wie `audio_0_trimmed_ms` |
| `video_duration_ms` | Integer | Video-Gesamtdauer (ms), gemessen aus der Video-PTS-Spanne: erstes dekodierbares Bild bis letzte PTS plus eine Frame-Dauer (nicht die Container-Dauer) |
| `audio_duration_ms` | Integer | Audio-Gesamtdauer (ms) |
| `duration_drift_ms` | Integer | Differenz Video- minus Audio-Dauer (ms) |
| `drift_rate_ms_per_min` | Float | Drift-Rate pro Minute (ms/min) |
| `av_offset_ms` | Integer | Startversatz der ersten Tonspur (ms), für Programme, die die Werte je Spur nicht lesen |

**av_offset_ms** wendet TTCut-ng beim MKV-Muxing nur an, wenn die Datei keine
`audio_N_start_offset_ms` enthält. Sonst rechnet es den Startversatz jeder
Tonspur beim Schnitt zu ihrer Verzögerung (siehe `audio_N_start_offset_ms`).
- Positiv: der Ton gehört später (wird verzögert)
- Negativ: der Ton gehört früher (wird vorgezogen)

### [audio]

| Feld | Typ | Beschreibung |
|------|-----|-------------|
| `count` | Integer | Anzahl der Audio-Tracks |
| `audio_N_file` | String | Dateiname des Audio-Tracks (N = 0, 1, 2, ...) |
| `audio_N_codec` | String | Codec: `ac3`, `mp2`, `eac3`, `aac`, `mp3` |
| `audio_N_lang` | String | ISO 639-2 Sprachcode (z.B. `deu`, `eng`, `und`) |
| `audio_N_first_pts` | Float | Erster PTS dieses Audio-Tracks (in Sekunden) |
| `audio_N_trimmed_ms` | Integer | Am Anfang weggelassener Ton dieses Tracks: Audio-Frames vor dem ersten Bild (ms) |
| `audio_N_silence_ms` | Integer | Eingefügte Stille dieses Tracks (ms): am Anfang, in Tonlücken und am Ende. Steht nur in der Datei, wenn der Wert nicht 0 ist |
| `audio_N_removed_ms` | Integer | In Bildlücken weggelassener Ton dieses Tracks (ms). Steht nur in der Datei, wenn der Wert nicht 0 ist |
| `audio_N_start_offset_ms` | Integer | Startversatz dieses Tracks (ms, mit Vorzeichen): der Rest unterhalb eines Audio-Frames, um den der Ton gegenüber dem Bild versetzt in der Datei liegt. TTCut-ng rechnet ihn beim Schnitt zur Verzögerung der Spur dazu (positiv = Spur später). Fehlt der Schlüssel, konnte ttcut-demux den Wert an der fertigen Datei nicht nachweisen — oder die Datei stammt aus einem älteren ttcut-demux |
| `audio_N_ac3_fixed` | Boolean | `true` wenn die AC3-Header dieses Tracks repariert wurden (nur AC3) |
| `audio_N_ac3_fixed_frames` | Integer | Anzahl der reparierten AC3-Frames (nur wenn `audio_N_ac3_fixed=true`) |
| `audio_N_corrupt_ranges` | String | Video-Frame-Bereiche mit Audio-Strukturschäden dieses Tracks (`S-E,S-E,...`, ≤2 s gebündelt); von ttcut-audiofix gemeldet, in TTCut-ng als „Ton-Datenfehler"-Marker angezeigt. Entfernter Müll und Frames mit falscher Prüfsumme stehen gemeinsam in diesem Feld; welche Art vorliegt, nennt nur das Demux-Log. **Steht nur in der Datei, wenn wirklich ein Schaden gefunden wurde** — der angeschnittene Frame an Anfang und Ende jeder Aufnahme zählt nicht dazu (siehe `audio_N_junk_bytes`) |
| `audio_N_junk_bytes` | Integer | Von ttcut-audiofix entfernte Fremdbytes dieses Tracks. Enthält auch die beiden angeschnittenen Frames, auf denen jede Aufnahme beginnt und endet — die sind normal und erzeugen keinen Marker. Steht in der Datei, sobald überhaupt etwas entfernt wurde |
| `audio_N_dropped_frames` | Integer | Beim Sanitize verworfene, nicht rettbare Audio-Frames (der angeschnittene letzte Frame einer Aufnahme zählt mit) |

### [subtitles]

| Feld | Typ | Beschreibung |
|------|-----|-------------|
| `count` | Integer | Anzahl der Untertitel-Dateien |
| `sub_N_file` | String | Dateiname der Untertitel-Datei (N = 0, 1, 2, ...) |
| `sub_N_hearing_impaired` | 0/1 | `1`, wenn der Sender diesen DVB-Untertitel für Hörgeschädigte kennzeichnet (Stream-Disposition `hearing_impaired`). TTCut-ng belegt damit beim Öffnen der Aufnahme „Schwerhörig" vor. Fehlt bei älteren `.info`-Dateien |

### [markers]

VDR-Marker von [vdr-plugin-markad](https://github.com/kfb77/vdr-plugin-markad). Optional — nur vorhanden wenn eine `marks`-Datei gefunden wurde.

| Feld | Typ | Beschreibung |
|------|-----|-------------|
| `count` | Integer | Anzahl der Marker |
| `marker_N` | String | Marker-Eintrag (Format siehe unten) |

**Marker-Format:** `timestamp|frame|type|verified`

| Teil | Beschreibung |
|------|-------------|
| `timestamp` | Zeitstempel `H:MM:SS.FF` (FF = Frame innerhalb der Sekunde) |
| `frame` | Frame-Nummer (absolut) |
| `type` | `start` (Inhalt beginnt), `stop` (Inhalt endet), `mark` (unbekannt) |
| `verified` | `*` wenn von markad verifiziert, sonst leer |

## Minimale .info-Datei

Für Nutzer anderer Demux-Tools (ProjectX, etc.) genügt eine minimale `.info`-Datei mit Video-Sektion und optionaler Audio-Sektion:

```ini
[video]
file=Film.264
codec=h264
frame_rate=25/1

[audio]
count=1
audio_0_file=Film_deu.ac3
audio_0_codec=ac3
audio_0_lang=deu
```

Die `[timing]`-, `[subtitles]`- und `[markers]`-Sektionen können weggelassen werden.

### `[warnings]` (optional)

Wird von ttcut-demux erzeugt wenn Stream-Integritätsprobleme erkannt wurden.

**Extra-Frames (PTS-Analyse):**

| Feld | Beispiel | Beschreibung |
|------|---------|-------------|
| `es_total_aus` | `89800` | Gesamtzahl der analysierten Zugriffseinheiten (AUs) — Prüfwert |
| `es_doubled_pts_aus` | `5842,5843,10652` | Kommaseparierte Liste der AUs mit doppelter PTS |

Gemeint sind Bilder mit doppelter PTS (halbe Frame-Dauer im PTS-Grid) — entweder legitime Feldpaar-Bilder (MPEG-2 field-picture-Encoding) oder Folge von TS-Korruption. TTCut-ng gleicht die Positionen beim Öffnen mit dem eigenen MPEG-2-Parser ab: bestätigte Feldpaare werden still importiert („Feldpaare:"), nur unbestätigte Positionen erscheinen als „Defekt:"-Warnung. Die Information korrigiert die Audio-Schnittzeiten; der Import als gruppierte Landezonen wird angeboten.

> **Zählweise beachten:** Beide Felder zählen **rohe AUs** — eine je
> PES-Paket, bei PAFF zählen oberes und unteres Halbbild getrennt. Das ist
> nicht zwangsläufig dieselbe Nummerierung, die TTCut-ng anzeigt. Ein
> Konsument muss deshalb erst `es_total_aus` gegen seine eigene AU-Zählung
> prüfen und die Positionen dann übersetzen; stimmt der Prüfwert nicht,
> ist die Liste nicht verwendbar.
>
> Das frühere Feld `es_extra_frames` ist **entfallen** — seine Nummerierung
> war mehrdeutig. `.info`-Dateien älterer Fassungen können es noch enthalten;
> TTCut-ng liest es bewusst nicht mehr.

**Audio-Lücken:**

| Feld | Beispiel | Beschreibung |
|------|---------|-------------|
| `audio_gap_frames` | `3120,3121,3122` | Kommaseparierte Liste der Frame-Indices erkannter Audio-Lücken |

Audio-Lücken entstehen durch fehlende Audio-Pakete im Quell-TS; ttcut-demux fügt an der Lückenposition Stille ein. Die Frame-Indices markieren den betroffenen Bereich.

**Bildverlust:**

| Feld | Beispiel | Beschreibung |
|------|---------|-------------|
| `es_lost_ms` | `135640` | Fehlende Sendezeit in Millisekunden, summiert über alle erkannten Bildlücken — einschließlich der Lücke an einer VDR-Segmentgrenze |
| `es_missing_frames` | `1059,1083` | Rohe Liste: ein Eintrag je Loch, in Frame-Koordinaten des erzeugten ES |
| `es_missing_ranges` | `1059-1084:135520` | Dieselben Löcher, zu Bereichen zusammengefasst; nach dem Doppelpunkt die fehlende Zeit in Millisekunden |
| `corrupt_frame_ranges` | `1055-1055` | Bereiche, deren Bilder vorhanden, aber als fehlerhaft markiert sind |

Bildverlust entsteht durch Sendestörungen oder Empfangsausfälle. Die fehlenden
Bilder lassen sich nicht wiederherstellen — das Bild springt an diesen Stellen.
Der Ton bleibt trotzdem synchron: hinter der Lücke legt ttcut-demux jeden
Audio-Frame wieder auf das Bild, das sein Zeitstempel nennt.

`es_lost_ms` und die Millisekunden-Angaben in `es_missing_ranges` stammen aus
derselben Messung und nennen deshalb denselben Verlust. Liegt `es_lost_ms` über
einer Sekunde, meldet ttcut-demux den Verlust zusätzlich im Log und — beim Demux
über das Beispielskript — im Abschlussdialog.

TTCut-ng zeigt die betroffenen Stellen als Landezonen an (siehe [[Landezonen]]).

**Dekodierungsfehler (Legacy):**

| Feld | Beispiel | Beschreibung |
|------|---------|-------------|
| `decode_errors` | `333` | Anzahl erkannter Dekodierungsfehler |
| `decode_error_regions` | `8` | Anzahl betroffener Regionen |
| `recommend_projectx` | `true` | ProjectX wird empfohlen |
| `error_region_N` | `9901\|06:36.04\|102` | Frame\|Zeitstempel\|Fehleranzahl pro Region |

Diese Felder werden von aktuellen ttcut-demux-Versionen **nicht mehr erzeugt**. Der Parser liest sie nur noch aus alten `.info`-Dateien ein; beim Laden solcher Streams zeigt TTCut-ng einen Warndialog wegen der Dekodierungsfehler.

---
◀ [[Projektdatei-Format]] | [[Home]] | [[Konfigurationsdatei]] ▶

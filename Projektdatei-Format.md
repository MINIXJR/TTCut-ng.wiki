# Projektdatei-Format (.ttcut)

Die `.ttcut`-Datei ist das Projektformat von TTCut-ng. Sie speichert die komplette Projektdefinition: Video/Audio/Untertitel-Pfade, Schnittpunkte, Marker, Landezonen, Logo-Profil und projekt-spezifische Einstellungen.

`.ttcut`-Dateien sind XML-Dateien im UTF-8 Format. Projekte mit der älteren Endung `.prj` werden weiterhin geladen. Viele Elemente sind optional — siehe Abschnitt [Rückwärtskompatibilität](#rückwärtskompatibilität) für Details.

## Grundstruktur

```xml
<?xml version="1.0" encoding="UTF-8"?>
<TTCut-Projectfile>
  <Version>1.0</Version>
  <Video>...</Video>
  <StreamPoint>...</StreamPoint>
  <LogoProfile>...</LogoProfile>
  <Settings>...</Settings>
</TTCut-Projectfile>
```

- **`<Version>`** — Dateiformat-Version (aktuell `1.0`)
- **`<Video>`** — Ein oder mehrere Video-Blöcke mit allen zugehörigen Audio/Untertitel/Schnitten/Markern (1+, mindestens einer)
- **`<StreamPoint>`** — Landezonen (erkannte Schwarzbilder, Szenen, etc.) (0+)
- **`<LogoProfile>`** — Logo-Erkennungsprofil (0-1, optional)
- **`<Settings>`** — Projekt-spezifische Einstellungen (0-1, optional)

## `<Video>`-Block

Enthält einen Video-Stream und alle zugehörigen Audio/Untertitel/Schnitte/Marker:

```xml
<Video>
  <Order>0</Order>
  <Name>/media/video/Film.264</Name>
  <Audio>...</Audio>
  <Subtitle>...</Subtitle>
  <Cut>...</Cut>
  <Marker>...</Marker>
</Video>
```

- **`<Order>`** — Reihenfolge in der Video-Liste (0-basiert)
- **`<Name>`** — Absoluter Pfad zur Video-Datei (Elementary Stream)

### `<Audio>`-Unterblock

```xml
<Audio>
  <Order>0</Order>
  <Name>/media/video/Film_deu.ac3</Name>
  <Language>deu</Language>
  <Delay>-50</Delay>
</Audio>
```

- **`<Order>`** — Reihenfolge (0-basiert)
- **`<Name>`** — Absoluter Pfad zur Audio-Datei
- **`<Language>`** — ISO 639-2/B Sprachcode (`deu`, `eng`, `fra`, ...). Optional
- **`<Delay>`** — Per-Track Audio-Delay in Millisekunden (±9999). Optional. Wird beim Audio-Schnitt als PTS-Offset angewendet. Fehlt wenn 0.

### `<Subtitle>`-Unterblock

```xml
<Subtitle>
  <Order>0</Order>
  <Name>/media/video/Film.srt</Name>
  <Language>deu</Language>
</Subtitle>
```

- **`<Order>`** — Reihenfolge
- **`<Name>`** — Absoluter Pfad zur SRT-Datei
- **`<Language>`** — ISO 639-2/B Sprachcode. Optional

### `<Cut>`-Unterblock

Ein Schnittbereich (Cut-In bis Cut-Out):

```xml
<Cut>
  <Order>0</Order>
  <CutIn>20321</CutIn>
  <CutOut>42770</CutOut>
</Cut>
```

- **`<Order>`** — Reihenfolge der Schnitte (0-basiert)
- **`<CutIn>`** — Start-Frame (Display-Order, 0-basiert)
- **`<CutOut>`** — End-Frame (Display-Order, 0-basiert, inklusiv)

### `<Marker>`-Unterblock (Legacy)

Manuelle Marker (alte Projekte — neuere nutzen `<StreamPoint>` auf Top-Level):

```xml
<Marker>
  <Order>0</Order>
  <MarkerPos>15234</MarkerPos>
  <MarkerType>1</MarkerType>
</Marker>
```

- **`<Order>`** — Reihenfolge
- **`<MarkerPos>`** — Frame-Position
- **`<MarkerType>`** — Marker-Typ, aktuell immer `1` beim Schreiben, beim Lesen ignoriert

## `<StreamPoint>` (Landezonen, Top-Level)

Alle erkannten Landezonen (aus der Landezonen-Analyse) werden als Top-Level-Elemente gespeichert:

```xml
<StreamPoint>
  <Frame>20321</Frame>
  <Type>BlackFrame</Type>
  <Description>Schwarzbild</Description>
  <Confidence>0.95</Confidence>
  <Duration>0.80</Duration>
</StreamPoint>
```

- **`<Frame>`** — Frame-Index
- **`<Type>`** — Stream-Point-Typ: `ManualMarker`, `VDRImportMarker`, `BlackFrame`, `Silence`, `AudioChange`, `SceneChange`, `AspectChange`, `PillarboxChange`, `Error`
- **`<Description>`** — Menschenlesbare Beschreibung
- **`<Confidence>`** — Confidence-Wert (0.00–1.00)
- **`<Duration>`** — Dauer in Sekunden (für zeitbasierte Punkte wie Silence)

## `<LogoProfile>` (Top-Level, optional)

Logo-Erkennungsprofil für automatische Werbeerkennung:

### Markad-Import

```xml
<LogoProfile>
  <Source>markad</Source>
  <Path>/media/video/Film.logo.pgm</Path>
</LogoProfile>
```

### Manuell erstelltes Profil

```xml
<LogoProfile>
  <Source>manual</Source>
  <ROI x="10" y="10" w="120" h="60"/>
</LogoProfile>
```

- **`<Source>`** — `markad` (PGM-Import) oder `manual` (per ROI ausgewählt)
- **`<Path>`** — Pfad zur markad-Logo-Datei (nur bei `markad`)
- **`<ROI>`** — Bildkoordinaten (x, y, w, h) der manuell gewählten Logo-Region

## `<Settings>` (Top-Level, optional)

Projekt-spezifische Einstellungen. Überschreiben beim Projekt-Laden temporär die globalen TTCut-Defaults. Beim Projekt-Schließen werden die Globals aus `QSettings` wiederhergestellt.

```xml
<Settings>
  <CutDirPath>/media/Daten/Video_Tmp/Filme_cut</CutDirPath>
  <CutVideoName>Film_cut</CutVideoName>
  <CutAddSuffix>false</CutAddSuffix>
  <OutputContainer>1</OutputContainer>
  <MkvCreateChapters>true</MkvCreateChapters>
  <MkvChapterInterval>5</MkvChapterInterval>
  <MuxDeleteES>true</MuxDeleteES>
  <EncoderPreset>5</EncoderPreset>
  <EncoderCrf>18</EncoderCrf>
  <EncoderProfile>2</EncoderProfile>
</Settings>
```

### Ausgabe

- **`<CutDirPath>`** — Ausgabeverzeichnis
- **`<CutVideoName>`** — Dateiname (ohne Endung)
- **`<CutAddSuffix>`** — `true`/`false`: "_cut"-Suffix anhängen

### Muxing

- **`<OutputContainer>`** — Muxer-Auswahl entsprechend des Einstellungsdialogs:
  - `0` = Mplex (MPEG-2 → MPEG-TS, nur für MPEG-2 Video)
  - `1` = libav Matroska Muxer (MKV) — Default
  - `2` = FFmpeg (MP4 bei MPEG-2, MPEG-TS bei H.264/H.265)
- **`<MkvCreateChapters>`** — `true`/`false`: Kapitelmarken erzeugen (nur bei MKV)
- **`<MkvChapterInterval>`** — Kapitel-Intervall in Minuten (nur bei MKV)
- **`<MuxDeleteES>`** — `true`/`false`: Elementary Streams nach Mux löschen

### Encoder (codec-agnostisch)

Die Werte beziehen sich auf den aktiven Codec, der sich aus dem Video-Stream-Typ ergibt (MPEG-2/H.264/H.265). Der Codec selbst wird **nicht** gespeichert. Beim Laden werden die Werte auf die codec-spezifischen Felder gemappt (`mpeg2Preset`/`mpeg2Crf`/`mpeg2Profile`, `h264*`, `h265*`).

- **`<EncoderPreset>`** — libx264/libx265-Preset-Index:
  - `0`=ultrafast, `1`=superfast, `2`=veryfast, `3`=faster, `4`=fast
  - `5`=medium, `6`=slow, `7`=slower, `8`=veryslow
  - (Für MPEG-2 nicht relevant — wird trotzdem gespeichert)
- **`<EncoderCrf>`** — CRF-Qualität (niedriger = bessere Qualität, größere Dateien)
  - Typische Werte: H.264 ~18, H.265 ~20, MPEG-2 Quantizer 2–31
- **`<EncoderProfile>`** — Profil-Index, **codec-spezifisch**:
  - **H.264**: `0`=baseline, `1`=main, `2`=high, `3`=high10, `4`=high422, `5`=high444
  - **H.265**: `0`=main, `1`=main10, `2`=main12, `3`=main422-10, `4`=main444-10
  - **MPEG-2**: wird automatisch erkannt, der Wert wird ignoriert

Alle `<Settings>`-Elemente sind optional. Fehlt ein Element, bleibt der globale Default bestehen.

## Rückwärtskompatibilität

Alle Elemente außer `<Video>` und dessen Basis-Inhalten (`<Order>`, `<Name>`, `<Cut>`) sind optional. Fehlende Elemente werden stillschweigend übergangen:

- **`.prj`-Dateien** werden weiterhin geladen — gleiche XML-Struktur, andere Endung
- **Fehlende `<Settings>`** → globale Defaults bleiben aktiv
- **Fehlende `<Language>` in `<Audio>`/`<Subtitle>`** → Sprache wird aus Dateiname (`_deu.ac3`) oder `.info`-Datei abgeleitet
- **Fehlende `<Delay>` in `<Audio>`** → Delay = 0
- **Legacy `<Marker>`-Elemente im `<Video>`-Block** werden als `ManualMarker`-StreamPoints importiert, wenn keine Top-Level-`<StreamPoint>`-Elemente vorhanden sind

## Vollständiges Beispiel

```xml
<?xml version="1.0" encoding="UTF-8"?>
<TTCut-Projectfile>
  <Version>1.0</Version>
  <Video>
    <Order>0</Order>
    <Name>/media/video/Film.264</Name>
    <Audio>
      <Order>0</Order>
      <Name>/media/video/Film_deu.ac3</Name>
      <Language>deu</Language>
    </Audio>
    <Audio>
      <Order>1</Order>
      <Name>/media/video/Film_eng.ac3</Name>
      <Language>eng</Language>
      <Delay>-25</Delay>
    </Audio>
    <Subtitle>
      <Order>0</Order>
      <Name>/media/video/Film.srt</Name>
      <Language>deu</Language>
    </Subtitle>
    <Cut>
      <Order>0</Order>
      <CutIn>20321</CutIn>
      <CutOut>42770</CutOut>
    </Cut>
    <Cut>
      <Order>1</Order>
      <CutIn>52076</CutIn>
      <CutOut>59756</CutOut>
    </Cut>
  </Video>
  <StreamPoint>
    <Frame>20321</Frame>
    <Type>BlackFrame</Type>
    <Description>Schwarzbild</Description>
    <Confidence>0.95</Confidence>
    <Duration>0.80</Duration>
  </StreamPoint>
  <LogoProfile>
    <Source>markad</Source>
    <Path>/media/video/Film.logo.pgm</Path>
  </LogoProfile>
  <Settings>
    <CutDirPath>/media/Daten/Filme_cut</CutDirPath>
    <CutVideoName>Film</CutVideoName>
    <CutAddSuffix>true</CutAddSuffix>
    <OutputContainer>1</OutputContainer>
    <MkvCreateChapters>true</MkvCreateChapters>
    <MkvChapterInterval>5</MkvChapterInterval>
    <MuxDeleteES>true</MuxDeleteES>
    <EncoderPreset>5</EncoderPreset>
    <EncoderCrf>18</EncoderCrf>
    <EncoderProfile>2</EncoderProfile>
  </Settings>
</TTCut-Projectfile>
```

---
◀ [[".info" Dateiformat|Info File Format]] | [[Home]] | [[ttcut-quality-check]] ▶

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

Enthält einen Video-Stream und alle zugehörigen Audio/Untertitel/Schnitte:

```xml
<Video>
  <Order>0</Order>
  <Name>/media/video/Film.264</Name>
  <Audio>...</Audio>
  <Subtitle>...</Subtitle>
  <Cut>...</Cut>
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
  <TrackName>Hörfilm</TrackName>
  <TrackFlags>visual-impaired</TrackFlags>
</Audio>
```

- **`<Order>`** — Reihenfolge (0-basiert). Entspricht der sichtbaren Position in der Audio-Liste zum Zeitpunkt des Speicherns; beim Laden wird genau diese Reihenfolge wiederhergestellt (eine manuelle Umsortierung überlebt also Speichern und Wiederladen)
- **`<Name>`** — Absoluter Pfad zur Audio-Datei
- **`<Language>`** — ISO 639-2/B Sprachcode (`deu`, `eng`, `fra`, ...). Optional
- **`<Delay>`** — Per-Track Audio-Delay in Millisekunden (±9999). Optional. Wird beim Audio-Schnitt als PTS-Offset angewendet; positiv = Spur spielt später (mkvmerge-Konvention). Fehlt wenn 0.
- **`<TrackName>`** — Spurname in der MKV. Optional; fehlt wenn leer
- **`<TrackFlags>`** — MKV-Kennzeichen der Spur, durch Komma getrennt: `original`, `visual-impaired`, `hearing-impaired` (bei Untertiteln statt `visual-impaired` auch `forced`). Wird immer geschrieben, leer wenn kein Kennzeichen gesetzt ist — dann ersetzt es die Vorbelegung aus der Aufnahme
- **`<Repair>`** — Geplante Tonanomalie-Reparatur auf dieser Spur (0+, siehe Abschnitt [`<Repair>`](#repair-unterblock) unten)

### `<Repair>`-Unterblock

Eine geplante Reparatur eines [[Tonanomalie-Fund|Tonanomalie-Reparatur]] auf
dieser Audiospur (0 oder mehrfach je `<Audio>`):

```xml
<Repair>
  <FrameFrom>18342</FrameFrom>
  <FrameTo>18344</FrameTo>
  <Channels>12</Channels>
  <Method>silence-fade</Method>
</Repair>
<Repair>
  <FrameFrom>30296</FrameFrom>
  <FrameTo>30297</FrameTo>
  <Channels>63</Channels>
  <Method>fade-out</Method>
  <FadeEnd>46536704</FadeEnd>
  <FadeLength>960</FadeLength>
  <Silence>522</Silence>
</Repair>
<Repair>
  <FrameFrom>96869</FrameFrom>
  <FrameTo>96870</FrameTo>
  <Channels>4</Channels>
  <Method>donor-fill</Method>
  <Donor>1</Donor>
  <HoleStart>148791635</HoleStart>
  <HoleEnd>148792446</HoleEnd>
  <DonorShift>-413</DonorShift>
  <Gain>1.4601</Gain>
  <Match>0.9986</Match>
</Repair>
```

- **`<FrameFrom>`** / **`<FrameTo>`** — AC3-Frame-Bereich (32-ms-Raster), **beide Grenzen inklusiv**
- **`<Channels>`** — Bitmaske der Kanäle: Bit 0 = FL, Bit 1 = FR, Bit 2 = C, Bit 3 = LFE, Bit 4 = SL, Bit 5 = SR (erstes Beispiel: `12` = Bit 2+3 = Center + LFE). Bei `silence-fade` die stummzuschaltenden Kanäle; bei `fade-out` die Kanäle des Markers — ausgeblendet werden immer alle
- **`<Method>`** — Reparaturverfahren: `silence-fade` (ausgewählte Kanäle stummschalten), `fade-out` (alle Kanäle vor einem Tonabbruch ausblenden) oder `donor-fill` (ein Loch aus einer zweiten Tonspur füllen). Eine Reparatur mit einem anderen Wert wird beim Laden deaktiviert
- **`<FadeEnd>`** / **`<FadeLength>`** / **`<Silence>`** — nur bei `fade-out`, alle in Samples der Tonspur (Frame *k* beginnt bei Sample *k* · 1536): die Stelle, an der der Ton auf null ist, die Länge der Ausblendung davor und die Länge der Stille danach. `<FrameFrom>`/`<FrameTo>` müssen genau die Frames sein, die diese Kurve berührt (einschließlich der 5 ms, in denen der Ton zurückkehrt); fehlen die Werte oder passen sie nicht zum Bereich, wird die Reparatur beim Laden deaktiviert
- **`<Donor>`** / **`<HoleStart>`** / **`<HoleEnd>`** / **`<DonorShift>`** / **`<Gain>`** / **`<Match>`** — nur bei `donor-fill`: die Position der Spenderspur in der Tonliste (wie `<Order>`); das Loch in Samples der Tonspur (Ende ausschließlich); die Lage desselben Tons in der Spenderspur minus seine Lage in dieser Spur, in Samples; der Pegelfaktor, einer je gefülltem Kanal; die Übereinstimmung beim Vormerken (nur Anzeige). `<Channels>` ist dabei `4` (Center) oder `3` (links und rechts). Fehlt ein Wert, passen die Werte nicht zum Frame-Bereich oder ist die Spenderspur keine Zweikanal-Spur mit 48 kHz dieses Videos, wird die Reparatur beim Laden deaktiviert.

### `<Subtitle>`-Unterblock

```xml
<Subtitle>
  <Order>0</Order>
  <Name>/media/video/Film.srt</Name>
  <Language>deu</Language>
  <Delay>120</Delay>
  <TrackName>Deutsch (Hörgeschädigte)</TrackName>
  <TrackFlags>hearing-impaired</TrackFlags>
</Subtitle>
```

- **`<Order>`** — Reihenfolge
- **`<Name>`** — Absoluter Pfad zur SRT-Datei
- **`<Language>`** — ISO 639-2/B Sprachcode. Optional
- **`<Delay>`** — Per-Track Untertitel-Delay in Millisekunden (±9999). Optional; positiv = Untertitel erscheinen später (mkvmerge-Konvention). Wirkt auf Vorschau-Overlay, Wiedergabe und Schnitt. Fehlt wenn 0.
- **`<TrackName>`** / **`<TrackFlags>`** — wie bei `<Audio>`; mögliche Kennzeichen `original`, `hearing-impaired`, `forced`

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

### Ältere `<Marker>`-Blöcke

Ältere Projektdateien können im `<Video>`-Block `<Marker>`-Einträge
enthalten. Sie werden beim Laden stillschweigend überlesen und nicht mehr
geschrieben. Manuelle Marker und VDR-Marken stehen als `<StreamPoint>`
(siehe unten).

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
- **`<Type>`** — Stream-Point-Typ: `ManualMarker`, `VDRImportMarker`, `BlackFrame`, `Silence`, `AudioChange`, `SceneChange`, `AspectChange`, `PillarboxChange`, `AudioAnomaly`, `Error`
- **`<Description>`** — Menschenlesbare Beschreibung
- **`<Confidence>`** — Confidence-Wert (0.00–1.00)
- **`<Duration>`** — Dauer in Sekunden (für zeitbasierte Punkte wie Silence)
- **`<AudioFrameFrom>`** / **`<AudioFrameTo>`** — Optional, nur bei `AudioAnomaly`: der exakte AC3-Frame-Bereich des Funds (beide Grenzen inklusiv), wie ihn der Tonanomalie-Scan ermittelt hat. Fehlen sie (Marker aus einem älteren Projekt), greift beim Öffnen des [[Reparatur-Dialogs|Tonanomalie-Reparatur]] eine Schätzung aus Video-Frame und Dauer.
- **`<AudioChannels>`** — Optional, nur bei `AudioAnomaly`: Bitmaske der Kanäle der gemeldeten Stelle (gleiche Bitfolge wie `<Channels>` in `<Repair>`) — Center und LFE bei einem Center+LFE-Störimpuls, alle Kanäle der Stelle bei „Ton bricht ab". Fehlt sie (Marker aus einem älteren Projekt), wählt der [[Reparatur-Dialog|Tonanomalie-Reparatur]] Center und LFE vor.
- **`<AnomalyKind>`** — Optional, nur bei `AudioAnomaly`: Art des Funds: `LfeBurst` (Center+LFE-Störimpuls), `LastingStop` (Ton bricht ab und bleibt weg) oder `Hole` (Loch im Ton). `AbruptStop` steht für einen Tonabbruch, dessen Form nicht festgehalten wurde. Für `Hole` und `AbruptStop` wird keine neue Reparatur angeboten. Fehlt das Element (Marker aus einem älteren Projekt), gilt der Marker als Center+LFE-Störimpuls.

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
  <MuxMode>0</MuxMode>
  <Mpeg2Target>8</Mpeg2Target>
  <AudioOnlyFormat>0</AudioOnlyFormat>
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
  - `0` = Mplex (MPEG-2 → MPEG-PS `.mpg`, nur für MPEG-2 Video)
  - `1` = libav Matroska Muxer (MKV) — Default
- **`<MkvCreateChapters>`** — `true`/`false`: Kapitelmarken erzeugen (nur bei MKV)
- **`<MkvChapterInterval>`** — Kapitel-Intervall in Minuten (nur bei MKV)
- **`<MuxDeleteES>`** — `true`/`false`: Elementary Streams nach Mux löschen
- **`<MuxMode>`** — Mux-Verarbeitung (nur bei Mplex relevant):
  - `0` = direkt muxen
  - `1` = Mux-Skript erstellen
- **`<Mpeg2Target>`** — mplex-Format-Index `0`–`8`: `0`=Generic MPEG1, `1`=VCD,
  `2`=user-rate VCD, `3`=Generic MPEG2, `4`=SVCD, `5`=user-rate SVCD,
  `6`=VCD Stills, `7`=DVD mit NAV-Sektoren, `8`=DVD
- **`<AudioOnlyFormat>`** — Format beim reinen Audio-Schnitt:
  - `0` = Original-ES (Stream-Copy, eine Datei pro Spur)
  - `1` = Matroska Audio (`.mka`, eine Multi-Track-Datei, Stream-Copy)
  - `2` = MP3 (Re-Encode, eine `.mp3` pro Spur)
  - `3` = AAC (Re-Encode, eine `.m4a` pro Spur)

### Encoder (codec-agnostisch)

Die Werte beziehen sich auf den aktiven Codec, der sich aus dem Video-Stream-Typ ergibt (MPEG-2/H.264/H.265). Der Codec selbst wird **nicht** gespeichert. Beim Laden werden die Werte direkt in die transienten Arbeitswerte des Encoders übernommen (`EncoderPreset`/`EncoderCrf`/`EncoderProfile`) und gelten so für den Codec des geladenen Streams. Die persistenten, codec-spezifischen App-Defaults aus dem Einstellungsdialog bleiben unberührt — ein Projekt überschreibt sie nicht.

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
- **Fehlende `<Delay>` in `<Audio>`/`<Subtitle>`** → Delay = 0
- **Fehlende `<TrackFlags>`** (Projekt aus einer Version vor 0.87.0) → die Vorbelegung beim Öffnen bleibt stehen (z.B. „Sehbehindert" für eine `mis`-Spur); ältere Versionen übergehen `<TrackName>`/`<TrackFlags>` beim Laden
- **`<Repair>`** wird von einer älteren TTCut-ng-Version beim Speichern kommentarlos verworfen — keine Migration; eine geplante Tonanomalie-Reparatur geht dabei verloren
- **Fehlende `<AudioFrameFrom>`/`<AudioFrameTo>`** in `<StreamPoint>` → Rückfall auf die Video-Frame/Dauer-Schätzung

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
    <MuxMode>0</MuxMode>
    <Mpeg2Target>8</Mpeg2Target>
    <AudioOnlyFormat>0</AudioOnlyFormat>
    <EncoderPreset>5</EncoderPreset>
    <EncoderCrf>18</EncoderCrf>
    <EncoderProfile>2</EncoderProfile>
  </Settings>
</TTCut-Projectfile>
```

---
◀ [[VDR Demux Workflow]] | [[Home]] | [[".info" Dateiformat|Info File Format]] ▶

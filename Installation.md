# Installation

TTCut-ng ist ein Linux-only Projekt, entwickelt und getestet auf [Siduction](https://siduction.org/) (Debian unstable/sid).

## Systemanforderungen

| | |
|---|---|
| Betriebssystem | Linux |
| Architektur | `linux-any` — der Quelltext enthält keinen architekturabhängigen Code; getestet wird ausschließlich auf x86_64 |
| Qt | 6.7+ (entwickelt gegen 6.10), C++17 |
| libav/ffmpeg | 5.1 oder neuer — genutzt wird die `AVChannelLayout`-API, die ältere Versionen nicht kennen. Entwickelt gegen 8.x |
| libmpeg2 | 0.5.1 |
| Grafik | OpenGL für die Videoausgabe (libmpv rendert in ein `QOpenGLWidget`) |

### Plattenplatz

Die elementaren Streams entsprechen in der Summe ungefähr der TS-Aufnahme, und
das Schnittergebnis kommt daneben. Bei H.264/H.265 legt der erste Klick auf
*Play* zusätzlich eine temporäre MKV über die **gesamte** Länge des Streams an
(siehe [[Wiedergabe]]). Für eine zweistündige HD-Aufnahme sollte daher grob das
Zweieinhalbfache der Aufnahmegröße frei sein.

## Abhängigkeiten (Debian/Ubuntu)

### Build-Abhängigkeiten

```bash
sudo apt install cmake ninja-build qt6-base-dev qt6-l10n-tools \
  libmpeg2-4-dev \
  libavformat-dev libavcodec-dev libavutil-dev libswscale-dev \
  libavfilter-dev libswresample-dev libmpv-dev zlib1g-dev
```

### Laufzeit-Abhängigkeiten

```bash
sudo apt install ffmpeg mjpegtools python3-numpy mkvtoolnix
```

| Paket | Zweck | Erforderlich |
|-------|-------|-------------|
| `libmpeg2-4` | MPEG-2 Decoding | Ja |
| `libavformat` / `libavcodec` / `libavutil` / `libswscale` / `libavfilter` / `libswresample` | H.264/H.265 Smart Cut, Audio-Cutting, MKV-Muxing | Ja |
| `libmpv` | Video-Vorschau mit Ton (als Bibliothek eingebunden, kein externer Prozess) | Ja |
| `zlib1g` | Komprimieren älterer Logdateien | Ja |
| `ffmpeg` (CLI) | `ffmpeg`/`ffprobe` für `ttcut-demux` (TS → ES) | Optional |
| `mjpegtools` (mplex) | MPEG-2 Multiplexing | Optional |
| `python3-numpy` | `ttcut-quality-check` | Optional |
| `mkvtoolnix` (mkvmerge) | `ttcut-quality-check`: Referenz für Bild- und A/V-Vergleich | Optional |

## Build aus Quellcode

```bash
git clone https://github.com/MINIXJR/TTCut-ng.git
cd TTCut-ng
cmake -B build -G Ninja
cmake --build build
```

Die ausführbare Datei wird als `build/ttcut-ng` erstellt.

### Full Rebuild

```bash
rm -rf build && cmake -B build -G Ninja && cmake --build build
```

## Debian-Paket

Im Repository ist ein Build-Script enthalten:

```bash
./build-package.sh
```

Das erzeugt ein `.deb`-Paket im übergeordneten Verzeichnis des Repositories:

```bash
sudo dpkg -i ../ttcut-ng_*.deb
```

Sind die Debug-Symbole (`ttcut-ng-dbgsym`) installiert, müssen beide Pakete in
einem Aufruf aktualisiert werden. Sie verlangen genau dieselbe Version, sonst
meldet `apt` danach unerfüllte Abhängigkeiten:

```bash
sudo dpkg -i ../ttcut-ng_*.deb ../ttcut-ng-dbgsym_*.deb
```

## Wayland

TTCut-ng läuft nativ unter Wayland (in-process libmpv-Render-Backend);
`QT_QPA_PLATFORM=xcb` ist nicht erforderlich.

Falls auf einem System dennoch Darstellungsprobleme auftreten, lässt sich als
Notlösung weiterhin das XCB-Backend erzwingen:

```bash
QT_QPA_PLATFORM=xcb ttcut-ng
```

---
◀ [[Home]] | [[Home]] | [[Quickstart]] ▶

# Installation

TTCut-ng ist ein Linux-only Projekt, entwickelt und getestet auf [Siduction](https://siduction.org/) (Debian unstable/sid).

## Systemanforderungen

| | |
|---|---|
| Betriebssystem | Linux |
| Architektur | `linux-any` — der Quelltext enthält keinen architekturabhängigen Code; getestet wird ausschließlich auf x86_64 |
| Qt | 5.15 (Qt 6 wird nicht unterstützt), C++17 |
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
sudo apt install cmake ninja-build qtbase5-dev qttools5-dev-tools \
  libqt5opengl5-dev libmpeg2-4-dev \
  libavformat-dev libavcodec-dev libavutil-dev libswscale-dev \
  libavfilter-dev libswresample-dev libmpv-dev
```

### Laufzeit-Abhängigkeiten

```bash
sudo apt install ffmpeg mjpegtools python3-numpy
```

| Paket | Zweck | Erforderlich |
|-------|-------|-------------|
| `libmpeg2-4` | MPEG-2 Decoding | Ja |
| `libavformat` / `libavcodec` / `libavutil` / `libswscale` / `libavfilter` / `libswresample` | H.264/H.265 Smart Cut, Audio-Cutting, MKV-Muxing | Ja |
| `libmpv` | Video-Vorschau mit Ton (als Bibliothek eingebunden, kein externer Prozess) | Ja |
| `ffmpeg` (CLI) | MP4-Ausgabecontainer | Optional |
| `mjpegtools` (mplex) | MPEG-2 Multiplexing | Optional |
| `python3-numpy` | `ttcut-quality-check` | Optional |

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

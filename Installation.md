# Installation

TTCut-ng ist ein Linux-only Projekt, entwickelt und getestet auf [Siduction](https://siduction.org/) (Debian unstable/sid).

## Abhängigkeiten (Debian/Ubuntu)

### Build-Abhängigkeiten

```bash
sudo apt install qt5-qmake qtbase5-dev libmpeg2-4-dev \
  libavformat-dev libavcodec-dev libavutil-dev libswscale-dev \
  libavfilter-dev libswresample-dev
```

### Laufzeit-Abhängigkeiten

```bash
sudo apt install ffmpeg mpv mjpegtools
```

| Paket | Zweck | Erforderlich |
|-------|-------|-------------|
| `libmpeg2-4` | MPEG-2 Decoding | Ja |
| `libavformat` / `libavcodec` / `libavutil` / `libswscale` / `libavfilter` / `libswresample` | H.264/H.265 Smart Cut, Audio-Cutting, MKV-Muxing | Ja |
| `mpv` | Video-Vorschau mit Audio | Empfohlen |
| `mjpegtools` (mplex) | MPEG-2 Multiplexing | Optional |

## Build aus Quellcode

```bash
git clone https://github.com/MINIXJR/TTCut-ng.git
cd TTCut-ng
qmake ttcut-ng.pro
make -j$(nproc)
```

Die ausführbare Datei `ttcut-ng` wird im Projektverzeichnis erstellt.

### Full Rebuild

```bash
make clean && qmake ttcut-ng.pro && make -j$(nproc)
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

Seit v0.71.0 läuft TTCut-ng nativ unter Wayland (in-process libmpv-Render-Backend).
Die früher nötige Variable `QT_QPA_PLATFORM=xcb` ist nicht mehr erforderlich.

Falls auf einem System dennoch Darstellungsprobleme auftreten, lässt sich als
Notlösung weiterhin das XCB-Backend erzwingen:

```bash
QT_QPA_PLATFORM=xcb ttcut-ng
```

---
◀ [[Home]] | [[Home]] | [[Quickstart]] ▶

# Installation

TTCut-ng ist ein Linux-only Projekt, entwickelt und getestet auf [Siduction](https://siduction.org/) (Debian unstable/sid).

## Abhängigkeiten (Debian/Ubuntu)

### Build-Abhängigkeiten

```bash
sudo apt install qt5-qmake qtbase5-dev libmpeg2-4-dev \
  libavformat-dev libavcodec-dev libavutil-dev libswscale-dev
```

### Laufzeit-Abhängigkeiten

```bash
sudo apt install ffmpeg mpv mjpegtools
```

| Paket | Zweck | Erforderlich |
|-------|-------|-------------|
| `libmpeg2-4` | MPEG-2 Decoding | Ja |
| `libavformat` / `libavcodec` / `libavutil` / `libswscale` | H.264/H.265 Smart Cut, Audio-Cutting, MKV-Muxing | Ja |
| `ffmpeg` | MP4-Output-Container (Stream-Copy) | Optional |
| `mpv` | Video-Vorschau mit Audio | Empfohlen |
| `mjpegtools` (mplex) | MPEG-2 Multiplexing | Optional |

> **Hinweis:** `mkvtoolnix` (mkvmerge) wird seit v0.60.0 **nicht** mehr benötigt. MKV-Muxing erfolgt direkt über die libav matroska muxer API.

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

TTCut-ng benötigt das XCB-Backend unter Wayland:

```bash
QT_QPA_PLATFORM=xcb ttcut-ng
```

Alternativ als Desktop-Eintrag mit `Exec=env QT_QPA_PLATFORM=xcb ttcut-ng`.

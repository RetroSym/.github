![RetroSym: native apps and tools for Symbian phones](https://raw.githubusercontent.com/RetroSym/.github/main/profile/banner.svg)

Native apps and tools for old Nokia Symbian phones: the **N79** and **N82** (S60 3rd Edition) and the **Nokia 808 PureView** (Symbian Belle).

Everything here is built on Linux with an open toolchain and tested on real phones where the repo says so. Downloads, screenshots and install guides are on **[RetroArchive](https://retrosym.github.io/RetroArchive/)**.

[![Browse RetroArchive](https://img.shields.io/badge/Browse-RetroArchive-111111?style=for-the-badge&logo=github&logoColor=white)](https://retrosym.github.io/RetroArchive/)

> **[SymbioLink](https://github.com/RetroSym/SymbioLink)**: adb and scrcpy for Symbian. `pip install symbiolink` · [Demo](https://retrosym.github.io/SymbioLink/demo.html) · [PyPI](https://pypi.org/p/symbiolink)

## Apps

| App | What it does | Phones |
|---|---|---|
| [RetroBuds](https://github.com/RetroSym/RetroBuds) | Galaxy Buds2 Pro control for old Nokia phones | N79, 808 |
| [RetroCamKey](https://github.com/RetroSym/RetroCamKey) | Use the multimedia key as a camera key: tap to focus, hold to shoot (N79, N82) | N79, N82 |
| [RetroClock](https://github.com/RetroSym/RetroClock) | Clock app for the Nokia 808: alarms with your own sound, world clock, timers, stopwatch and bedtime | 808 |
| [RetroGallery](https://github.com/RetroSym/RetroGallery) | A fast dark photo and video gallery for the Nokia 808 PureView | 808 |
| [RetroSend](https://github.com/RetroSym/RetroSend) | LocalSend for old Nokia phones | N79, 808 |
| [RetroSync](https://github.com/RetroSym/RetroSync) | Keep folders in sync between your Nokia and Android or a PC | N79, N82, 808 |
| [RetroTele](https://github.com/RetroSym/RetroTele) | Telegram client for S60v3 phones with voice calls and voice messages | N79, N82 |
| [RetroTorch](https://github.com/RetroSym/RetroTorch) | A torch for S60v3 phones: camera LED, screen and keypad light | N79, N82 |
| [RetroTube](https://github.com/RetroSym/RetroTube) | Native YouTube client for the Nokia 808 PureView, drawn by its graphics chip | 808 |
| [RetroTube-S60v3](https://github.com/RetroSym/RetroTube-S60v3) | YouTube for S60 3rd Edition phones with a keypad | N79, N82 |
| [RetroYTM](https://github.com/RetroSym/RetroYTM) | Music client for the Nokia 808 with a smooth cover flow or a classic Symbian look: your phone music, streaming and music videos | 808 |

Not every app has run on every phone listed. Each repo says what was tested and what was only run on a PC.

## Libraries and tools

- [ytm-core-cpp](https://github.com/RetroSym/ytm-core-cpp): Portable C++98 core for a music client: API parsers, JSON, HLS, ID3, romanisation
- [telegram-call-engine-c](https://github.com/RetroSym/telegram-call-engine-c): Portable C89 engine for Telegram voice and video calls
- [telegram-call7-c](https://github.com/RetroSym/telegram-call7-c): Portable C89 media plane for Telegram call library 7.0.0
- [localsend-py22](https://github.com/RetroSym/localsend-py22): LocalSend protocol v2 client and server in pure Python 2.2
- [symbian-torch-pyd](https://github.com/RetroSym/symbian-torch-pyd): torchhw: native PyS60 module for the camera LED torch and phone lights
- [symbian-s60v3-toolchain](https://github.com/RetroSym/symbian-s60v3-toolchain): Symbian C++ toolchain for S60 3rd Edition (FP2 and FP1) on modern Linux
- [symbian-dev-kit](https://github.com/RetroSym/symbian-dev-kit): Let an AI coding agent set up and use the Symbian S60 toolchain for you
- [symbian-unlock-guide](https://github.com/RetroSym/symbian-unlock-guide): Step-by-step guide to unlocking Symbian phones with EasyHackKit 2.0
- [mtproto-py22](https://github.com/RetroSym/mtproto-py22): Telegram MTProto 2.0 client library for Python 2.2 / PyS60
- [opus-symbian-s60](https://github.com/RetroSym/opus-symbian-s60): Opus 1.3.1 fixed-point for Symbian S60 3rd Edition
- [tremor-symbian-s60](https://github.com/RetroSym/tremor-symbian-s60): Tremor (integer Ogg Vorbis decoder) for Symbian S60 3rd Edition
- [symbian-s60v3-media-notes](https://github.com/RetroSym/symbian-s60v3-media-notes): Camera, H.264 and VoIP audio findings for the Nokia N79
- [pys60-toolbox](https://github.com/RetroSym/pys60-toolbox): PyS60 toolbox: memory-card install fix, Back on the right softkey, Python 2.2 checkers and Python for S60 2.0 helpers
- [s60-http-relay](https://github.com/RetroSym/s60-http-relay): Plain-HTTP relay and Python 2.2 client for phones without modern HTTPS
- [retrowa-relay](https://github.com/RetroSym/retrowa-relay): WhatsApp bridge for old phones: Node.js relay with a simple text-over-HTTP protocol
- [rs1-sync-engine](https://github.com/RetroSym/rs1-sync-engine): RetroSync sync engines: portable C++ with QR scanner, Kotlin server, protocol spec
- [retrotls-s60](https://github.com/RetroSym/retrotls-s60): TLS 1.2 HTTPS for Symbian S60 3rd Edition and Python for S60 2.0
- [belle-hswidget-gcce](https://github.com/RetroSym/belle-hswidget-gcce): Symbian Belle homescreen widgets from the S60 3rd FP2 SDK with GCCE 3.4.3
- [gallery-core-cpp](https://github.com/RetroSym/gallery-core-cpp): Portable C++98 core of a photo and video gallery: EXIF, MP4 info, library, thumbnail cache, edit maths
- [audio-decoders-cpp](https://github.com/RetroSym/audio-decoders-cpp): Portable C++98 audio decoders: FLAC, MP3, Ogg Vorbis, Opus, resampler
- [symbian3-toolchain-linux](https://github.com/RetroSym/symbian3-toolchain-linux): GCC 12.1 and the full C++17 standard library for Symbian^3 on modern Linux
- [belle-gles2-ui](https://github.com/RetroSym/belle-gles2-ui): OpenGL ES 2.0 UI painter and cover flow demo for native Symbian Belle apps
- [sticker-decoder-cpp](https://github.com/RetroSym/sticker-decoder-cpp): Telegram stickers (WebP, .tgs, .webm) to plain pictures, for Symbian^3 and PC
- [h264-symbian-s60](https://github.com/RetroSym/h264-symbian-s60): Software H.264 decoder for Symbian S60 3rd Edition, with ARMv6 routines

## Support

All of this is free and open source. If you want to help keep it going, support the work.

[![Support on Patreon](https://img.shields.io/badge/Support%20on-Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://www.patreon.com/c/manojanasuri)

## Licence

Most repos are MIT. Each repo has its own LICENSE file. Apps are unofficial hobby projects, not made or endorsed by the services they connect to.

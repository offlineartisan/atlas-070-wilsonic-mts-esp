# atlas-070-wilsonic-mts-esp

**Ratio lattice** · Remap pitches and send per-note bends.

![Atlas 070 Ratio lattice CLAP editor with Divisions, Span, Blend and Stretch controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [marcus-w-hobbs/Wilsonic-MTS-ESP](https://github.com/marcus-w-hobbs/Wilsonic-MTS-ESP) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Automates Erv Wilson's microtonal scales via MTS-ESP

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-070-wilsonic-mts-esp/releases) page:

- **Linux (`x86_64`)**: `atlas-070-wilsonic-mts-esp-linux-x86_64.clap.tar.gz` — extract `atlas-070-wilsonic-mts-esp.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-070-wilsonic-mts-esp-macos-arm64.clap.tar.gz` — extract `atlas-070-wilsonic-mts-esp.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=70 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_070_wilsonic_mts_esp.so` to `atlas-070-wilsonic-mts-esp.clap`.
On macOS, package `target/release/libatlas_070_wilsonic_mts_esp.dylib` into `atlas-070-wilsonic-mts-esp.clap/Contents/MacOS/atlas-070-wilsonic-mts-esp`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

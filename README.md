# Earshot

![Earshot — one button, even locked](docs/earshot.gif)

Lossless master-bus monitoring straight to your phone's browser over the local network.
No app. One Listen button. Lock-screen playback. One QR code.

## Status

Early design / prototype. The planned streaming path is **FLAC in HLS/fMP4 over TCP**, served by the plugin. The phone page is a single `<audio>` element with one **Listen** button, Media Session metadata, and a live waveform in the browser. The lock screen gets a static waveform cover and the system playback controls.

## Planned

- VST3 and CLAP plugin; AAX later
- QR code in the plugin, with automatic LAN interface selection
- Lossless FLAC (24-bit) over HLS/fMP4
- Lock-screen playback and Media Session controls
- Live waveform in the browser
- Phone UI: Listen only — no volume, no Mono, no Mid/Side

## License

MIT — see [LICENSE](LICENSE). Art credits are in [docs/CREDITS.md](docs/CREDITS.md).

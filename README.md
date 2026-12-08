<p align="center">
  <img src="screenshots/app-icon.png" width="128" alt="Glass Audio app icon">
</p>

<h1 align="center">Glass Audio</h1>

<p align="center">
  Nine studio audio meters on your Elgato Stream Deck — every bar, needle and trace is a piece of Liquid Glass lying on your own desktop picture.<br>
  <b>macOS · Windows (experimental) · Stream Deck, Stream Deck +</b>
</p>

<p align="center">
  <img src="screenshots/hero.png" alt="Glass Audio on a Stream Deck">
</p>

> **Coming soon to the [Elgato Marketplace](https://marketplace.elgato.com/stream-deck/plugins).** The Marketplace is the only official place to get the plugin. This repository is for news, screenshots, bug reports and ideas; the source code is not public.
>
> From the maker of [Glass for Apple Music](https://github.com/alexhensen/Glass) and [Glass Stats for Mac](https://github.com/alexhensen/GlassStatsForMac).

## Nine meters

- **Level** — stereo peak and RMS in dBFS, sample or true peak, peak hold and a CLIP lamp that waits for you.
- **VU** — needle, twin needle, bar or LED, with 0 VU at −20, −18, −14 or −12 dBFS and a peak lamp.
- **Spectrum** — 12 to 56 bars from 30 Hz to 18 kHz with peak caps.
- **Spectrogram** — frequency over time as a heat map, fast, normal or slow.
- **Waveform** — the last half second to thirty seconds, scrolling like a timeline.
- **Oscilloscope** — a triggered trace, so a steady sound stands still.
- **Stereo** — polar or Lissajous vectorscope with the L/R correlation.
- **Loudness** — EBU R128: momentary, short-term, long, integrated, max, range, true peak and PLR, against your target.
- **Key** — the musical key in note names or Camelot, with a confidence bar. It never prints a key it is guessing.

<p align="center"><img src="screenshots/nine-meters.png" alt="The nine meters"></p>

## Listen to exactly what you want

Everything your computer plays, **one output**, **one input** (a microphone, a line-in or your interface's loopback) or
**one app** — only Spotify, only the game, only the browser. **Use this source on every meter** puts one source on every
meter on every page.

A meter never moves on nothing: **QUIET**, **APP NOT RUNNING**, **MUTED**, **DEVICE NOT FOUND** or, in red,
**CAPTURE REFUSED** — and it comes back by itself once you allow it.

<p align="center"><img src="screenshots/sources.png" alt="Sources and states"></p>

## Make it yours

- **Tap** a key to reset it (peak hold, CLIP, integrated loudness, the key finder); **hold** it to switch meter.
- **Stream Deck +**: every meter on a dial. Turn to step its own setting (hold time, reference, bars, speed, span, view, reading, notation), press to reset.
- **Wide meters**: join a spectrum, spectrogram, waveform or scope across **two to eight keys** or **two to four dials**.
- **Colours**: Glass, Ice, Green, Amber, Mono, a colour taken from your desktop picture, or your own two. Alert red never changes.
- **Background**: your desktop picture, blurred and spread across the whole deck, or the built-in Aurora or Graphite.
- **Frame rate**: smooth (30), balanced (20) or eco (10 frames per second).

| | |
|---|---|
| ![Stream Deck +](screenshots/stream-deck-plus.png) | ![Wide meters](screenshots/wide-meters.png) |

## Requirements

- **macOS 13** or later, Apple silicon or Intel. Listening to the whole Mac, an output or one app needs **macOS 14.2**; an input works on every version.
- **Windows 10 or 11** — *experimental* until it has been tested on real PCs. One app needs Windows 10 version 2004 or later.
- Stream Deck app **7.6** or later. Dial actions need a Stream Deck + or + XL.

On a Mac, macOS asks once to allow **Glass Audio** to record system audio (System Settings → Privacy & Security →
Screen & System Audio Recording), and for an input, to use the microphone. The meters hear the sound before the volume
slider, so turning your Mac down does not move them. On Windows the volume slider can be compensated (on by default).

**A DAW on ASIO?** Windows never hears ASIO. Point a meter at your interface's hardware loopback as **One input**.

## Reporting a bug or suggesting an idea

Use **[Issues → New issue](https://github.com/alexhensen/GlassAudioMeters/issues/new/choose)** and pick *Bug report* or *Feature request*. For bugs, please include your computer, OS version, Stream Deck model and the plugin log:

- macOS: `~/Library/Logs/ElgatoStreamDeck/com.alexhensen.glassaudio0.log`
- Windows: `%appdata%\Elgato\StreamDeck\logs\com.alexhensen.glassaudio0.log`

Please don't post personal information in logs or screenshots.

## Privacy

Audio is analysed on your computer, only while a meter is on your deck, and never recorded, stored or sent anywhere.
The plugin makes no network connections and collects no data. Your desktop picture is only used to draw the background
on your own Stream Deck.

---

Mac and macOS are trademarks of Apple Inc. Windows is a trademark of Microsoft Corporation. Camelot is a trademark of
Mixed In Key LLC. Stream Deck and Elgato are trademarks of Corsair Memory, Inc. Glass Audio is an independent project,
not affiliated with any of them.

© 2026 Alex Hensen. Made with love, late nights and a bit of AI.

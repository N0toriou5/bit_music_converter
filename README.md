# 8 Bit Music Coverter

A lightweight Flask web application that transforms `.MP3` and `.FLAC` audio files into retro 8-bit chiptune tracks. It supports two distinct DSP engines: a fast **Bitcrusher/Downsampler** and a full **NES Ricoh 2A03 3-Channel Synthesizer**.

## Features

- **Two Conversion Modes:**
  - **Bitcrush + Downsampling:** Applies mono downmixing, sample-and-hold decimation, and amplitude quantization for an instant lo-fi 8-bit texture.
  - **NES 2A03 3-Channel Synth:** Uses Harmonic-Percussive Source Separation (HPSS) and pYIN pitch tracking to resynthesize your track across three classic NES channels:
    1. **Pulse Channel (Lead):** Quantized square wave with selectable duty cycle (`12.5%`, `25%`, `50%`).
    2. **Triangle Channel (Bass):** 4-bit quantized triangle wave with hard gating.
    3. **Noise Channel (Drums):** Stepped white noise driven by the percussive envelope.
- **Non-Blocking Background Processing:** Heavy DSP jobs run in background threads with real-time progress polling in the browser.
- **Built-in Audio Player:** Preview the converted track directly in the browser before downloading.

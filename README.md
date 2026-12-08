# smt2026

Three single-page tools for hearing and seeing sine waves and harmonics. Each file is plain HTML and runs in a browser, with no build step.

Open [index.html](index.html) locally, or, once GitHub Pages is enabled, [pvankranenburg.github.io/smt2026](https://pvankranenburg.github.io/smt2026/).

## Partial Volume Mixer

[harmonics_withgraph_detune.html](harmonics_withgraph_detune.html)

One tone, with a fundamental and ten overtones. The base frequency starts at A3 (220 Hz) and can be changed. Each partial has its own amplitude, detune, and on/off switch. The graph draws the sum.

## Dual Tone Harmonic Mixer

[harmonics_twotones_withgraph_detune_cents_switch.html](harmonics_twotones_withgraph_detune_cents_switch.html)

Two tones at once, starting a perfect fifth apart (220 Hz and 330 Hz). Each tone has its own base frequency, master volume, and harmonic series. Frequencies can be edited in hertz or in cents.

## Sinusoid

[sinusoid.html](sinusoid.html)

One sine wave, for the shape y(t) = A sin(2πft + φ). Sliders set frequency, period, phase, and amplitude. The graph shows the first 20 milliseconds, and the same wave can be played.

Sound on every page starts only after you turn it on.

## License

MIT. Copyright 2025 Peter van Kranenburg. See [LICENSE.md](LICENSE.md).

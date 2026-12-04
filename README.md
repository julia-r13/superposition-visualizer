# Superposition Visualizer

A browser-based audio visualizer that shows the physics inside a violin note. It runs a Fast Fourier Transform (FFT) on live microphone input or an audio file and draws:

- the harmonics of the note as standing waves on a string
- a scrolling spectrogram of frequency over time

**Live demo:** [julia-r13.github.io/superposition-visualizer](https://julia-r13.github.io/superposition-visualizer/) (Chrome or Edge). Allow microphone access, or load an audio file.

## The physics

Every note a violin plays is a superposition of a fundamental frequency and its harmonics (whole-number multiples of the fundamental). The FFT splits that sound back into its parts.

The FFT window size controls a tradeoff:

- a long window gives sharp frequency peaks but blurs when notes start and stop
- a short window gives sharp timing but wide, blurry peaks

This is the time-frequency uncertainty relation, Δt · Δf ≈ 1. It has the same mathematical form as the Heisenberg uncertainty principle, Δx · Δp ≥ ħ/2, because position and momentum are also related by a Fourier transform.

The window selector in the toolbar lets you switch between 512 and 16384 samples (about 10.7 ms to 341 ms) and see the tradeoff happen.

## Features

- Live microphone or audio file input
- Adjustable FFT window size
- String selection (G, D, A, E) or automatic pitch following
- Recording of the visualizer output

## Context

Built for a quantum physics and art course at the University of Maryland (Fall 2026). It was paired with *Superposition Suite*, a three-movement piece for two violins:

1. **Modes:** natural harmonics
2. **Motion:** fast passages that show the timing side of the tradeoff
3. **Resolution:** beat frequencies (3 Hz and 6 Hz) that a long window can separate and a short window cannot

## Tech

Plain HTML, CSS and JavaScript in one file, using the Web Audio API (`AnalyserNode`) and the Canvas API. There's nothing to install and no build step.

## Author

Julia Dykes, B.S. Physics, University of Maryland

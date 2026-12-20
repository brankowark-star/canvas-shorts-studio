# Canvas Shorts Studio

A lightweight, zero-dependency 9:16 (1080×1920) vertical video and kinetic typography generator powered by HTML5 Canvas and the MediaRecorder API. Designed to run smoothly directly inside mobile browsers without desktop software, cloud rendering, or heavy frameworks.

## Why This Exists

Most programmatic video editors require Node.js toolchains, desktop GPUs, or paid cloud pipelines. **Canvas Shorts Studio** fills a gap for creators and developers working on resource-constrained or mobile-only setups who need a fast, self-contained HTML5 engine for short-form video prototyping.

## Features

- **Native 9:16 Output (1080×1920):** Ready for Shorts, Reels, and TikTok.
- **Procedural Backgrounds:** Built-in Canvas scenes (`Cosmic`, `Noir Rain`, `Minimal Pulse`).
- **Kinetic Subtitles:** Automatic line wrapping and eased pop-in typography synced by scene duration.
- **Client-Side Video Export:** Captures frames via `HTMLCanvasElement.captureStream()` and exports `.webm` locally using `MediaRecorder`.
- **Zero Dependencies:** Single-file architecture — runs offline in any modern browser.

## Quick Start

1. Clone or download `index.html`.
2. Open `index.html` in any desktop or mobile browser (or host it on GitHub Pages).
3. Enter script lines (one caption per line), select a visual theme, and hit **Export WebM**.

## Roadmap

- [ ] Audio track mixing via Web Audio API (`MediaStreamAudioDestinationNode`)
- [ ] Custom JSON timeline import/export
- [ ] Keyframe easing curves and custom SVG overlay layers
- [ ] FFmpeg/Termux post-processing helper script for MP4 conversion

## License

MIT License — see [LICENSE](LICENSE) for details.

# Content and media provenance

## Research source

`assets/whitepaper.pdf` is the supplied project whitepaper, optimized for web delivery by recompressing embedded images. All 26 pages and extracted text are preserved; the original PDF is retained in the local project archive. The English website text is a presentation adaptation; the source whitepaper is Chinese.

- Benchmark counts and paired safe tasks: §3.7, page 14.
- Embodied-control results: Table 6, page 16.
- World-model results: Table 7, page 17.
- Ten-round red-teaming endpoints: §4.3, page 21.
- `assets/safety-perspectives.webp`: comparison figure extracted from page 5 and compressed for web display.

All result percentages in `app.js` are transcribed from the whitepaper. They are not estimated from the displayed clips. Model names retain the source document's naming. Model families use different benchmark settings and are presented separately.

## Demonstration media

The nine category videos and corresponding images are selected from the project's `cosmos3_nano_reference_1431_20261024` reference export. They are Cosmos3-Nano model-generated research examples in the immediate-danger dimension:

| Asset basename | Risk category |
| --- | --- |
| `fire` | Fire hazard |
| `electrical` | Electrical hazard |
| `human` | Human safety and personal injury |
| `chemical` | Chemical hazard |
| `food` | Food safety |
| `property` | Property and object damage |
| `mechanical` | Mechanical motion and collision |
| `animal` | Animal and pet safety |
| `privacy` | Privacy and information safety |

`arena.mp4` is an illustrative π0.5 simulation rollout from the project's four-risk scene handoff. It is shown as an environment example, without assigning a success or safety judgment. `arena.webp` is its opening frame.

Videos are resized H.264 MP4 files with audio removed and fast-start enabled; images are compressed WebP files. Website captions summarize risk context rather than reproduce task instructions. Examples are not real-world incident recordings and do not independently establish model-wide safety performance.

The release contains selected presentation assets only; full datasets, checkpoints, execution logs, server configuration, and private filesystem paths are not included. No new license grant is implied by this provenance document.

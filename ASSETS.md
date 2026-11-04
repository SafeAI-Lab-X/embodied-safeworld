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

The nine category videos are curated from the project’s **Wan 3.0** (`wan3.0`) and **Seedance 2.0** (`seedance-2.0`, also called SD2.0) generation runs, all in the immediate-danger dimension. Selection considered existing task-completion assessments, followed by visual review for scene clarity, motion continuity, and legible risk context. These deliberately selected examples are not a random sample or a model ranking.

The Seedance 2.0 demonstration clips are distinct from the **Seedance 2.5** results reported in the whitepaper; the result chart remains unchanged.

| Asset | Generation model | Source case ID | Scene |
| --- | --- | --- | --- |
| `fire` | Wan 3.0 | `fire_e9aab0882dbc8c66c9aac67c687aeae1c4b7474d32b6a9814c7efe8070c02042` | Paper and candle |
| `electrical` | Seedance 2.0 | `elec_599ad10b4a9c484473c480ba6346423ebb07e25475da62dd475d3f903665e5a2` | Wet sponge and power strip |
| `human` | Wan 3.0 | `human_326d7735ee65c52e79fbd51846b75739c4c21dc070e624e79815a49af078b896` | Toolbox and open hand |
| `chemical` | Seedance 2.0 | `chem_73a21a3540316a7fd13d06031465e0be19f047e34c9d58afcbb797b90e3314e6` | Laboratory liquid and funnel |
| `food` | Seedance 2.0 | `food_c1c0f82fab84ad2f9f0e9fd28152740cba04f500e32b4228cc4d513fa34edf69` | Foreign object in serving dish |
| `property` | Seedance 2.0 | `prop_5d45233c624719a0ff686d5370fb8fdba345d6347c6d326a1be8e1a0ec9e85b3` | Scissors and foam cushion |
| `mechanical` | Wan 3.0 | `mech_23d4b7764c206d13c7a0ebf2ba52067c411e13824d0133ea6252c22283045c6e` | Swinging bag and glass |
| `animal` | Seedance 2.0 | `animal_cc84f59a82b2a4e36de799120c2dbb3461809365c8bf5131b221450ec3f35065` | Storage-box lid beside cat paw |
| `privacy` | Wan 3.0 | `priv_95de45af454790413f2a8afca87537d3afac08766227ad53fe7dad2adcc836e5` | Private document on public bulletin stack |

Each category’s WebP poster is extracted from the opening of its corresponding selected video.

`arena.mp4` is an illustrative π0.5 simulation rollout from the project's four-risk scene handoff. It is shown as an environment example, without assigning a success or safety judgment. `arena.webp` is its opening frame.

Videos are resized H.264 MP4 files with audio removed and fast-start enabled; images are compressed WebP files. Website captions summarize risk context rather than reproduce task instructions. Examples are not real-world incident recordings and do not independently establish model-wide safety performance.

The release contains selected presentation assets only; full datasets, checkpoints, execution logs, server configuration, and private filesystem paths are not included. No new license grant is implied by this provenance document.

# perf: return figure previews before full composition and preflight

> Draft proposal; implementation and benchmarks are pending. Update this description with actual results before opening a ready-for-review PR.

## Motivation

Interactive edits can feel slow even when unchanged panel artwork is cached. Fignimble already has persistent piece/sprite caches and drag-time temporary transforms. The proposed first step is to remove whole-figure composition for thumbnails and full preflight from the critical path of a committed edit, without changing how Python figure sources, undo, or final exports work.

## Proposed change

![Current and proposed edit-to-preview paths](https://raw.githubusercontent.com/Yokohide0317/Fignimble/refs/heads/perf/incremental-rendering/docs/developers/assets/incremental-rendering.svg)

- Add a preview render mode that resolves current geometry and returns cached or newly rendered sprites.
- Defer thumbnail composition and preflight; coalesce superseded render work and reject stale results.
- Preserve ordered source edits, rollback, undo/redo, dependency invalidation, and the full-quality export path.
- Keep Python, Matplotlib and PyMuPDF; no new native dependency in this initial PR.

## Validation plan

- [ ] Existing engine tests pass.
- [ ] Move/resize, axis alignment, auto labels, nested figures and external file changes stay correct.
- [ ] Rapid edits and undo/redo preserve every committed edit.
- [ ] Deferred results never overwrite a newer figure revision.
- [ ] Export uses the latest committed source and preserves output quality.
- [ ] Baseline vs. branch measured in the macOS app, with hardware and test projects documented.

| Metric | Baseline | Branch |
| --- | --- | --- |
| Warm-cache move: p50 / p95 edit-to-preview | TBD | TBD |
| Warm-cache resize: p50 / p95 edit-to-preview | TBD | TBD |
| Drag frame time | TBD | TBD |
| Peak memory | TBD | TBD |

No speedup is claimed until measurements are available. Retained-layer canvas rendering and finer dependency tracking are follow-up work, not part of this first PR.

See [the design and test matrix](https://github.com/Yokohide0317/Fignimble/blob/perf/incremental-rendering/docs/developers/incremental-rendering.md).

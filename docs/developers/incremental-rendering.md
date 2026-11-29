# Incremental preview rendering (proposal)

Status: design only. No implementation or performance measurements yet.

![Current and proposed edit paths](assets/incremental-rendering.svg)

## Motivation

A small change to a figure can be followed by noticeable UI latency. The app already uses temporary sprite transforms during dragging, and the renderer already caches panel PDFs and sprites. This proposal targets the remaining work on the committed-edit path rather than replacing Python or Matplotlib.

Baseline inspected: upstream `main` at [`54fb02f`](https://github.com/pachterlab/Fignimble/tree/54fb02fe5140d84ab2cd08d936c8e366a3690380). Verify against the branch tip before implementing.

- `CanvasView.swift` (`mouseDragged`, `endDrag`, `draw`): temporary geometry is drawn while dragging; a source-edit request is sent when the drag ends. Drawing still iterates over visible elements.
- `MainController.swift` (`enqueue`, `edit`, `apply`): committed edits are serialized, and the result refreshes multiple UI components.
- `core.py` (`Session.edit`, `_after`, `render`): edits patch Python source, preserve undo, and return a render result. Background thumbnails share the renderer lock.
- `render.py` (`Renderer.render`, `_panel_base`, `sprite`): panel PDFs and sprites already have cache keys; a normal render additionally composes the complete figure, generates a thumbnail and performs preflight.

## Phase 0 — Measure before changing behavior

Instrument using `time.perf_counter()` (Python) and signposts / Instruments (Swift). Keep instrumentation opt-in and avoid logging user data. Measure queue wait, source patch, project fingerprint, panel cache hits/misses, piece construction, PDF composition, sprites, thumbnail, preflight, RPC and UI application. Record hardware, macOS, version, project size, plot type, and warm/cold cache.

## Phase 1 — Preview first (initial PR)

1. Add explicit `preview` and `full` render modes; default existing callers to full to retain CLI and protocol behavior. The preview returns the usual geometry, labels, errors and sprites, but marks the thumbnail/preflight as pending rather than replacing prior values with misleading empty values.
2. Pass the mode through `worker.py`, `core.py` and `rpc.py`. Include mode, render revision and resolution in cache/reuse decisions. A preview result must never satisfy a full-quality request.
3. Change the GUI's committed-edit path to return a preview promptly. Keep ordered source writes, edit validation, undo and rollback behavior. Continue resolving figure code and dependent pieces; do not pretend that arbitrary Python is a static scene graph.
4. Schedule thumbnail and preflight for the latest revision after idle (start with a tunable 250–500 ms debounce). Ensure a running deferred job does not starve interactive work; measure contention, then use a lower-priority separate worker if needed, with isolated or concurrency-safe cache output. Keep source edits ordered; coalesce only superseded render jobs, and discard stale results based on project identity, figure, revision, dark mode and resolution. Display pending quality checks clearly.
5. Preserve the existing full-quality export path. Flush pending source edits before exporting, and run a fresh full render/check for the latest committed state when needed.

A pure translation can normally reuse the same panel image because its base cache key excludes position. Moving a panel may change reading-order labels, attached annotations, or axis-alignment groups. These dependencies must still be resolved. Resizing, recoloring, changing data/style, or external Python edits can invalidate the relevant content and dependent pieces. On uncertainty, fall back to a full render.

## Later phases (separate PRs)

- Replace whole-canvas redraws with retained per-element CALayers or dirty-region rendering, keeping z-order, clipping, hit testing, overlays, dark/color-vision preview, and zoom behavior correct.
- Narrow broad file fingerprints only when dependency discovery is sound; use a conservative fallback for arbitrary Python I/O and external dependencies.
- Consider background render isolation, memory limits, or worker parallelism only after profiling. Rust is not a prerequisite.

## Validation

| Scenario | Expected behavior |
| --- | --- |
| Translate a warm-cache panel | Existing piece/sprite reused where valid; preview available before deferred work |
| Resize a panel | Recompute affected panel and axis-aligned dependencies |
| Move across reading order | Labels, attached annotations and layout remain correct |
| Rapid edits, undo/redo | No dropped source edits; final preview matches source; no stale results |
| External source/data/style edits | Latest revision invalidates affected content; conservative fallback |
| Switch figure, zoom, dark mode, close project | Old deferred results cannot overwrite active view |
| Invalid source or failed edit | Existing error/rollback behavior preserved |
| Export PDF/PNG | Latest committed edit included; vector text and full-quality output retained |
| Background thumbnail activity | Interactive latency measured under contention |

Run the existing engine suite (`PYTHONPATH=engine python -m pytest tests`) and add targeted tests for modes, invalidation, stale results, undo and export. Test on macOS in the real app. Compare baseline and branch on `examples/demo` plus a representative large multi-panel figure (without private data). Report median and p95 edit-to-preview time for repeated warm-cache moves/resizes; report drag frame time, memory and cold-cache runs separately. Proposed UI target: responsive interaction with a 60 fps / 16.7 ms frame budget, not a claimed result. Compare rendered pixels, bounds, labels and fonts as appropriate rather than assuming PDFs are byte-identical.

# Fignimble performance PR preparation

Development branch: `perf/incremental-rendering`. The first phase targets preview-first rendering, not a Rust rewrite.

1. Read [the design and validation plan](incremental-rendering.md).
2. Create a local checkout of the fork and check out this branch.
3. Instrument baseline performance before implementing the preview/full split. Preserve the existing source-edit, undo and full export behavior.
4. Run existing and new tests, then measure the branch on macOS with the same projects and hardware as the baseline.
5. Copy the [draft PR text](incremental-rendering-pr.md), including the SVG illustration, into the eventual upstream PR. Update the actual test and benchmark results first. The PR draft and this preparation note are working material; omit or remove them from the eventual implementation diff if appropriate.

No implementation, tests, benchmarks or upstream PR are included in this preparation commit.

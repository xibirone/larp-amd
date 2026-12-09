# Performance profiling

The release and `diag` builds leave the Tracy client out. A `tracy` build adds
CPU zones, frame marks, plots and thread names; the layer's zones are already
in the code (`larp_tracy`), so no source change is needed.

## Capture a run

1. Get `tracy-capture.exe` matching the `tracy-client` version in
   `Cargo.lock` from the Tracy releases; it is not installed by the script.
2. Run:

   ```powershell
   .\scripts\tracy-capture.ps1 -Title 'D:\Games\Title\game.exe' -Out .\baseline.tracy
   ```

   The script builds `target\tracy\larp.exe` (`--profile tracy -p larp
   --features tracy`), starts the capture, runs `larp run <exe> --execute`
   and stops the capture when the game exits. `-SkipBuild` reuses an existing
   binary, `-Seconds N` caps the capture, and `-TitleArgs` passes arguments
   to the title.

## What to capture

- **Menu / idle**: input polling and per-frame overhead.
- **Level load / streaming**: DirectStorage, shader compilation, pipeline
  creation.
- **Gameplay**: draws, submissions, copies, render-target changes.
- **Respawn / upscaler change**: caches and render targets rebuilt.

Use the same save, route, settings and duration for before/after captures.
Discard the first run after a shader-cache invalidation: it compiles instead
of playing.

## Reading a capture

- Frame time is the headline; the zones name where it goes.
- Shader cache: `cache: look up`. Translation runs on worker threads, but a
  draw waits for its pipeline, so a cold shader shows up as a hitch.
- GPU submission: per-copy and per-step zones. Watch the submitting thread,
  not the GPU.
- Input: poll-thread zones, compared with the title's reading calls.

Keep captures outside the repository.

## Candidates from the first review

A five-agent read-only review of this tree ranked the items below. These were
fixed in `perf/mechanical-wins`:

| Fixed | Where |
|---|---|
| TLS load scan tested every byte | `crates/larp-loader/src/tls.rs` |
| Relocation scan rebuilt a decoder per candidate byte | `crates/larp-loader/src/relocate.rs` |
| Cached image re-read and image copy on every launch | `crates/larp-loader/src/windows.rs`, `prepare.rs` |
| MD5 constants computed with `sin()` per block | `crates/larp-shader/src/emit/container.rs` |
| Input telemetry ran in release | `crates/larp-hle/src/modules/gameinput.rs` |
| Pipeline blob names read once (`on_disk` is a memory lookup, not a `metadata` call per listed pipeline) | `crates/larp-gpu/src/pipeline/blobs.rs` (`PRESENT`) |
| Unchanged render-target sets are not rebuilt or re-recorded | `crates/larp-gpu/src/draw.rs` (`set_targets`, `RtvRecord::same`) |
| Refreshes end by an epoch increment, not a set clear per copy | `crates/larp-gpu/src/host.rs` (`Deferred::refreshed`) |

Still candidates (measure before changing):

| Candidate | Where |
|---|---|
| Two global mutexes per title buffer copy (~14k/frame in the authors' run) | `crates/larp-gpu/src/host.rs`, `watch.rs`, `texevents.rs` |
| Global `Mutex` per stage in `memory::ready` | `crates/larp-gpu/src/memory.rs` |
| 247 `GetAsyncKeyState` calls per 8 ms poll | `crates/larp-hle/src/modules/gameinput.rs` |
| Per-instruction `String` and `Vec` churn in shader lowering | `crates/larp-shader/src/emit/shader.rs` |

Measured on 2026-12-08 (RX 7800 XT, Series S, 4K FSR performance): after the
blob index the hold was 6.9 s for 4,174 drawn+dispatched, with 0 logged
pipeline waits and 0 stalls; the game ran 30 fps at 7,384 draws. The remaining
stutter source is the background pipeline compile; `LARP_PRELOAD=1` finishes
those in one run so the next start is warm.

## Before a release

The build warns when `crates/larp-shader/translation-manifest.txt` is not for
the current sources. Regenerate it with a corpus from a played run first:

```text
set LARP_CHECK_CORPUS=<cache folder>\pipelines\created-shaders.bin
cargo test -p larp-gpu --release --lib shader_manifest::translation_manifest -- --ignored --nocapture
```

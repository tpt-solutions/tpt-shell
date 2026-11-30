# Compatibility report

> **Filled in from CI run 113, not yet on the docs site.** The results below come from the conformance
> jobs on master at 86ab41c. The docs site is not published (O5), so this page is only in the repository.
> Where a cell is "not confirmed", the platform's status is in [Platform notes](platform-notes.md).

## What the report covers

The report lists each conformance check, and the result on each platform. The checks come from the
conformance suite in `conformance/`:

- IPC round trip
- large blobs
- streams and backpressure
- custom protocol
- content security policy
- navigation policy
- theme injection
- snapshot
- drag regions
- DPI

A check that needs a backend which is not built reports as pending. Pending is not a pass.

## Run details

| Field | Value |
|---|---|
| tpt-shell version or commit | 86ab41c (CI run 113, `ci` on master, 2026-11-30). Windows was also run locally on 2026-12-01 |
| Date of run | 2026-11-30 (CI), 2026-12-01 (local Windows) |
| Windows build and WebView2 runtime version | _to fill_ |
| macOS version and WKWebView | _to fill_ |
| Linux distribution and WebKitGTK version | _to fill_ |
| Hardware used | _to fill_ (CI runners only, per decision O6) |
| Rust toolchain | _to fill_ (MSRV 1.90) |

## Results

| Check | Windows (WebView2) | macOS (WKWebView) | Linux, GTK 4 under Xvfb (WebKitGTK) | Linux, Wayland (WebKitGTK) |
|---|---|---|---|---|
| IPC round trip | pass | pass | not confirmed | no result |
| Large blobs | pass | pass | not confirmed | no result |
| Streams and backpressure | pass | pass | not confirmed | no result |
| Custom protocol | pass | pass | not confirmed | no result |
| Content security policy | pass | pass | not confirmed | no result |
| Navigation policy | pass | pass | not confirmed | no result |
| Theme injection | pass | pass | not confirmed | no result |
| Snapshot | pass | pass | not confirmed | no result |
| Drag regions | pass | pass | not confirmed | no result |
| DPI | pass | pass | not confirmed | no result |

Each cell is one of: pass, fail, pending (backend not built), skipped (the check could not run in its
session), not confirmed (the job's result is known, but the per-check output was not read), no result
(the job ran but the checks were not recorded as a result), or not run.

How the cells were established:

- **Windows: pass.** The local run on 2026-12-01 passed all ten checks with `TPT_CONFORMANCE_REQUIRE_PASS=1`
  and the vendored WebView2 loader. CI run 113's `conformance (windows-latest)` job also has the gate on
  and succeeded, so all ten passed there too.
- **macOS: pass.** The CI `conformance (macos-latest)` job has the gate on
  (`TPT_CONFORMANCE_REQUIRE_PASS`) and succeeded in run 113. The suite fails when any check is not a pass,
  so a green job means all ten passed. The per-check output is in the job's artifact, which was not read.
- **Linux, GTK 4 under Xvfb: not confirmed.** The `conformance (ubuntu-latest)` job succeeded in run 113,
  but it does not set the gate, so a green job does not show that every check passed. The per-check output
  was not read. The row stays unconfirmed until either the gate is turned on for Linux and the job passes, or
  the artifact is read.
- **Linux, Wayland: no result.** See the first known gap.

The Linux row labelled "Xvfb" is the `conformance` job, which does not say whether it ran GTK 3 or GTK 4;
the job installs the GTK 4 runtime.

Round-trip and blob numbers in the report are per-run measurements on CI runners, not benchmarks. The
budget figures are in [BENCHMARKS.md](../../BENCHMARKS.md).

## Known gaps

- **Wayland: no result.** The `conformance-wayland` job installed Weston but not the GTK or WebKit
  runtime libraries, so all ten checks were skipped and the job still passed (it is `continue-on-error`).
  The job now installs `libgtk-4-1` and `libwebkitgtk-6.0-4`. Run 113's `conformance-wayland` job
  succeeded, but its per-check output was not read, so the checks may still be skipped.
  Todo: M5, "Done: Linux passes the conformance suite with parity (both adapters)".
- **Blob throughput on the message path is below the 50 MB/s budget** on all three platforms: Windows
  24.2 MB/s, macOS 44.8 MB/s, Linux 42.5 MB/s (median of eight 4 MiB transfers). The URL path is above it: 87.4 MB/s for a
  stored blob on Windows, which is the production path in [BENCHMARKS.md](../../BENCHMARKS.md). On Linux
  and macOS the URL-path figure (199.7 MB/s) is the app origin's asset path, not the facade blob store,
  which those platforms do not use yet. Todo: M1 and M12 benchmark items.
- **Drag and window moves are not measured.** Drag regions pass as layout and, on Linux and macOS, as a
  window-move request. Whether the window actually moves is not measured (no window manager under Xvfb).

## How to read this report

- A pass on Windows does not show a pass on macOS or Linux.
- A cross-compiled build is not a run. Only a row marked as run on that platform counts.
- The report does not measure performance. The benchmarks are in `BENCHMARKS.md`.

# Compatibility report

> **Template. Not published.** This page is a template for the published compatibility report
> (todo M4, M5 and M11). It is filled in by the publish step, from the conformance run on each
> platform. Until then, the status of each platform is in [Platform notes](platform-notes.md).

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
| tpt-shell version or commit | 5016d37 (CI run 46259153947, `ci` run 107, scheduled) |
| Date of run | 2026-11-29 |
| Windows build and WebView2 runtime version | _to fill_ |
| macOS version and WKWebView | _to fill_ |
| Linux distribution and WebKitGTK version | _to fill_ |
| Hardware used | _to fill_ (CI runners only, per decision O6) |
| Rust toolchain | _to fill_ (MSRV 1.90) |

## Results

| Check | Windows (WebView2) | macOS (WKWebView) | Linux, GTK 4 under Xvfb (WebKitGTK) | Linux, Wayland (WebKitGTK) |
|---|---|---|---|---|
| IPC round trip | pass | pass | pass | skipped |
| Large blobs | pass | pass | pass | skipped |
| Streams and backpressure | pass | pass | pass | skipped |
| Custom protocol | pass | pass | pass | skipped |
| Content security policy | pass | pass | pass | skipped |
| Navigation policy | pass | pass | pass | skipped |
| Theme injection | pass | pass | pass | skipped |
| Snapshot | pass | pass | pass | skipped |
| Drag regions | pass | pass | pass | skipped |
| DPI | pass | pass | pass | skipped |

Each cell is one of: pass, fail, pending (backend not built), skipped (the check could not run in its
session), or not run. Every row of the Wayland column is skipped for the same reason, given below.

Source: the `conformance-*` artifacts and `compatibility-report` artifact of CI run 46259153947, as
produced by the `conformance-report` tool. The Linux row labelled "Xvfb" is the `conformance` job, which
does not say whether it ran GTK 3 or GTK 4; the job installs the GTK 4 runtime.

Round-trip and blob numbers in the report are per-run measurements on CI runners, not benchmarks. The
budget figures are in [BENCHMARKS.md](../../BENCHMARKS.md).

## Known gaps

- **Wayland: no result.** The `conformance-wayland` job installed Weston but not the GTK or WebKit
  runtime libraries, so all ten checks were skipped and the job still passed (it is `continue-on-error`).
  The job now installs `libgtk-4-1` and `libwebkitgtk-6.0-4`. The fix is not yet verified by a run.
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

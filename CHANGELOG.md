# Changelog

All notable changes to tpt-shell are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The project will follow Semantic Versioning from v1.0.0.

## [Unreleased]

### Changed
- Contributions are accepted as issues only. Pull requests are not taken.
- Quickstart: the hello example takes the x64 `WebView2Loader.dll` as its argument. `App::loader` is optional, and without it the app looks for the DLL beside the program. The CLI section shows `tpt-shell new`, `run` and `dev`.
- Build: the README asks for Rust 1.90 or later, and for `cargo-deny` to run `cargo deny check`.
- Quickstart: the example takes the vendored `redist/win-x64/WebView2Loader.dll`, and `tpt-shell run` copies the loader beside the program, so no manual copy is needed.
- Build: release builds keep PDB symbols, and the reproducible-build flags are passed in `CARGO_ENCODED_RUSTFLAGS`.

### Added
- `WindowBackend::scale_factor` returns the window's scale factor. Windows and GTK implement it; other backends answer `Unsupported`.
- Conformance: streams with credit-based back-pressure (checked over the platform message channel), snapshot, drag regions (the drag boxes and their rectangles; the window move is not measured) and DPI, on Windows. On Linux: streams, DPI, theme injection, the blob-URL read and drag regions (a press on a drag box starts a window move on GTK 3 and GTK 4).
- macOS: `MacBackend` has an event loop: `run_until`, `run_until_quit` and a cross-thread `MacProxy`. Scale factor, theme injection and drag regions are written. The conformance suite runs on the main thread on every OS, and all ten checks are wired for macOS and Linux through the shared checks.
- Drag-region helpers moved to `tpt_shell_core::drag`, shared by the GTK and macOS backends.
- Linux (GTK 3): the app opens the windows it declares and loads each page from the app origin. Page messages reach the command router, and page titles are read. Partial: run in the CI adapter jobs, not on a desktop.
- Linux: a tray icon through the StatusNotifier service (feature `dbus`), without a menu.
- Windows backend: frameless, always-on-top, parent/child, modal and transparent windows, built and tested in the backend. The facade's `Window` does not expose them yet.
- Replay: format version 3 records agent calls as `agent_call` events. Typed text and followed URLs are not copied.
- Error codes `TS0306` to `TS0308` are registered: an ambiguous element, a recording that is not loaded, and a refused timeline seek.

### Changed (CI)
- Conformance on Windows is a gate: a pending or skipped check fails the job (`TPT_CONFORMANCE_REQUIRE_PASS`).

### Fixed
- Job events are delivered only to the window that started the job.
- UI Automation reads of a new window retry instead of failing with `E_FAIL`.
- Linux: `app://` requests get a real response.

### Removed
- `CODE_OF_CONDUCT.md`.

### Added
- Windows: per-monitor placement. `Window::on_monitor(index)` and `Window::on_each_monitor()` open windows on chosen monitors, and a signed kiosk config can set `"monitors": "each"` for one full-screen window per monitor.
- Windows: `Window::profile(...)` keeps a window's data in a named or ephemeral profile folder. Consent answers are kept per profile.
- Windows: `App::menu_bar(...)` gives every top-level window a menu bar. A pick reports the command's id.
- Windows: `Window::hidden()` creates a window that is not shown. Its page still loads.
- Windows: `App::webview2_channel(...)` chooses the Stable, Beta, Dev or Canary WebView2 runtime. Partial: only Stable is installed on the development machine, so the other channels are tested only for the refusal.
- Windows: HID and WinUSB transports in `tpt-shell-devices`. Partial: listing works; opening and transfers are not yet verified on hardware.
- Devices: `ListFilter` and `Hub::list_filtered` list only the devices a scope allows. `virtual_devices::from_env` builds virtual devices from the `TPT_VIRTUAL_DEVICES` variable.
- Devtools: the overlay has an accessibility panel (a quick check), a jobs panel that lists the router's running and recent jobs, the engine version when the loader reports it, and the page as it was at the timeline cursor.
- Recording and replay: page input (clicks, keys and input changes) is recorded with element paths, and input events carry a snapshot of the page. `App::replay_page_input` replays it on Windows (feature `agent`). `App::replay_recording` runs a recording's requests through the app's own router, with no window.
- Agent: MCP over localhost HTTP (feature `mcp-http`, token in `TPT_MCP_TOKEN`, at least 32 characters). The agent tools `click`, `type_text` and `read` work on snapshot references.
- Test driver (feature `test-driver`): answers the test host's requests on the UI thread, through a WebView2 host.
- `tpt-shell test collect <run-dir> <out-dir>` gathers what a test run wrote.
- Linux: `app://` requests get a real response with the page policy. The conformance suite runs on Linux through the GTK backend in CI.
- Build: the x64 `WebView2Loader.dll` is vendored in `redist/win-x64` with its licence and notice.
- Build: SPDX headers on the JavaScript, Cargo, `deny.toml` and book config files.
- Viewport frames: `UiHandle::viewport_frame` and `viewport_frame_named` send an RGBA8 frame to a page's `<canvas>`, with an example (`tpt-shell` `examples/viewport`).
- Repository skeleton: Cargo workspace, empty facade crate `tpt-shell`.
- Dual licence: MIT and Apache-2.0 (TPT Solutions).
- Licence and advisory policy in `deny.toml`.
- Governance: SECURITY.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, this changelog.
- CI skeleton: fmt, clippy, test on three operating systems, cargo-deny, SPDX header check.
- `tpt-shell audit verify | export | view`: checks the hash chain (and checkpoint signatures with `--key`), exports verified logs as CSV or JSON Lines, and prints a short table.
- `[audit]` manifest section: `store_params` and `redact`, validated against the published schema.
- Windows: pages get `window.tpt` (the page runtime) in every window. Before this it was only added by tests.
- Windows: the high contrast, reduced motion and reduced transparency settings reach the page as `data-` attributes. Open pages update them, and the colour scheme, when the user changes a setting.
- `BENCHMARKS.md` with the method and the hello-world binary size (690 KiB, budget 4 MB).
- `tpt-shell-kiosk` (new crate): a kiosk config that loads only with a valid Ed25519 signature, atomic state snapshots that restore on the next start, and an idle timer. The app does not use them yet.
- `tpt-shell-supervisor`: runs the app as a child process with a heartbeat file, stops a run that stops beating or reaches its scheduled restart, restarts with backoff, gives up after a crash loop, and writes an alert (command or file) and a rotating log.
- Devices: the transport trait, a hub that opens a device only under a scope and audits opens, writes and closes, and virtual devices (serial loopback, printer with a receipt preview, scanner, HID) for tests.
- `tpt-shell install-service <name> <program>` (and `uninstall-service`) starts a program at sign-in, for the current user (Windows).
- `App::manifest_audit(manifest, log)` writes command calls with the `[audit]` section of the manifest.
- Kiosk: `App::kiosk_config` applies a signed config (home page, idle reset). `App::snapshot_state` saves app state on a timer and at exit, and restores it at the next start.
- Devices: `tpt_shell::devices` re-exports the device crate. A page command with a device grant can print through the hub; live test with a virtual printer.
- Windows: timers on the UI thread (`WindowsBackend::every`, `cancel`).
- CLI: `tpt-shell dev <dir> [--port N]` serves an app's files on 127.0.0.1 and reports which files change.
- `App::profile(ProfileKind::Named(..) | Ephemeral)` picks the folder the windows keep their data in. An ephemeral session is wiped when the app stops.
- Agent: the page's accessible tree as a snapshot (roles, names, states, values, bounds, references), and the actions click, focus, type, select, key, scroll and read. Password values and `data-tpt-redact` blocks are never reported. Page text is wrapped in `<untrusted>` markers when rendered. Live test on WebView2.
- Windows: keystore with DPAPI (per user, one encrypted file per name); balloon notifications from the tray icon; deep-link registration (`App::deep_link`); window placement saved and restored (`App::remember_window_state`).
- Windows: `App::tray(tooltip, items, on_select)` adds a notification-area icon. A left click reports `TRAY_ACTIVATE`, and a right-click menu pick reports the item's id.
- Windows: `App::single_instance(id, on_forwarded)`. A later launch hands its arguments to the first instance and exits. `tpt_shell_platform_windows::single_instance` does the work (named mutex and `WM_COPYDATA`).
- The page runtime has `tpt.on(event, handler)`, which returns an unsubscribe function, and `tpt.caps` (engine `webview2` and its version).
- `App::audit(path, policy)` writes each command call from a page to a hash-chained audit log: window, command, capability, arguments (or only their hash), and outcome.
- `tpt_shell::blob::put_blob(media_type, bytes)` (Windows): stores bytes and returns an app URL a page can `fetch`. Ids are random 128-bit values, and the store holds at most 64 MiB. `remove_blob` releases one.
- `Router::capability_of(cmd)`: the capability a guarded command needs, used by the audit record.
- `Running::emit(window, name, data)` sends an event to a window's page, which receives it through `tpt.on`. Events are not queued.
- `[audit]` settings map onto the audit writer's policy (`Policy::from(&AuditSettings)`). No runtime writer uses the policy yet.
- Command errors can carry structured `details`; invalid arguments report the offending path.
- MSRV is Rust 1.90, set in the workspace manifest and measured on 1.90.0.
- Windows: release builds turn off the developer tools and the right-click menu for each page window (debug builds keep them on).
- Windows: every page the shell serves carries a strict Content-Security-Policy (`script-src` and `style-src` limited to the app's own origin; inline script and style are blocked).
- `[[windows]] allow_navigation`: `https://` URL prefixes a window may navigate to. Remote navigation is blocked otherwise (Windows).
- Windows: a window can receive messages from its page (`set_message_handler`). The handler's reply is posted back to the page. A runtime test runs a capability-checked command through it.
- Windows: app pages are served from the app origin (`https://tpt-app.localhost`) from a window's asset source, so grants match the page's real origin. The `data:` page path is kept only for shell-internal use.
- `#[command(capability = "fs.read", target(path = "file"))]`: the grant's scope checks the named argument (path, device, url or bytes).
- `#[command]`, `commands!`, `register_commands!` and `embed_dir!` are re-exported from `tpt_shell`. A command with `capability = ...` registers behind its grant, so it cannot run through the unauthorized entry point.
- Windows: a grant that needs consent asks the user in a native message box owned by the requesting window. The default answer is No.
- `tpt_shell::App` (Windows): `App::new().loader(...).asset("index.html", "text/html", ...).window(Window::new("main")).grant(...).command(...).run()`. Pages call guarded commands through the checked router; a grant that needs consent asks in a native dialog.
- IPC: commands can be registered behind a capability (`register_guarded`). `handle_authorized` checks the caller's window and origin grant before the handler runs, and asks for consent when a grant needs it. Guarded commands are refused on the unauthorized entry points.
- Capabilities: `Scope::PathGlobs` matches paths by pattern. `*` and `?` match within one segment, and `**` matches any depth. Patterns are normalized, and a bad one fails when the grant is added.
- Capabilities: `FileConsent` keeps consent answers in a file, so a remembered answer survives a restart. It is not yet placed in the profile folder by the app.
- Audit: `Signing::every_secs` writes a signed checkpoint after an entry once that many seconds have passed since the last checkpoint, alongside the entry-count interval.
- CLI: `tpt-shell contract diff <old.json> <new.json>` lists each change as breaking or compatible for a caller built against the old contract. `contract check <new.json> --baseline <old.json>` lists only the breaking changes and exits 1 when there are any. The comparison is `tpt_shell_ipc::contract_diff`.
- App: consent answers are kept in `consent.txt` in the window's data folder. A named profile keeps them, and an ephemeral session drops them when it ends.
- `tpt-shell-test` (new crate): a screenshot comparer over raw RGBA, with a YIQ-weighted distance, ignore and per-region tolerance regions, and a changed-share threshold. PNG decoding and the CLI are not built.
- Docs: the five-minute quickstart covers the hello window (`examples/hello`), scaffolding, the manifest check and the dev preview. Each command was run on Windows.
- CLI: `tpt-shell dev` prints the served folder without the Windows `\?\` prefix.
- `tpt-shell-test::a11y`: contrast ratio with the WCAG AA minimums and the large-text rule, a 24 px target-size check, and unnamed form inputs.
- Audit: a seeded property test over signed chains with checkpoints. Byte flips, removed records and swapped records are all caught.
- CI: conformance (Windows, macOS, Linux, with Xvfb), fuzz smoke, docs build with an offline check, template build, visual artifacts, benchmarks, and an optional aarch64 runner set (`ENABLE_ARM_RUNNERS`). The MSRV job runs the tests. Caching on every cargo job.
- Conformance suite (`conformance/`, its own workspace): ten checks and fixture pages, with a compatibility report binary.
- Docs tooling: a support-tag preprocessor (`tools/support-tags.py`) and a compile check for `rust,compile-check` code samples (`tools/doc-samples.py`).
- CLI: `tpt-shell new` (vanilla and typescript templates), `tpt-shell build` (release build), `tpt-shell doctor` checks the deny.toml licence allow list, `tpt-shell add` writes `kiosk`, `devices`, `audit` or `agent` sections into the manifest and refuses a result that does not parse. `tpt-shell dev` reloads pages on change.
- Devtools: the new `tpt-shell-devtools` crate, an overlay (Ctrl+Shift+D, debug builds only) with the IPC log, jobs, capabilities, audit tail, contract explorer and engine information.
- Contract: `#[command]` supports async and job kinds, the `ui` and `agent` flags, and the `Contract` derive. Compile-fail tests cover misuse. Scoped `ScopedPath` and `DeviceId` types. `include_manifest!`.
- Jobs: `#[command(job)]` with progress, cancel and typed TypeScript events.
- JS runtime: opt-in normalisation shim (`tpt.normalize`), `tpt.compat.tauri` shim, `tpt.caps.apis`, and a generated mock backend.
- Windows: transparent windows, drag regions (Partial), dark title bar, Mica, Acrylic and Tabbed backdrops, DevTools toggle (refused in release builds), colour scheme driven through WebView2, message box, multi-select open dialog, off-screen window restore, and profile folder mapping.
- Profiles: `switch` and encrypted `export` (ChaCha20-Poly1305, PBKDF2-HMAC-SHA256 with 600,000 iterations). Quotas and a file-level isolation test.
- Kiosk: single-app policy, a Windows low-level keyboard hook, crash-recovery decisions, optional admin and health endpoints (features `admin-endpoint` and `health-endpoint`, off by default).
- Supervisor: fault-injection tests, and `install` functions for LaunchAgent, systemd user units and Task Scheduler.
- Devices: control transfers on the transport trait. Serial on Windows (COM), a TCP and UDP transport (feature `net-devices`, off by default), receipt and label printing, raw spooler printing (Windows through winspool; macOS and Linux through `lp`), and scanner, scale and customer-display parsers.
- Test driver (feature `test-driver`), a file-based control channel with a per-run token. A PNG decoder for visual comparison. The accessibility rule engine adds focus order, keyboard traps, reduced motion and seeded fixtures.
- Replay: format version 2 with assets and clock and random-number kinds, the in-page shim for time and randomness, a player, and a bug-report bundle with redaction. Version 1 files still read.
- Audit: keys (checkpoint signer and key supplier traits), file anchors and syslog-style anchors, size-based rotation with chain continuity, and truncation detection when anchors are set.
- Agent: `[agent]` profile parsing, invoke gated by profile, MCP over localhost HTTP with a token (feature `mcp-http`, off by default), and resources for the semantic tree and the audit tail.
- Compliance: the licence gate reads `deny.toml`, `licenses.html` and THIRD_PARTY_NOTICES generators, detached Ed25519 signatures, and a test that the shell's dependency graph contains no network crate.
- Error codes registered: TS0100 to TS0122 (audit, agent, licence gate), TS0301 to TS0306 (test driver), TS0307 and TS0308 (recording and timeline).
- macOS (not run on a Mac yet): WKWebView window, scheme handler for `app://`, script message bridge, frameless and transparent windows. Notifications, deep links and accessibility are open.
- Linux (not run on Linux yet): GTK3 and WebKit2GTK 4.1 loaded at run time, notifications, Secret Service keystore, AT-SPI dump, and X11 hotkeys, the D-Bus features behind feature `dbus` (off by default). Single instance uses a lock file instead of a socket.

### Changed
- Linux single instance uses an advisory lock file and a message drop instead of a UNIX socket. No socket is opened.
- Test driver and replay crates pin their path dependency versions, so `cargo deny` bans pass.
- VS Code extension (`editors/vscode`, not published): manifest completion, hover and diagnostics (TS0001 to TS0004), a contract explorer that copies call JSON, run and debug tasks, an audit viewer with a verify banner, and hover help for TS#### codes.
- Packaging (`packaging/`, `tools/`): Windows portable folder and zip (verified), Inno Setup installer script (not run), macOS and Linux bundle scripts, signing hooks that run only with credentials in the environment, pinned WebView2 runtime commands, vendoring, reproducible-build guidance, procurement pack template, and release attestation. Nothing is signed, submitted or published.
- CLI: `tpt-shell compliance` writes SBOMs, the attestation, `licenses.html` and THIRD_PARTY_NOTICES, signs outputs with `--key`, and refuses on a licence the policy does not allow (exit 1).
- CLI: `tpt-shell audit verify` checks external anchors (`--anchors`) and rotated segments (`--rotated`).
- CLI: `tpt-shell replay` plays a recording against the echo reference target, and `tpt-shell report` writes a bug-report bundle with redaction.
- CLI: `tpt-shell visual compare` compares screenshot baselines and writes an HTML report.
- CLI: `tpt-shell doctor` reports optional signing and packaging tools and the OS minimums from `packaging/config.env`. Warnings only.
- CLI: `tpt-shell vendor` vendors dependencies, and `tpt-shell kiosk sign` signs a kiosk config after checking its signature.
- CLI: `tpt-shell install-service` writes LaunchAgent and systemd user units on macOS and Linux (files only; the commands are printed, not run).
- Windows: native Yes/No confirmation for agent actions, a Ctrl+Alt+Shift+K kill-switch hotkey (Partial), and an optional pinned WebView2 runtime folder.
- Keystore: the Windows keystore holds the audit checkpoint key.
- Facade: `agent` cargo feature (an MCP server over stdin and stdout for an enabled `[agent]` profile; confirmation is refused until a dialog is wired), `App::contract` and `App::write_contract`, and `--tpt-write-contract <path>`.
- Facade: `app://__tpt/licenses` serves the licence page when one is embedded at build time, otherwise a short notice.
- Facade: `admin-endpoint` and `health-endpoint` features (loopback only, off by default). Single-app kiosks refuse more than one window and set fullscreen.
- IPC: `job.cancel` requires the `job.cancel` capability and cancels only jobs the calling window started.

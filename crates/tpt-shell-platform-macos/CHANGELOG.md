# Changelog

All notable changes to `tpt-shell-platform-macos` are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The crate is not published yet. It will follow Semantic Versioning from v1.0.0.

## [Unreleased]

### Changed
- The manifest points at this crate's README, `readme = "README.md"`.

### Added
- AppKit window (frameless, transparent, always-on-top, vibrancy backdrop and close action), and WKWebView with the script message bridge.
- Document-start scripts, the navigation policy and the `app://` scheme handler.
- Snapshots, message boxes and file dialogs, pasteboard text and appearance observation.
- Menu bar tray and single instance by bundle identifier.
- Keychain through the Security framework.
- Runtime tests that run on macOS CI and skip without a GUI session.
- `MacBackend` event loop: `run_until`, `run_until_quit` and a cross-thread `MacProxy` that runs queued tasks on the main thread.
- Scale factor, theme injection and drag regions. The conformance checks are wired through the shared checks.

Not yet run on a Mac. Notifications, deep links and accessibility are not built.

# Changelog

All notable changes to `tpt-shell-platform-linux` are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The crate is not published yet. It will follow Semantic Versioning from v1.0.0.

## [Unreleased]

### Added
- GTK 3.24 with WebKit2GTK 4.1, loaded at run time with `dlopen`.
- GTK 4 with WebKitGTK 6.0 adapter, and `LinuxBackend` selection (GTK 4 when both load, `TPT_GTK=3|4` to force one).
- Notifications, Secret Service keystore, AT-SPI dump and colour scheme, behind the `dbus` feature (off by default).
- X11 global hotkeys (Partial). Wayland is unsupported.
- Single instance by advisory lock file and message drop. No socket is opened.
- Deep-link registration through a desktop entry.
- `probe`, which reports installed GTK and WebKit libraries for `tpt-shell doctor`.
- `scheme_response`: answers `app://` requests with the page policy (`PAGE_CSP`). It loads libsoup 3 (`libsoup-3.0.so.0`) for the response.
- The conformance suite runs on Linux through this backend, in CI.
- GTK 3 app runner: opens the windows an app declares, loads each page from the app origin, routes page messages to commands and reads page titles. Partial: run in the CI adapter jobs, not on a desktop.
- Drag regions and the scale factor on GTK 3 and GTK 4. Clipboard text through both adapters.
- Tray icon through the StatusNotifier service, behind the `dbus` feature. The tray has no menu.
- The open-file dialog through `Platform::open_files`.

### Changed
- Single instance uses an advisory lock file and a message drop instead of a UNIX socket. No socket is opened.

### Notes
- Not yet run on a Linux desktop. Both adapters run only in the CI adapter jobs (Xvfb and headless Weston), which are non-blocking until green.

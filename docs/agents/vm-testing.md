# Checking the app in a tart VM

- **The window redraws one event late.** After each action, click empty pane space once or twice, then capture. Retry a click that seemed to do nothing.
- Stage the bundle by hand in the scratchpad. `just install-app` overwrites the copy in `/Applications`. A recipe run with a changed `HOME` also needs `CARGO_HOME`, `RUSTUP_HOME`, and `RUSTUP_TOOLCHAIN`.
- GPUI exposes little to accessibility, so click window-relative coordinates from screenshots. The division tabs are the exception, and `ax press` finds them before the menu item of the same name.
- `ax dump` shows menu titles but not shortcuts or greyed items. Open the menu and take a full-screen capture.
- Switch to dark mode by calling `SLSSetAppearanceThemeLegacy(true)` from SkyLight; `osascript` hangs on a consent prompt.
- The stale-data note needs the guest clock more than 30 days past `crates/lib/data/captured`. Moving the clock wipes `/tmp`, so keep tools in `~/t`.
- To fake a hung gov.uk, point it at 127.0.0.1 with a listener that never answers.
- Send `ax click` output to `/dev/null` before streaming a capture. Measure 1–2 px shifts with Pillow on the host.

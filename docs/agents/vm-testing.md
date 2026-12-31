# Checking the app in a tart VM

- **The window redraws one event late.** After each action, click empty pane space once or twice, then capture. Retry a click that seemed to do nothing.
- Stage the bundle by hand in a temporary directory. `just install-app` overwrites the copy in `/Applications`. A recipe run with a changed `HOME` also needs `CARGO_HOME`, `RUSTUP_HOME`, and `RUSTUP_TOOLCHAIN`.
- `ax` below is a small command-line tool that drives an app through macOS accessibility. GPUI exposes little to it, so click window-relative coordinates from screenshots. The division tabs are the exception, and `ax press` finds them before the menu item of the same name.
- `ax dump` shows menu titles but not shortcuts or greyed items. Open the menu and take a full-screen capture.
- Switch the guest to dark mode by calling `SLSSetAppearanceThemeLegacy(true)` from SkyLight; `osascript` hangs on a consent prompt.
- The stale-data note needs the guest clock more than 30 days past the newer of `crates/lib/data/captured` and the cached feed. A successful fetch hides it, so block `www.gov.uk` in the guest and delete `~/Library/Caches/<bundle ID>` first. To test recovery, pick a date on which gov.uk's certificate is valid. Moving the clock wipes `/tmp`, so keep tools in `~/t`.
- To fake a hung feed, point `www.gov.uk` at 127.0.0.1 in the guest's `/etc/hosts`, with a listener on port 443 that never answers.
- Send `ax click` output to `/dev/null` before streaming a capture. Measure 1–2 px shifts with Pillow on the host.

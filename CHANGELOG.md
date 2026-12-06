# Changelog

All notable changes to Veilo are documented here. Release tags follow the version names.

## 4.0.0 · Violeta — 2026-12-06

### Added

- Material You settings app rebuilt with the violet palette of the Veilo icon, in light and dark themes.
- Floating rounded bottom navigation that keeps the page visible behind it.
- Live 360:228 control-centre preview that follows glass style, tint, edge shine and notification radius.
- Faster app startup and tab switching through cached string and glyph lookups, fewer redundant preview refreshes and less avoidable tab rebuilding.

### Fixed

- Privacy Display now follows the drawn notification card instead of the background view's expanded height, so a tall pop-up no longer protects half the screen (#20).
- Stacked notification cards keep the summary card's top edge and a constant-width border, including at corner radius 0 (#28, #30).
- Grouped notifications use aligned stack offsets and the control centre's landscape touch area now reaches the bottom edge after rotation (#30).
- The volume panel falls back to a dense translucent glass when real-time blur is unavailable or blocked, instead of going fully transparent (#31).

### Compatibility

- One UI 8 / Android 16: the core keeps the still-picture shade-blur fallback and the compatibility hooks (#17). Verification on a One UI 8 device is still pending.

### Known limitations

- Foldable dual-screen layout is not implemented yet; the module still uses one layout profile after unfolding (#32).
- The "Living clock" option remains a placeholder (#29).

### Notes

- Every module switch, slider, preset and stored default is preserved.
- Signed with Veilo's current key (`CN=Veilo`); the signing lineage keeps updates working from earlier installations.
- 3.1.2 and earlier 3.x builds: the old in-app updater offers **3.9.9** from the legacy channel. It installs over the app, keeps settings and then offers **4.0.0**. Installing the 4.0.0 APK directly over 3.x also works.
- APK: `Veilo-4.0.0.apk` (build 403)
- SHA-256: `f4be496153963a253844ba464c25c99171c199aa7589ee342239f9dae959d02a`

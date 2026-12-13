# Changelog

All notable changes to Veilo are documented here. Release tags follow the version names.

## 4.0.11 · Violeta — 2026-12-13

- Plain now supports live blur on compatible devices. Enable **Live background blur** for volume or **Luminous cards** for expanded Dynamic Island cards.
- The Control Centre skips layout work for the hidden editor during opening and closing gestures.
- Added missing Arabic text for notification privacy, glow motion and Living Clock widget setup.

## 4.0.10 · Violeta — 2026-12-13

### Added

- Experimental Living Clock for Samsung One UI Home. Enable it in System and add Veilo Clock to the page you unlock to. Supported digital clocks carry their font, colour, date and weather into the widget.

### Fixed

- Liquid and Frosted controls now fade as a group. Reversing a pull stops the opening animation, and repeated pulls blend between backdrop captures.
- Notifications and events now explains Hide notification content. When enabled, island cards show the app name and dots instead of the sender and message.
- Completed Turkish translations for the island settings, including incoming calls and screen recording.

## 4.0.9 · Violeta — 2026-12-12

### Added

- Full Arabic: the app, the island settings and the island cards, with right-to-left layout on every page.
- Island: hide the notification text, so the pop-up shows only the app name and dots.
- Island: pop-up size, from 20% smaller to 30% larger.

### Fixed

- Notification cards and the control centre used different glass tints; both now use the same wash.
- The lock screen showed an empty control centre page instead of Samsung's quick settings.
- In Arabic the time sat on top of the app name in notification cards; it now sits on the right.
- Turning the widget and folder glass off left the glass in place until the launcher restarted.

### Notes

- Includes every 4.0.8 change; every switch, slider, preset and stored default is preserved.
- APK: `Veilo-4.0.9.apk` (build 437)
- SHA-256: `05b50015aa31daaf55cbbad826fbe2e0efe762185cce0a6e86d077b44ff1ad5d`

## 4.0.8 · Violeta — 2026-12-10

### Fixed

- Charging popup shows the real wattage on Samsung phones (#37): Android documents `BATTERY_PROPERTY_CURRENT_NOW` in µA, but Samsung returns it in mA. Veilo divided the reading by 1000 again, turning a 1475 mA charge into 1.475 mA and rounding the power to `0W`. A mA reading is now recognised (a charging phone below 10 mA is not plausible) and used as-is, so the live line reads about `1475 mA` and `6W` at 4.19 V.
- Phones that report no current while charging keep using the charge-counter estimate.

### Thanks

- **qann1st** — reported the Samsung charging current unit and provided the measurements (#37).

### Notes

- Includes every 4.0.7 change; every switch, slider, preset and stored default is preserved.
- APK: `Veilo-4.0.8.apk` (build 435)
- SHA-256: `ded0cf5c4474704b17005363d0ab5818fe6f2e7a232cdea9c60e6249b876a093`

## 4.0.7 · Violeta — 2026-12-08

### Fixed

- Control centre in Arabic and other right-to-left languages: in landscape the two panes shrank toward the screen edges and cut off tiles; they now shrink toward the middle. Latin names such as "Wi-Fi" line up with the locale, and icon–text spacing sits on the correct side on the connection buttons and in the Wi-Fi, Bluetooth and SIM lists.
- The mobile data list shows the new data SIM right after you pick it, instead of only after reopening.
- The in-app update dialog scrolls its release notes, so "Update" stays on screen (#36). Release pages now carry a short summary; full notes are in `docs/release-notes/`.

### Thanks

- The Telegram tester who reported and checked the Arabic control centre and the data SIM list.
- **sforsbergg** — reported the update dialog (#36).

### Notes

- Includes every 4.0.2–4.0.6 change; every switch, slider, preset and stored default is preserved.
- APK: `Veilo-4.0.7.apk` (build 434)
- SHA-256: `d514e4477c4c9c917c4dc7a73a52bf2baa71bdd91b85281d2eecc0ca47fe299e`

## 4.0.6 · Violeta — 2026-12-07

### Fixed

- One UI banners and Samsung's brief Edge Lighting pop-up no longer show next to island cards: the System UI parts Veilo listens to run uncompiled (Android had inlined them, so the hooks never ran), the "no banner" mark of the "Brief" pop-up style is lifted only for notifications the island shows, and One UI 9.5's renamed Edge Lighting binder is recognised.
- Privacy Display (One UI 9.5): only notification cards ask for protection, as One UI's "Notification pop-ups" condition does; opening the island on music or a call no longer turns it on. A protected card is drawn solid, without blur.

### Thanks

- **jiggymcballs** (Telegram) — testing on One UI 9.5 (Galaxy S26 Ultra).

### Notes

- Includes every 4.0.2–4.0.5 change; every switch, slider, preset and stored default is preserved.
- APK: `Veilo-4.0.6.apk` (build 431)
- SHA-256: `a28b68e99fc2cb586fddcbeae5c1bb1a7c49de76ef946686c56b902909a19aa0`

## 4.0.5 · Violeta — 2026-12-07

### Fixed

- The notification page's header moves up when Samsung starts the list higher (wide screens, One UI 9.5), so cards and the media player no longer cover the status icons.
- No more `NoSuchFieldError: mFlingAnimator` on every shade swipe on One UI 9.5: the fling animator is found by its type.
- The Dynamic Island survives a soft restart: the app copies the island's settings to LSPosed every time it connects, so LSPosed no longer keeps an old "off" copy.
- The Wi-Fi list shows "Sign in to the network" for a network with a sign-in page, and a tap opens it.
- With "Media cover colours" on, the album colour only tints the shade media player's frosted glass instead of covering it.
- One UI banners over island cards on One UI 9.5: banners are taken from System UI's own banner manager subclass, and Samsung's brief Edge Lighting pop-up is found on builds where its internal name changed.

### Thanks

- **jiggymcballs** (Telegram) — testing on One UI 9.5 (Galaxy S26 Ultra).

### Notes

- Includes every 4.0.2, 4.0.3 and 4.0.4 change; every switch, slider, preset and stored default is preserved.
- APK: `Veilo-4.0.5.apk` (build 425)
- SHA-256: `2f29ae6b3962820cad8ca9a57ec107f68836e414e6559e82520b787368a3e408`

## 4.0.4 · Violeta — 2026-12-07

### Fixed

- Dynamic Island no longer disappears after opening its settings: options the app sends are laid over the saved ones instead of replacing them (#35).
- The landscape control centre's touch area shrinks with the panel, so the bottom row takes touches (#30).
- The charging animation option loads again ("charging presentation API changed", a Veilo build problem) (#35).
- A media-player hook that cannot exist on One UI 9 is no longer reported as failed (#35).
- The left/right pull split no longer throws on builds without Samsung's QS-disabled flag (#32).
- After clearing Veilo's data, the island switch shown in the app and the one System UI uses agree again.
- The brief pop-up wait checks the island on System UI's main thread and waits once per notification.

### Security

- Removed a System UI debug receiver that let any app toggle Do Not Disturb and the ringer mode.
- The app ignores control-centre state messages that do not come from System UI.

### Notes

- Includes every 4.0.2 and 4.0.3 change; every switch, slider, preset and stored default is preserved.
- APK: `Veilo-4.0.4.apk` (build 421)
- SHA-256: `4030e0eeca2eead24734b48c110484b6bb9d6262a504e96149f9f03a41a75c10`

## 4.0.3 · Violeta — 2026-12-07

### Added

- Telegram community link ([t.me/aureliodeveloper](https://t.me/aureliodeveloper)) on the home screen, next to Buy me a coffee, and in the System tab's about section.

### Fixed

- The app shows the "Violeta" release name for every 4.0.x build, not only 4.0.0.

### Verified

- On Galaxy S23 (One UI 9 / Android 17): volume panel real-time blur, island on/off across System UI restarts, a real message held back from Samsung's brief pop-up for the island, grouped-notification stacking (#28, #30) and the landscape control-centre touch area (#30).

### Notes

- Includes every 4.0.2 fix (volume panel blur, Dynamic Island start-up, duplicate brief pop-up, Now Bar glass); no module changes since 4.0.2; every switch, slider, preset and stored default is preserved.
- Signed with Veilo's current key (`CN=Veilo`); the signing lineage keeps updates working from earlier installations.
- APK: `Veilo-4.0.3.apk` (build 414)
- SHA-256: `2965af45a169133abf5179b5577a60f29dc68a7044bee4575dae9f8f8d8dbf9a`

## 4.0.2 · Violeta — 2026-12-07

### Added

- Now Bar cards use the same glass as the notification cards, with a dark wash that keeps their white text readable.
- Full report: a volume panel section with the volume options and the active blur path; the dynamic island section is always present and states why the island started or stayed off.

### Fixed

- The volume panel no longer turns transparent when Samsung's real-time blur refuses an update. Android's cross-window blur is used when Samsung's is missing, and the dense translucent glass only when neither can show (#34, #31).
- Dynamic Island starts after a System UI restart even when the app could not reach the LSPosed service: System UI keeps its own copy of the switch the app announces (#33).
- Samsung's brief pop-up no longer appears next to the island card for the same message; Veilo waits up to 650 ms for the island before answering Samsung's pop-up check.
- The island can take notifications shown in Samsung's brief pop-up style.

### Compatibility

- Tested on Galaxy S23 (SM-S911B), One UI 9 / Android 17. One UI 9.5 island start-up confirmation from testers is welcome.

### Notes

- Every module switch, slider, preset and stored default is preserved.
- Signed with Veilo's current key (`CN=Veilo`); the signing lineage keeps updates working from earlier installations.
- APK: `Veilo-4.0.2.apk` (build 413)
- SHA-256: `085c618707afd94ce8818ba22aabeccf08259032bebf06e7c6df154cfca8f86d`

## 4.0.1 · Violeta — 2026-12-06

### Fixed

- Dynamic Island no longer hides permanently when the Privacy Display switches are enabled. It now uses `pd_activate_status` to step aside only while Privacy Display is actually shielding a notification, and falls back to the switches when that state is unreadable (#33).
- The closed small-folder icon now uses the same ink-family glass as the open folder and stays translucent in Simples instead of turning paper-white and opaque.
- Dynamic Island received the safe upstream 0.1.17 pieces: glyph, OA and torch sources, landscape support, blocked-key handling, the torch note and the DND blocked keys.

### Compatibility

- Tested on Galaxy S23 (SM-S911B), One UI 9 / Android 17. The One UI 9.5 beta 2 Privacy Display state is covered by the new policy; confirmation from beta testers is welcome.
- One UI 8 / Android 16: the still-picture shade-blur fallback and compatibility hooks remain unchanged (#17).

### Known limitations

- Foldable dual-screen layout is still not implemented (#32).
- The "Living clock" option remains a placeholder (#29).

### Notes

- Every module switch, slider, preset and stored default is preserved.
- Signed with Veilo's current key (`CN=Veilo`); the signing lineage keeps updates working from earlier installations.
- APK: `Veilo-4.0.1.apk` (build 409)
- SHA-256: `9200921e51732feed863d4a32c4843ee93248095a478323dcf9acde1b22e508e`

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

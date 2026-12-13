<div align="center">

<img src="docs/branding/logo.png" width="128" alt="Veilo">

# Veilo

**A new Material You control app for a custom One UI experience.**<br>
A custom One UI module, controlled through a freshly composed Material You app.

[![Download](https://img.shields.io/github/v/release/AurelioMo/veilo?label=Download&color=7c3aed&style=for-the-badge&logo=github&cacheSeconds=300)](https://github.com/AurelioMo/veilo/releases/latest)
[![LSPosed](https://img.shields.io/badge/LSPosed-module-2b2b33?style=for-the-badge)](https://github.com/LSPosed/LSPosed)
[![One UI 9](https://img.shields.io/badge/One%20UI-9-1428a0?style=for-the-badge&logo=samsung&logoColor=white)](#requirements)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-veilo-ffdd00?style=for-the-badge&logo=buymeacoffee&logoColor=000000)](https://buymeacoffee.com/veilo)
[![Telegram](https://img.shields.io/badge/Telegram-aureliodeveloper-26a5e4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/aureliodeveloper)

</div>

<br>

Veilo redraws the parts of One UI you touch all day with coordinated glass surfaces:
clear surfaces that bend the wallpaper behind them, live blur, thin bright edges and
spring motion — from the control centre and notifications to the volume panel, home-screen
widgets and folders. It runs as an LSPosed module — nothing on the system partition is
changed, and turning the module off brings stock One UI straight back.

## New in 4.0.11 · Violeta

- Plain now supports live blur on compatible devices. Enable **Live background blur** for volume or **Luminous cards** for expanded Dynamic Island cards.
- The Control Centre skips layout work for the hidden editor during opening and closing gestures.
- Added missing Arabic text for notification privacy, glow motion and Living Clock widget setup.

[Read the 4.0.11 release notes](docs/release-notes/4.0.11.md)

## New in 4.0.10 · Violeta

- Experimental Living Clock for Samsung One UI Home. Enable it in System and add Veilo Clock to the page you unlock to. Supported digital clocks carry their font, colour, date and weather into the widget.
- Liquid and Frosted controls now fade as a group. Reversing a pull stops the opening animation, and repeated pulls blend between backdrop captures.
- Notifications and events now explains Hide notification content. When enabled, island cards show the app name and dots instead of the sender and message.
- Completed Turkish translations for the island settings, including incoming calls and screen recording.

[Read the 4.0.10 release notes](docs/release-notes/4.0.10.md)

## New in 4.0.9 · Violeta

Everything fixed since 4.0.1, plus:

- Arabic covers the whole app, the island settings and the island cards, with right-to-left layout.
- Notification cards and the control centre share one glass tint.
- The lock screen keeps Samsung's quick settings instead of an empty page.
- The island time no longer overlaps the app name in Arabic.
- New island options: hide the notification text, and set the pop-up size.
- Turning the widget glass off restores the original widget backgrounds.

[Read the 4.0.9 release notes](docs/release-notes/4.0.9.md)

## New in 4.0.8 · Violeta

Everything fixed since 4.0.1, plus:

- The charging popup shows the real wattage on Samsung phones, which report the live current in mA (#37).
- Phones that report no current while charging still get the charge-counter estimate.
- From 4.0.7: right-to-left control centre, data SIM list, scrolling update dialog.
- From 4.0.6: One UI banners and the brief pop-up kept off the island cards, Privacy Display support on One UI 9.5.
- From 4.0.2–4.0.5: status icons, shade errors, island after a soft restart, Wi-Fi sign-in, frosted media player, island settings, landscape touch, charging option, foldable pull split, security fixes, volume blur, Now Bar glass.

[Read the 4.0.8 release notes](docs/release-notes/4.0.8.md)

## New in 4.0.4 · Violeta

Everything fixed since 4.0.1, plus:

- Dynamic Island no longer disappears after you open its settings (#35).
- The landscape control centre takes touches on its whole bottom row (#30).
- The charging animation option loads again on every phone (#35).
- The left/right pull split no longer fails on foldables (#32).
- Security: no other app can toggle Do Not Disturb or the ringer through Veilo, or change its saved look.
- From 4.0.2/4.0.3: volume panel blur fallback (#34, #31), reliable island start (#33), no duplicate brief pop-up, Now Bar glass, Telegram community.

[Read the 4.0.4 release notes](https://github.com/AurelioMo/veilo/releases/tag/v4.0.4)

## New in 4.0.3 · Violeta

Everything fixed since 4.0.1, plus a Telegram community:

- The volume panel no longer turns transparent when Samsung's blur is refused; Android's own blur and dense glass take over (#34, #31).
- Dynamic Island starts after a System UI restart even when the app could not reach LSPosed's preferences (#33).
- Samsung's brief pop-up no longer shows next to the island card for the same message, and the island can take brief pop-ups.
- Now Bar cards use the same glass as the notification cards.
- The full report covers the volume panel blur and why the island started or stayed off.
- Join the community on Telegram: [t.me/aureliodeveloper](https://t.me/aureliodeveloper), also linked in the app next to Buy me a coffee.

[Read the 4.0.3 release notes](https://github.com/AurelioMo/veilo/releases/tag/v4.0.3)

## New in 4.0.2 · Violeta

A patch for the volume panel blur, the Dynamic Island start-up and brief pop-ups:

- The volume panel no longer turns transparent when Samsung's blur is refused; Android's own blur and the dense glass take over (#34, #31).
- Dynamic Island starts after a System UI restart even when the app could not reach LSPosed's preferences (#33).
- Samsung's brief pop-up no longer shows next to the island card for the same message.
- Now Bar cards use the same glass as the notification cards.
- The full report now covers the volume panel blur and why the island started or stayed off.

[Read the 4.0.2 release notes](https://github.com/AurelioMo/veilo/releases/tag/v4.0.2)

## New in 4.0.1 · Violeta

A patch for One UI 9.5 and the home screen:

- Dynamic Island stays visible while Privacy Display is only armed; it steps aside only while Privacy Display is actively shielding a notification (#33).
- The closed small-folder icon now follows the selected glass style, including Simples, instead of turning paper-white.
- Dynamic Island carries the safe fixes from upstream 0.1.17: glyph, OA and torch sources, landscape, blocked keys and the torch note.

[Read the 4.0.1 release notes](https://github.com/AurelioMo/veilo/releases/tag/v4.0.1)

## New in 4.0.0 · Violeta

Veilo 4.0 rebuilds the settings app in Material You with the violet palette of the app icon:

- Floating rounded bottom navigation that leaves the page visible behind it
- Fixed icon-violet palette in light and dark themes, no longer tied to the wallpaper
- Live 360:228 control-centre preview that follows glass style, tint, edge shine and radius
- Faster open, fewer janky frames and no duplicated preview work
- Every module switch, slider, preset and stored default preserved

Fixes carried into 4.0.0: card-sized Privacy Display (#20), aligned notification stacks and constant card edges (#28, #30), the landscape touch area (#30), the volume-blur fallback (#31) and One UI 8 compatibility paths (#17, device verification pending). See the [changelog](CHANGELOG.md) for details.

[Read the full release notes](https://github.com/AurelioMo/veilo/releases/tag/v4.0.0)

## Screenshots

<p align="center">
  <img src="docs/screenshots/app-home.png" width="31%" alt="Veilo home in dark theme">
  <img src="docs/screenshots/app-centre.png" width="31%" alt="Veilo control centre settings with the live preview">
  <img src="docs/screenshots/app-volume.png" width="31%" alt="Veilo volume panel settings">
</p>
<p align="center">
  <img src="docs/screenshots/app-island.png" width="31%" alt="Dynamic Island settings">
  <img src="docs/screenshots/app-system.png" width="31%" alt="System settings and updates">
  <img src="docs/screenshots/app-support.png" width="31%" alt="Support Veilo with a coffee">
</p>
<p align="center">
  <img src="docs/screenshots/app-home-light.png" width="31%" alt="Veilo home in light theme">
  <img src="docs/screenshots/app-centre-light.png" width="31%" alt="Control centre settings in light theme">
</p>
<p align="center"><em>Veilo 4.0.0. The violet palette adapts to light and dark themes.</em></p>

## Material You settings app

Veilo’s app opens on a Material You dashboard in the violet palette of the app icon: a tinted status card, a two-by-two grid of feature tiles, quick switches and a coffee card, all on Material 3 surfaces. A floating rounded navigation bar moves between Home, Centre, Volume, Island and System, while settings use native Material cards, switches, segmented buttons, sliders and dialogs. The Centre tab includes a live control-centre preview, and every module feature, Dynamic Island control, stored preference and default is retained. Install the latest build from the [releases page](https://github.com/AurelioMo/veilo/releases/latest).

## Support Veilo

Veilo is built in my free time. Support its development with a coffee — the same link lives in the app as the purple coffee card:

[![Buy Me a Coffee](https://img.shields.io/badge/Support%20Veilo-Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=000000)](https://buymeacoffee.com/veilo)

## Highlights

<table>
<tr>
<td width="33%" valign="top">

### Control centre
- ColorOS-style cards, tall sliders and round tiles
- Liquid, Frosted, Opaque or Plain glass
- Live blur, edge shine and tilt highlights
- Per-tile accents or your Material You colour
- Move and resize everything in place
- Wide Wi‑Fi, Bluetooth and Mobile data tiles with network names
- Living Flow light and haptics on every tile and slider

</td>
<td width="33%" valign="top">

### Notifications
- Cards in the exact glass of the control centre
- The wallpaper refracts through every card
- Clean swipe-to-dismiss — Samsung's own card blur is switched off underneath
- Same background blur as the control centre from the very first pull
- Stacked cards for collapsed groups
- One switch to go back to stock cards

</td>
<td width="33%" valign="top">

### Volume panel
- Live-blurred glass panel with spring sliders
- White fill, dark glyphs, glass side buttons
- Ringer mode and Do Not Disturb at hand
- Blur, opacity, side and height adjustable
- Optional: volume keys always for the system
- Per-app volume for up to four apps playing sound

</td>
</tr>
<tr>
<td colspan="3" valign="top">

### Home screen
- Widgets in the exact glass of the control centre, over a live blur of the wallpaper — photo and gallery widgets keep their look
- Small folders, large 2×2 folders and open folders in the same glass
- Resize any folder by dragging, with a ripple on the icons around it
- Pinch out on the home screen to clear the badges on that page
- Lock screen and AOD widgets are left untouched
- Separate switches for glass widgets and glass folders


### Dynamic Island
- An island around the camera for music, calls, timers, downloads and notifications, from **[Dynamic Island](https://github.com/sampple-korea/dynamicisland)**
- All of its settings live in the Veilo app, in the same Material You look as the rest
- Off by default — turn it on in the app

</td>
</tr>
</table>

## One app for everything

Every option lives in the Veilo app and applies live — glass style, tint, edge shine,
blur, tile rows, tile names, notification glass, home-screen widgets and folders, and every
volume panel setting. The app shows whether the module is running and lets you restart
SystemUI. The pencil in the control centre is kept for what it does best: arranging
your cards and tiles.

## Requirements

| | |
| --- | --- |
| **System** | Samsung One UI 9 (Android 17) |
| **Root** | Required |
| **Framework** | LSPosed with libxposed API 101 or newer |
| **Scope** | System UI · System Framework · One UI Home |
| **Tested on** | Galaxy S23 (SM-S911B) |
| **Languages** | 22 — English, Português, Español, Français, Deutsch, Italiano, Русский, Українська, Polski, Čeština, Nederlands, Svenska, Türkçe, Indonesia, العربية, हिन्दी, 日本語, 한국어, 简体中文, 繁體中文, Tiếng Việt, ไทย |

## Install

1. Download `Veilo-*.apk` from the **[latest release](https://github.com/AurelioMo/veilo/releases/latest)** and install it.
2. In LSPosed, enable **Veilo** for **System UI**, **System Framework** and **One UI Home**.
3. Reboot once.
4. Open Veilo — the status card should read **Active in SystemUI**.

Pull down on the **left half** of the status bar for notifications and on the **right half**
for the control centre — on the lock screen too. You can move the split in the app
(**Control centre → Where a pull opens the control centre**, 20–80%).

## Updates

Veilo checks this repository for new releases whenever you open it, and you can check
manually under **About → Updates**. Updates are downloaded straight from GitHub and are
only installed after the SHA-256, the package name and the signing key all match. With
root the update installs silently; without it, Android's installer asks for confirmation.
Restart SystemUI afterwards to load the new module code.

If you are on **3.1.2 or an earlier 3.x build**, the old updater checks the legacy
channel and offers **Veilo 3.9.9** first. Install it — it goes over the existing app and
keeps your settings — then open Veilo and accept the **4.0.0** update. You can also install
the 4.0.0 APK from the latest release directly over the old version.

If you already installed 4.0.0 build 402, you are on 4.0.0 already; build 403 is the same
code with the **Violeta** name and does not need a separate update.

## FAQ

<details>
<summary><b>The app says "Waiting for SystemUI"</b></summary>

Check that the scopes (System UI and System Framework) are enabled in LSPosed and reboot.
After updates, restarting SystemUI from the app is enough.
</details>

<details>
<summary><b>Widgets or folders are not glass</b></summary>

Enable **One UI Home** in Veilo's LSPosed scope, then switch **Glass widgets** or
**Glass folders** off and on in the app — it restarts the home screen for you.
</details>

<details>
<summary><b>The control centre disappeared</b></summary>

Veilo switches its control centre off after three SystemUI crashes caused by it and
keeps the stock panel. Remove the cause (usually another module hooking the same panel),
then re-enable it as root and restart SystemUI:

```sh
su -c rm /data/user_de/0/com.android.systemui/files/veilo_crashes
```
</details>

<details>
<summary><b>I see two volume panels or two control centres</b></summary>

Another module is still active. Disable the other module that replaces the same panel.
</details>

<details>
<summary><b>Reporting a bug</b></summary>

Open Veilo → **System** → **Full report**, then tap **Share as file**. The report is
saved in Downloads and includes the Veilo version, device, One UI and LSPosed details
plus the latest System UI snapshot; it has no notification or message text. Attach the
file to the issue. Please don't post screenshots with personal notifications, accounts
or serial numbers.
</details>

## Thanks

- **jfo5** (Discord) — bug hunting and testing. Many of the fixes in Veilo came from their reports.
- **jiggymcballs** (Telegram) — tester on One UI 9.5 (Galaxy S26 Ultra). The 4.0.5 and 4.0.6 fixes came from their reports and test builds.
- **sforsbergg** — reported the update dialog that hid its buttons behind long notes (#36).
- **qann1st** — reported the Samsung charging current unit and provided the measurements (#37).
- **[sampple-korea](https://github.com/sampple-korea)** — [Dynamic Island](https://github.com/sampple-korea/dynamicisland) (MIT License, © 2026 sampple-korea), included in Veilo.

<br>

<div align="center">

Made by **[Aurélio](https://github.com/AurelioMo)**

</div>

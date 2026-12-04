<div align="center">

<img src="screenshots/banner.png" width="700" alt="Soulsmith, build planner for Deadlock">

**A build planner for Deadlock, made for your phone.**

Plan your item and ability builds before a match, follow them during the game, and share them
with a short code or a QR code.

`Closed alpha` · Android · Coming soon to Google Play

</div>

---

## Screenshots

| Home | Build | In-game mode | Build summary |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/home.png" width="200" alt="Home"> | <img src="screenshots/build.png" width="200" alt="Build"> | <img src="screenshots/ingame.png" width="200" alt="In-game mode"> | <img src="screenshots/summary.png" width="200" alt="Build summary"> |

<!-- Optional: a short GIF of the app in use -->
<!-- ![Soulsmith in use](screenshots/demo.gif) -->

## Features

- **Build editor.** Choose the items for each phase of the match, from Early game to Super Late,
  plus an Optional group. Set the order of your ability points and pick the Powerups for the
  bridge buffs.
- **Share by code.** Any build becomes a short code, a full code or a QR code that opens the
  build on another phone.
- **Import from the game.** Paste a build code copied in Deadlock. The app decodes it
  (zstd + protobuf) and keeps the item buy order, the ability points and the tags.
- **In-game mode.** Keeps the screen on and shows the next item to buy and the next ability
  point. It also tracks the souls you spent and your 12 item slots, and suggests what to sell
  when the slots are full.
- **Reorderable screens.** Drag items, phases and whole sections into the order you want.
- **Hero data.** Every hero's abilities, upgrades and stats match the game. Item cards look like
  the in-game shop.
- **Patch alerts.** A build is flagged when a new patch changes one of its items or its hero,
  and you see what changed.
- **5 languages.** English, Spanish (Latin America), Portuguese, Russian and Simplified Chinese.
  Item and ability names come from the game's official translations.
- **Compare builds** side by side, including how many souls each one invests in Weapon, Spirit
  and Vitality.
- **Build summary images** in three layouts (Classic, Desktop and Mobile), ready to post.
- **Themes and backup.** Several themes, each with a light mode, and a backup of every build to
  a file or Google Drive.

## Built with

- **HTML, CSS and JavaScript.** Plain JavaScript with no framework, split into modules and
  bundled into one self-contained page.
- **Android.** The app is built in Android Studio. A WebView shows the page and native bridges
  handle saving images, opening and saving files, the back gesture and edge-to-edge display.
- **Google Play Billing** for an optional one-time supporter purchase.
- **Python scripts** turn the game data into the app's data files and apply each patch.
- **Playwright** for automated tests in Chromium.
- **Data sources:** [deadlock.wiki](https://deadlock.wiki),
  [deadlock-api.com](https://deadlock-api.com) and the game's official localization files.

## Status

Soulsmith is in **closed alpha** on Google Play. The public release is coming soon.

<!-- After launch, replace the lines above with:
[<img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="80">](PLAY_STORE_LINK)
-->

## Changelog

Versions follow `major.minor.patch`. A new feature bumps the minor number and a fix bumps the
patch number.

| Version | Date | Highlights |
|---|---|---|
| **0.32** | Nov 2026 | Closed alpha on Google Play; game data for the Nov 27 and Nov 29 patches |
| **0.31** | Nov 2026 | Patch age in alerts; Secondary Fire stats; game terms in every language |
| **0.30** | Nov 2026 | Google Play Billing; privacy policy and store listing in 5 languages |
| **0.29** | Nov 2026 | In-game mode suggests items to sell; 12-slot item bar |
| **0.27** | Nov 2026 | Android Studio project (Android 16, predictive back, edge to edge); code split into modules |
| **0.26** | Nov 2026 | Starts in the device's language |
| **0.24** | Nov 2026 | "Report a problem" with device and error details |
| **0.22** | Nov 2026 | Themes, build history, patch alerts, notes, summary templates |
| **0.21** | Nov 2026 | Backup and restore of all builds |
| **0.20** | Nov 2026 | Game-style item details, translated into 5 languages |
| **0.18** | Nov 2026 | Spanish, Russian and Chinese from the game's official translations |
| **0.15** | Nov 2026 | Investment bars and bonuses in In-game mode |
| **0.14** | Nov 2026 | Select several builds; compare 2 or more |
| **0.12** | Nov 2026 | Import builds from the game's code |
| **0.9** | Nov 2026 | Ability descriptions with the game's formatting and icons |
| **0.1** | Nov 2026 | First Android APK |
| **Alpha** | Nov 2026 | Prototypes as *Deadlock Build Maker*: build editor, codes, QR, In-game mode |

## Contact

soulsmith.app@proton.me

---

<sub>Soulsmith is a fan-made project and is not affiliated with or endorsed by Valve.
Deadlock and its assets are property of Valve Corporation.</sub>

<sub>© 2026 Soulsmith. All rights reserved. The source code is private.</sub>

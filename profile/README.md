<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://sleepywear.github.io/brand/dark/horizontal-480.png" />
    <img src="https://sleepywear.github.io/brand/light/horizontal-480.png" width="300" alt="sleepywear" />
  </picture>
</h1>

Your Oura ring, read straight over Bluetooth by an app on your own iPhone. No account, no subscription and no cloud of ours: the pairing key stays in your iCloud Keychain and the data on your phone, with an optional backup in your own iCloud. A sibling of [sleepypod](https://github.com/sleepypod) and [seedypod](https://github.com/seedypod).

<p align="center">
  <a href="https://github.com/sleepywear/ios"><img src="https://img.shields.io/badge/sleepywear-iOS-7356bf" alt="sleepywear iOS" /></a>
  <a href="https://sleepywear.vercel.app"><img src="https://img.shields.io/badge/docs-sleepywear.vercel.app-blue" alt="sleepywear guides" /></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://sleepywear.github.io/media/ios-sleep-dark.png" />
    <img src="https://sleepywear.github.io/media/ios-sleep-light.png" width="29%" alt="sleepywear Sleep tab with sample data" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://sleepywear.github.io/media/ios-heart-dark.png" />
    <img src="https://sleepywear.github.io/media/ios-heart-light.png" width="29%" alt="sleepywear Heart tab with sample data" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://sleepywear.github.io/media/ios-activity-dark.png" />
    <img src="https://sleepywear.github.io/media/ios-activity-light.png" width="29%" alt="sleepywear Activity tab with sample data" />
  </picture>
</p>

<p align="center"><sub>Sleep, Heart and Activity with sample data. sleepywear is independent of Oura.</sub></p>

## Repositories

### [sleepywear iOS](https://github.com/sleepywear/ios)

<p align="center">
  <a href="https://github.com/sleepywear/ios/actions/workflows/ci.yml"><img src="https://github.com/sleepywear/ios/actions/workflows/ci.yml/badge.svg?branch=dev" alt="iOS build and Rust tests" /></a>
  <a href="https://codecov.io/gh/sleepywear/ios"><img src="https://img.shields.io/codecov/c/github/sleepywear/ios/dev?label=Rust%20core" alt="Rust core coverage" /></a>
  <a href="https://github.com/sleepywear/ios/releases/latest"><img src="https://img.shields.io/github/v/release/sleepywear/ios?sort=semver" alt="Latest source release" /></a>
  <a href="https://github.com/sleepywear/ios/blob/dev/LICENSE"><img src="https://img.shields.io/badge/License-AGPL_v3-blue.svg" alt="AGPL v3 license" /></a>
</p>

The iPhone app. Pairs with a factory-reset ring or an existing key, syncs the ring's history into a local SQLite database, and shows each night's stages, vitals and movement, your heart through the day, activity and the ring itself. Every figure it works out cites the published studies behind it. On rings that leave analysis to the phone, it estimates sleep stages, reads breathing from the heartbeat's rhythm, and fills in blood oxygen. Optional background sync, iCloud backup, and an iCloud Drive folder of SQLite and CSV files for other apps.

**Stack:** Swift 6, SwiftUI · iOS 26+ · Rust via UniFFI

### [open-oura](https://github.com/sleepywear/open-oura) and [open-health](https://github.com/sleepywear/open-health)

<p align="center">
  <a href="https://github.com/sleepywear/open-oura/commits/main"><img src="https://img.shields.io/github/last-commit/sleepywear/open-oura/main?label=open-oura%20updated" alt="open-oura last commit" /></a>
  <a href="https://github.com/sleepywear/open-health/commits/main"><img src="https://img.shields.io/github/last-commit/sleepywear/open-health/main?label=open-health%20updated" alt="open-health last commit" /></a>
  <a href="https://github.com/sleepywear/open-oura/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT license" /></a>
</p>

The ring library the app is built on: the BLE protocol, sync, event decoders, the event store and the analysis behind the summaries. Forks of [Th0rgal/open_oura](https://github.com/Th0rgal/open_oura) and [Th0rgal/open_health](https://github.com/Th0rgal/open_health) (MIT), pinned by the app so fixes can land here first and go upstream.

**Stack:** Rust

### [sleepywear.github.io](https://github.com/sleepywear/sleepywear.github.io)

<p align="center">
  <a href="https://github.com/sleepywear/sleepywear.github.io/actions/workflows/ci.yml"><img src="https://github.com/sleepywear/sleepywear.github.io/actions/workflows/ci.yml/badge.svg?branch=main" alt="Site build and browser tests" /></a>
  <a href="https://github.com/sleepywear/sleepywear.github.io/actions/workflows/pages.yml"><img src="https://github.com/sleepywear/sleepywear.github.io/actions/workflows/pages.yml/badge.svg?branch=main" alt="GitHub Pages deployment" /></a>
  <a href="https://sleepywear.vercel.app"><img src="https://img.shields.io/badge/docs-sleepywear.vercel.app-blue" alt="sleepywear guides" /></a>
</p>

The documentation site: getting started, a guide to every screen, the methods and evidence behind each figure, and the developer reference.

**Stack:** Next.js, Nextra

## How it fits together

```mermaid
graph TD
    RING["Oura ring"]
    subgraph Phone ["iPhone"]
        APP["sleepywear iOS<br/><i>Swift</i>"]
        CORE["sleepywear-core<br/><i>Rust · UniFFI</i>"]
        LIB["open-oura / open-health<br/><i>Rust</i>"]
        DB["SQLite"]
    end
    ICLOUD["Your iCloud<br/><i>Keychain · backup · Drive folder</i>"]

    RING <-- "Bluetooth LE" --> APP
    APP --> CORE --> LIB --> DB
    APP -. "optional" .-> ICLOUD
```

Nothing leaves the phone except to your own iCloud, and only if you turn it on.

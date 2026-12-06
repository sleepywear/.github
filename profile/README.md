# sleepywear

Your Oura ring, read straight over Bluetooth by an app on your own iPhone. No account, no subscription and no cloud of ours: the pairing key stays in your iCloud Keychain and the data on your phone, with an optional backup in your own iCloud. A sibling of [sleepypod](https://github.com/sleepypod) and [seedypod](https://github.com/seedypod).

**Docs:** [sleepywear.vercel.app](https://sleepywear.vercel.app) · **License:** AGPL-3.0 · Not affiliated with Oura.

## Repositories

### [sleepywear iOS](https://github.com/sleepywear/ios)

The iPhone app. Pairs with a factory-reset ring or an existing key, syncs the ring's history into a local SQLite database, and shows each night's stages, vitals and movement, your heart through the day, activity and the ring itself. Every figure it works out cites the published studies behind it. On rings that leave analysis to the phone, it estimates sleep stages, reads breathing from the heartbeat's rhythm, and fills in blood oxygen. Optional background sync, iCloud backup, and an iCloud Drive folder of SQLite and CSV files for other apps.

**Stack:** Swift 6, SwiftUI · iOS 26+ · Rust via UniFFI

### [open-oura](https://github.com/sleepywear/open-oura) and [open-health](https://github.com/sleepywear/open-health)

The ring library the app is built on: the BLE protocol, sync, event decoders, the event store and the analysis behind the summaries. Forks of [Th0rgal/open_oura](https://github.com/Th0rgal/open_oura) and [Th0rgal/open_health](https://github.com/Th0rgal/open_health) (MIT), pinned by the app so fixes can land here first and go upstream.

**Stack:** Rust

### [sleepywear.github.io](https://github.com/sleepywear/sleepywear.github.io)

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

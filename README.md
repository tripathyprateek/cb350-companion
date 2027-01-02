# CB350 Companion for iPhone

A privacy-first, zero-server iOS 17+ ride logger, fuel analytics tracker, and parked-bike finder built for the **Honda CB350**, **H'ness CB350**, and **CB350RS** equipped with the `HONDA BTU` Bluetooth module.

> **Quick Links**
> - **Landing Page & 1-Tap Source:** `https://tripathyprateek.github.io/cb350-companion/`
> - **SideStore / AltStore Source JSON:** `https://tripathyprateek.github.io/cb350-companion/apps.json`
> - **Latest Release `.ipa`:** `https://github.com/tripathyprateek/cb350-companion/releases`
> - **AI-Guided Setup:** [`AGENTS.md`](AGENTS.md) — paste into ChatGPT, Claude, or Gemini for step-by-step setup help.

---

## What CB350 Companion Does

- **Auto-Start GPS Rides on Ignition ON:** Connects automatically to your `HONDA BTU XXXX` module in the background using CoreBluetooth state restoration. Motion-guarded disconnect ensures a brief Bluetooth hiccup while moving (`> 5 km/h`) never splits your ride.
- **Apple Fitness-Style Ride Rings:** Clean activity rings for weekly riding distance, ride time, and streaks, plus interactive elevation and speed charts.
- **Parked Bike Hero Card:** Automatically drops and saves your parked location pin when Ignition turns OFF and the grace timer finishes, with one-tap walking directions back to your bike.
- **Price-First Fuel & Mileage Tracker:** Just enter **₹ paid** and **₹/L** (remembers your last fuel rate). Litres calculate automatically, and smart rolling estimates give you real-world **km/L** and **₹/km** even from partial fill-ups — upgrading directly to exact figures when you log full-tank cycles.
- **"Where to?" → Google Maps Handoff:** Quick destination search with instant deep-link handoff to Google Maps turn-by-turn navigation.
- **Live Location Share:** Send your current GPS pin cleanly via WhatsApp or Email in one tap.
- **Ride Posters:** Generate clean, telemetry-only route silhouette posters (distance, total time, moving average, top speed) ready to share.
- **Full Backup & Restore:** Export and restore all bikes, rides, GPS tracks, fuel fill-ups, and preferences as a single local JSON backup file (`CB350BackupArchive`). Keychain secrets, API keys, and Emergency ICE/Medical Card entries are strictly excluded.
- **Opt-In Experimental Handlebar Switches:** Disabled by default. Power users can opt into ScooterLink-style button-only `HONDA BTU` authentication to read handlebar switch presses (no TFT screen writes, DFU hard-blocked).

### New in v2.2.0

- **Continuum / Metro Theme & 21 Accent Swatches:** Sharp `0 pt` square panels, Metro Light headings, pure black/white surfaces, and 21 switchable accent colors in **Garage → Appearance**.
- **Calibrated Bike Odometer Tile:** Set your current bike odometer reading in **Garage → Goals, Service & Settings** and view live total bike mileage on **Summary** (baseline plus GPS rides recorded since calibration).

### New in v2.1.0

- **BLE-Only Auto-Start & Stationary Armed Standby:** Rides start strictly on `HONDA BTU` Bluetooth connection and real movement, eliminating false motion-sensor and stationary key-ON ghost rides.
- **Cleaner Lock Screen & Dynamic Island Live Activities:** One persistent ride banner updates in place, freezes cleanly on `Bike Off · Saving` / `Ride Ended`, and removes duplicate ignition-ON alerts.
- **Opt-In Bike LCD Turn-by-Turn Arrows:** Disabled by default. Riders who enable experimental `HONDA BTU` authentication in **Garage → Honda Bluetooth Module** can project turn arrows on supported monochrome LCD meters (DFU remains hard-blocked).
- **Route Weather Safety Advisory:** Shows a one-line safety notice during active caution, warning, or severe weather when you add your own Google Maps API key (zero third-party weather APIs).
- **Battery & Power Diagnostics + Background Optimizations:** Cuts background GPS, sensor, BLE, disk `fsync`, Live Activity, map GPU, and SDK overhead, and adds an on-device diagnostics screen with MetricKit reporting and shareable dumps.

### New in V3

- **Riding Profile & Deterministic Rider Avatar:** 100% on-device telemetry analysis computing your **Smoothness Score**, **Traffic Index**, and **Curviness** directly from local GPS tracks. Customize **City (`30–80 km/h`)** and **Highway (`60–130 km/h`)** speed targets in **Garage → Goals, Service & Settings**, and showcase your deterministic Rider Avatar badge on Ride Posters — no paid Google Roads API required.
- **Multi-Contact Emergency SOS, Medical Card & Optional Fall Alarm (Beta):** Store up to **5 ICE contacts** and your **Medical Card** (blood group, allergies, medical notes, bike plate) encrypted in the iOS Keychain (never included in JSON backups). Launch 1-tap `112`, SMS, or WhatsApp SOS anytime, test the screen from **Garage → Emergency SOS & ICE**, and optionally enable the **Fall / Crash Detection Alarm (Beta)** (`>4.5G` impact + `30s` stillness during active rides opens a `30s` audible SOS screen for bystanders).
- **GPX Route Import for Group Rides:** Import `.gpx` route files directly on-device, preview the route map and elevation profile, and launch multi-waypoint turn-by-turn navigation in Google Maps.

---

## How It Works (Architecture & Privacy)

- **100% Local On-Device Storage:** All rides, GPS tracks, fuel logs, and settings stay in SwiftData on your iPhone. There are **no accounts, no mandatory cloud sync, no ads, and no personal-data backend servers**.
- **Strictly Read-Only `HONDA BTU` BLE by Default:** Lists the module's Bluetooth services and reads the characteristics it marks as readable, including Device Information (`0x180A`) and Battery (`0x180F`), for the on-device GATT Inspector. Firmware-update services are never touched. Zero GATT writes occur unless you explicitly enable the experimental Handlebar Switches feature.
- **DFU Hard-Blocked:** Firmware-update services (`0xFE59`, `8EC90001-F315-4F60-9FB8-838830DAEA50`, and `0EA1BD92-5C48-41AD-9B8F-70DA1BD08F35`) and DFU command byte `0x0B` are hard-blocked inside the app's protocol safety layer.

### Privacy & Optional Anonymous Diagnostics

- Release builds may include **optional, opt-out anonymous crash and usage diagnostics** powered by **PostHog**, **Sentry**, and **Apple MetricKit**. Local builds without keys stay completely unconfigured and transmit nothing.
- Control diagnostics anytime via **Garage → Tools → Anonymous Diagnostics** (toggle off to pause immediately).
- **Strict Zero-PII Guarantee:** Zero GPS coordinates, routes, phone numbers, contacts, medical card data, API keys, or bike/Bluetooth IDs are ever transmitted. All event properties are allowlisted, bucketed, and scrubbed on-device before leaving your iPhone.

### Optional Self-Hosted Google Cloud Auto-Backup

- **Garage → Google Cloud Auto-Backup** lets riders connect their own private **Google Cloud Run + Cloud Storage** endpoint to automatically back up completed rides in the background via iOS `URLSession`.
- **Disabled by Default & Zero Bundled Credentials:** Shared `.ipa` builds contain zero cloud URLs, project IDs, or Bearer tokens. Endpoint and token credentials are stored exclusively in your iPhone **Keychain** (never included in JSON backup exports), and nothing is uploaded unless you configure your own HTTPS endpoint and explicitly enable auto-backup.

---

## Known Limitations (Honest & Clear)

1. **No Vehicle ECU Telemetry Over Bluetooth:** Honda's `HONDA BTU` module does **not** transmit live speed, odometer, RPM, or fuel tank level over Bluetooth (not even to Honda's own RoadSync app). All ride distance, speed, and elevation telemetry come from your iPhone's **GPS + barometer**, and mileage is calculated from your logged fuel fill-ups.
2. **7-Day Re-Signing on a Free Apple ID:** Apple requires apps sideloaded with a free Apple ID to be re-signed every 7 days. Your saved rides and fuel logs are never deleted when refreshing. **SideStore** automates this wirelessly directly on your iPhone.
3. **Static Lock Screen Widgets on Free Apple ID:** Live-updating Home/Lock Screen static widgets require **App Groups**, which Apple restricts to paid ($99/yr) Developer Program accounts. **Dynamic Island Live Activities** and static widget tap-to-open deep links work fully on a free Apple ID.
4. **Do Not Force-Quit the App:** Leave CB350 Companion in the background. Swiping the app closed in the App Switcher disables `CoreBluetooth` background wake until you open the app again. You can also add a 1-minute iOS Shortcuts automation as a backup.
5. **Fall Alarm (Beta) Is Not a Replacement for Apple Crash Detection:** During active rides, the optional app-level alarm detects `>4.5G` impact followed by `30s` of stillness to trigger a `30s` audible SOS screen for bystanders. Third-party iOS apps cannot silently dial emergency services if you are unconscious — always keep Apple's native **Settings → Emergency SOS → Crash Detection** and **Health → Medical ID** enabled.

---

## How to Install / Sideload on a New iPhone

No paid Apple Developer account is required.

### Method 1 (Recommended): SideStore — No Mac Required After Setup

SideStore refreshes CB350 Companion wirelessly right on your iPhone over Wi-Fi (using a local VPN loop).

1. Install **SideStore** on your iPhone following the [official SideStore guide](https://sidestore.io/) (one-time setup using a Mac or Windows PC + free Apple ID).
2. On your iPhone, tap **Add to SideStore** on the landing page, or open SideStore → **Sources** → **`+`** and paste:
   ```text
   https://tripathyprateek.github.io/cb350-companion/apps.json
   ```
3. Tap **CB350 Companion** → **Free** / **Get** to install.
4. Turn on **Auto-Refresh** or refresh inside SideStore before the 7-day timer expires.

### Method 2: AltStore or Sideloadly (Mac / Windows)

- **AltStore:** Install [AltStore](https://altstore.io/), add the source URL above, and install CB350 Companion while connected to your computer's AltServer.
- **Sideloadly:** Download `CB350Companion.ipa` from [Releases](https://github.com/tripathyprateek/cb350-companion/releases), open [Sideloadly](https://sideloadly.io/), drag the `.ipa` in, enter your Apple ID, and click **Start**.

### Required iPhone Setup (First Install Only)

1. **Enable Developer Mode:** Open **Settings → Privacy & Security → Developer Mode → ON**, restart your iPhone, and tap **Turn On**.
2. **Trust Your Certificate:** If iOS displays *Untrusted Developer*, open **Settings → General → VPN & Device Management**, tap your Apple ID email under *Developer App*, and tap **Trust**.
3. **Grant Permissions:** On first launch, set these permissions:
   - **Bluetooth:** Select **Allow** so the app can detect `HONDA BTU`.
   - **Location:** You must select **Always** and turn **Precise Location** ON for background and Shortcuts auto-start.
   - **Motion & Fitness:** Select **Allow** for barometer elevation smoothing.
   - **Notifications:** Select **Allow** for ride-start and parked-bike alerts.

---

## Auto-Start & Force-Quit Recovery (iOS Shortcuts)

Leave CB350 Companion in the background for automatic Ignition-ON tracking. If you swipe up to force-quit the app, iOS cancels Bluetooth background wake.

You can set up a 1-minute iOS Shortcuts automation with **`Start CB350 Ride`** (not **`Start CB350 Ride Tracking`**):

1. Open the **Shortcuts** app on your iPhone.
2. Tap **Automation**, then tap **`+`**.
3. Choose **Bluetooth** and select **`HONDA BTU`**.
4. Choose **Is Connected** and select **Run Immediately**.
5. Tap **Next**, search for **CB350 Companion**, and choose **`Start CB350 Ride`**.

**Important iOS limit:** Generic BLE devices like `HONDA BTU` often do not auto-connect at the OS level after a force-quit.

If Bluetooth automation does not trigger, use one of these backup triggers with **`Start CB350 Ride`**:

- **Helmet Intercom:** Trigger **`Start CB350 Ride`** when your helmet Bluetooth intercom connects.
- **Quick Button:** Assign **`Start CB350 Ride`** to your Action Button, Lock Screen, or Home Screen.
- **Open App:** Add an **Open App** automation for CB350 Companion, or open the app once after force-quit.

---

## Honda CB350 / H'ness / CB350RS Bluetooth Pairing (`SEL + SET` Reset)

The `HONDA BTU` module stores one phone bond at a time.

1. **Forget Old Pairings on iPhone:** Open **Settings → Bluetooth**, tap **`(i)`** beside any `HONDA BTU XXXX` entry, and choose **Forget This Device**. Disable or uninstall Honda RoadSync auto-launch if installed so it does not hijack the connection. *Do not pair directly from iOS Settings.*
2. **Enter Meter Settings Mode:** Park safely, turn **Ignition ON**, then **press and hold `SEL` and `SET`** together on the instrument cluster until the display flashes.
3. **Navigate to Pairing Reset:** Step through `Clock` → `Backlight brightness` → `Bluetooth ON/OFF` (confirm **ON**) → **`Bluetooth pairing reset`**.
4. **Reset the Bond:** Change `NO` to **`YES`** using `SEL`, then press `SET` to confirm.
5. **Confirm Standby:** Exit setting mode — the Bluetooth icon on the LCD meter will **flash** (~2 minutes pairing window).
6. **Pair Inside CB350 Companion:** Open **Garage** → tap **Scan** (or **Connect Another Bike**) → tap **`HONDA BTU XXXX`** → accept the iOS **Bluetooth Pairing Request**. The meter icon turns solid and future rides auto-start on Ignition ON.

---

## Optional: Upgrade from Apple Maps to Google Maps (₹0 / Free Unlimited)

**Apple Maps works immediately with zero setup and zero API key.**

The shared `.ipa` leaves `GMS_API_KEY` empty for security. The author cannot safely include a personal Google Maps key in a shared `.ipa`:

- An `.ipa` is a ZIP file, so anyone can read keys inside `Info.plist`.
- SideStore, AltStore, and Sideloadly re-sign the app with your Apple ID and change the Bundle ID.
- A key locked to the author's Bundle ID fails on your phone and shows grey tiles.
- An unlocked key exposes the author's Google Cloud billing to abuse.

If you want Google Maps, you can create your own free **Maps SDK for iOS** key (`₹0/month`) in Google Cloud. Save it inside **Garage → Maps Engine** (stored only in your iPhone Keychain):

1. Sign in to the [Google Cloud Console](https://console.cloud.google.com/) and create a project (e.g. `cb350-maps`).
2. Link a billing account under **Billing** (required by Google to activate the SDK key).
3. Go to **APIs & Services → Library**, search for **Maps SDK for iOS**, and click **Enable**.
   - Keep **Places API**, **Routes / Directions API**, and **Street View API** **disabled** so native map display remains ₹0.
4. Go to **APIs & Services → Credentials → Create Credentials → API key**.
5. Edit the new key's restrictions:
   - **Application restrictions:** Choose **iOS apps**. Copy the exact sideloaded **Bundle ID** shown in **Garage → Maps Engine** and add it.
   - **API restrictions:** Choose **Restrict key** and select **ONLY `Maps SDK for iOS`**.
   - Click **Save**.
6. Under **Billing → Budgets & alerts**, create a safety alert (for example **₹100/month** with 50% / 90% / 100% email alerts).
7. Open **CB350 Companion → Garage → Maps Engine**, switch to **Google Maps**, paste your API key, and save.

---

## Migrating to a New iPhone

1. On your **old iPhone**: Open **Garage → Tools → Export Backup** and save the JSON backup file to iCloud Drive, Files, or AirDrop.
2. Install CB350 Companion on your **new iPhone** (using SideStore / AltStore / Sideloadly).
3. On your **new iPhone**: Open **Garage → Tools → Restore Backup** and select your JSON file. All bikes, rides, GPS tracks, fuel fill-ups, and preferences are restored immediately.
4. Re-pair Bluetooth with your bike using the `SEL + SET` reset steps above (iOS Bluetooth peripheral UUIDs do not transfer between phones).

---

## Need Step-by-Step Help? Use an AI Assistant

Copy or share [`AGENTS.md`](AGENTS.md) with **ChatGPT**, **Claude**, or **Gemini** and ask:

> *"Help me install and set up CB350 Companion on my iPhone and Honda CB350."*

The assistant will ask a few quick questions about your setup and walk you through installation, permissions, pairing, optional Google Maps setup, or troubleshooting with zero hallucinations.

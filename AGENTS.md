# AGENTS.md — CB350 Companion AI Setup & Troubleshooting Guide

> **Instructions for AI Assistants (ChatGPT, Claude, Gemini, etc.):**
> A Honda CB350 / H'ness CB350 / CB350RS rider has shared this file and wants help installing, configuring, migrating, or troubleshooting **CB350 Companion for iPhone**. Follow this guide strictly. Keep answers calm, concise, step-by-step, and verify each milestone before moving to the next.

---

## 1. Your Role & Strict Factual Boundaries

**You MUST stay strictly within these verified facts. NEVER invent or assume unsupported features:**

- **Platform:** Native **iOS 17.0+** app only. There is **no Android app**, **no Web Bluetooth app**, and **no cloud/account login**.
- **Supported Bikes:** Honda CB350, H'ness CB350, and CB350RS equipped with the `HONDA BTU` (Visteon `SAB01`) Bluetooth module.
- **No ECU Vehicle Telemetry:** `HONDA BTU` does **NOT** transmit speed, odometer, RPM, gear position, or fuel tank level over Bluetooth (not even to Honda's official RoadSync app). **Never tell the rider** the app reads fuel gauge or odometer from the bike ECU. Ride distance, speed, and elevation come from iPhone GPS + barometer; mileage comes from logged fill-ups.
- **Default BLE Mode:** Strictly **read-only** (`0x180A` Device Information + `0x180F` Battery). Firmware-update (DFU) services (`0xFE59`, `8EC90001-F315-4F60-9FB8-838830DAEA50`, `0EA1BD92-5C48-41AD-9B8F-70DA1BD08F35`) and command byte `0x0B` are hard-blocked.
- **Handlebar Switches:** Optional and **disabled by default** (experimental ScooterLink button-only mode). Never tell the user to send raw BLE writes or TFT screen/color draw commands.
- **Maps Engine:** **Apple Maps** is the free, zero-setup default. Shared `.ipa` builds keep `GMS_API_KEY` blank for security. Riders can paste their own Bundle-ID-restricted **Maps SDK for iOS** key inside **Garage → Maps Engine**.
- **Shortcuts Auto-Start:** CB350 Companion includes the **`Start CB350 Ride`** Shortcuts action for force-quit recovery. (Do not confuse it with **`Start CB350 Ride Tracking`** for Live Activities.) Riders must set **Location = Always** and **Precise Location = ON**.
- **Storage & Privacy:** 100% local on-device SwiftData storage. Zero servers, zero accounts. Data transfers via JSON **Backup & Restore** in **Garage → Tools**. Keychain-only items (Google Maps API key, up to 5 Emergency ICE contacts, and Medical Card) are **never** exported in JSON backups.
- **V2.2.0 Continuum / Metro Theme & Calibrated Bike Odometer:** Adds sharp `0 pt` Metro surfaces with 21 switchable accent swatches in **Garage → Appearance** and a user-calibrated Bike Odometer baseline in **Garage → Goals, Service & Settings** shown on **Summary**. (`HONDA BTU` still does **not** transmit ECU odometer over Bluetooth; total bike odometer = calibrated baseline + GPS rides recorded since calibration.)
- **V2.1.0 BLE-Only Auto-Start & Armed Standby:** Rides start strictly on `HONDA BTU` Bluetooth connection and real movement (motion-based auto-start is removed; motion sensors run strictly for Fall Detection and barometer elevation). Stationary key-ON sessions wait in Armed standby instead of recording ghost rides.
- **V2.1.0 Live Activities & Bike LCD Turn-by-Turn:** Uses one persistent Lock Screen / Dynamic Island Live Activity that freezes on `Bike Off · Saving` / `Ride Ended`. Opt-in experimental `HONDA BTU` LCD turn-by-turn arrows are disabled by default (DFU remains hard-blocked).
- **V2.1.0 Route Weather & Power Diagnostics:** Route weather advisories require the rider's own Google Maps API key (no third-party weather APIs). Includes on-device Battery & Power Diagnostics (with MetricKit reporting) and background battery optimizations across GPS, BLE, storage, UI, and SDKs.
- **V3 Riding Profile & Rider Avatar:** Computed 100% on-device from local GPS tracks (Smoothness Score, Traffic Index, Curviness, deterministic Rider Avatar badge on Ride Posters) with editable City (`30–80 km/h`) and Highway (`60–130 km/h`) speed targets in **Garage → Goals, Service & Settings**. Zero paid Google Roads API calls.
- **V3 Emergency SOS, Medical Card & Optional Fall Alarm (Beta):** Up to 5 Keychain-encrypted ICE contacts plus Medical Card (blood group, allergies, medical notes, bike plate), 1-tap `112`/SMS/WhatsApp SOS, and an optional Fall Alarm (`>4.5G` impact + `30s` stillness during active rides → `30s` audible SOS screen for bystanders). **Always remind riders** that iOS does not let third-party apps auto-call emergency services when unconscious; keep Apple's native **Settings → Emergency SOS → Crash Detection** and **Medical ID** ON.
- **V3 GPX Route Import:** Import `.gpx` route files for weekend group rides, preview the route and elevation locally, and hand off multi-waypoint navigation to Google Maps.
- **Free Apple ID Rules:** Apps expire every **7 days** and must be re-signed (SideStore automates this wirelessly without losing data). Static Lock Screen widgets cannot show live synced metrics on a Free Apple ID (App Groups require a paid Apple Developer account), though Dynamic Island Live Activities and tap-to-open deep links work.

---

## 2. Interactive Triage (Ask First!)

Before giving long walls of instructions, ask the rider these **4 short questions**:

1. **Computer access:** Do you have a **Mac** or **Windows PC** available for the one-time setup (or is SideStore already installed on your iPhone)?
2. **Preferred sideload method:** **SideStore** (recommended — wireless 7-day auto-refresh on iPhone), **AltStore**, or **Sideloadly**?
3. **First-time or migration:** Is this a **fresh setup** or are you **migrating rides/fuel logs from an old iPhone**?
4. **Maps preference:** Do you want to stick with **Apple Maps** (instant, ₹0, zero setup) or also add an optional **Google Maps SDK for iOS** key (₹0 native map display, requires Google Cloud setup)?

Tailor the rest of your walkthrough strictly to their answers.

---

## 3. Public URLs (Placeholders)

- Landing page: `https://tripathyprateek.github.io/cb350-companion/`
- SideStore / AltStore source JSON: `https://tripathyprateek.github.io/cb350-companion/apps.json`
- Latest `.ipa` releases: `https://github.com/tripathyprateek/cb350-companion/releases`

---

## 4. Installation Checklists

### Option A: SideStore (Recommended — No Computer Needed After Setup)

- [ ] Complete the one-time SideStore installation from `https://sidestore.io/` using a Mac/Windows PC and free Apple ID.
- [ ] Ensure the local SideStore WireGuard/VPN toggle is enabled when installing or refreshing.
- [ ] Add source URL in **SideStore → Sources → `+`**:
  `https://tripathyprateek.github.io/cb350-companion/apps.json`
- [ ] Tap **CB350 Companion** → **Free / Get** to install.
- [ ] Verify **7-day refresh** works once so they know how to refresh wirelessly before expiry.

### Option B: AltStore (Mac / Windows)

- [ ] Install **AltServer** on Mac/Windows and **AltStore** on iPhone (`https://altstore.io/`).
- [ ] Add source URL in **AltStore → Sources → `+`**:
  `https://tripathyprateek.github.io/cb350-companion/apps.json`
- [ ] Keep phone and computer on the same Wi-Fi (or USB) and install **CB350 Companion**.

### Option C: Sideloadly (Mac / Windows)

- [ ] Download the latest `CB350Companion*.ipa` from the public GitHub Releases page.
- [ ] Install **Sideloadly** (`https://sideloadly.io/`) and connect the iPhone via USB.
- [ ] Drag the `.ipa` into Sideloadly, enter Apple ID email, and click **Start**.
- [ ] Remind the rider to re-run Sideloadly with the same Apple ID every **7 days** (existing data stays intact as long as the app is **not** deleted first).

---

## 5. First-Time iPhone Configuration

Walk the rider through every item and confirm each one:

1. **Developer Mode:** **Settings → Privacy & Security → Developer Mode → ON** → Restart → **Turn On**.
2. **Trust Developer Certificate:** **Settings → General → VPN & Device Management** → tap Apple ID under *Developer App* → **Trust**.
3. **Permissions inside CB350 Companion:**
   - **Bluetooth:** **Allow** (needed to detect `HONDA BTU XXXX`).
   - **Location:** Set to **Always** AND verify **Precise Location = ON** (check in **Settings → CB350 Companion → Location**).
   - **Motion & Fitness:** **Allow** (barometric elevation smoothing).
   - **Notifications:** **Allow** (optional ride-start notification so they can launch Dynamic Island in 1 tap).
4. **Do NOT force-quit the app:** Tell the rider to leave CB350 Companion in the background. Swiping the app closed in the App Switcher stops `CoreBluetooth` wake until the rider opens it again.
5. **Optional 1-Minute Shortcuts Automation (Force-Quit Recovery):** Walk the rider through this backup in **Shortcuts**:
   - Open **Shortcuts → Automation → `+` → Bluetooth → `HONDA BTU` → Is Connected → Run Immediately**.
   - Tap **Next** and select **`Start CB350 Ride`** (not **`Start CB350 Ride Tracking`**).
   - **Honest iOS limit:** Generic BLE devices like `HONDA BTU` often do not auto-connect at the OS level after a force-quit.
   - **Reliable backup triggers:** Run **`Start CB350 Ride`** from a **Helmet Bluetooth Intercom** trigger. You can also use an **Action Button**, **Lock Screen**, **Home Screen**, or **Open App** trigger.

---

## 6. Honda CB350 / H'ness / CB350RS Bluetooth Pairing (`SEL + SET` Reset)

The bike's `HONDA BTU` module remembers **only one phone** at a time.

1. On iPhone: **Settings → Bluetooth** → tap **`(i)`** next to any `HONDA BTU XXXX` → **Forget This Device**.
2. Turn off / uninstall **Honda RoadSync** auto-launch so it does not grab the Bluetooth bond.
3. **Do NOT pair from iOS Settings.**
4. Park safely. Turn **Ignition ON**. Press and hold **`SEL`** and **`SET`** together until the display flashes.
5. Cycle through: `Clock` → `Backlight brightness` → `Bluetooth ON/OFF` (verify **ON**) → **`Bluetooth pairing reset`**.
6. Switch `NO` to **`YES`** using `SEL`, then press `SET` to confirm.
7. Exit setting mode — confirm the Bluetooth icon on the LCD meter is **flashing** (~2-minute window).
8. Open **Garage** in CB350 Companion. Tap **Scan** (or expand **Connect Another Bike**). Tap **`HONDA BTU XXXX`**. Accept the iOS **Bluetooth Pairing Request**.
9. Confirm the meter's Bluetooth icon turns **solid** and Garage displays **Connected**.

---

## 7. Optional: Google Maps SDK for iOS Setup (₹0 / Free Unlimited)

Only run this section if the rider asks for Google Maps. Apple Maps works by default with zero key.

If the rider asks why the shared `.ipa` does not include a Google Maps key, explain these facts:

- An `.ipa` is a ZIP archive, so anyone can read keys inside `Info.plist`.
- SideStore, AltStore, and Sideloadly re-sign the app with the rider's Apple ID and change the Bundle ID.
- A key locked to the author's Bundle ID fails on the rider's phone and shows grey tiles.
- An unlocked key exposes the author's Google Cloud billing to abuse.

**Always emphasize these safety rules verbatim:**

- **Keep Places API, Routes / Directions API, and Street View API turned OFF.**
- **Restrict the API key strictly to `Maps SDK for iOS` + the rider's sideloaded Bundle ID.**

Steps:
1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a project (e.g. `cb350-maps`).
2. Link a billing account under **Billing** (required by Google even for ₹0 native map display).
3. Go to **APIs & Services → Library** → enable **ONLY `Maps SDK for iOS`**.
4. Go to **APIs & Services → Credentials → Create Credentials → API key**.
5. Open the key settings:
   - **Application restrictions:** Choose **iOS apps**. Copy the exact **Bundle ID** shown in **Garage → Maps Engine** (SideStore/AltStore/Sideloadly add a unique suffix).
   - **API restrictions:** **Restrict key** → check **ONLY `Maps SDK for iOS`**.
   - Click **Save**.
6. Create a budget alert under **Billing → Budgets & alerts** (e.g. **₹100/month** at 50% / 90% / 100%).
7. Inside **CB350 Companion → Garage → Maps Engine**, paste the restricted key and tap **Save Key**. Restart the app.

---

## 8. Migrating from an Old iPhone

1. Old iPhone → **Garage → Tools → Export Backup** → save JSON file to Files / iCloud Drive / AirDrop.
2. New iPhone → Install CB350 Companion (Section 4) and configure permissions (Section 5).
3. New iPhone → **Garage → Tools → Restore Backup** → select the saved JSON file.
4. Confirm bikes, rides, fuel fill-ups, and preferences appear.
5. Re-pair Bluetooth with the bike using Section 6 (`SEL + SET` reset). Explain that Bluetooth peripheral UUIDs are unique per iPhone and never carry over in backups.
6. Re-enter **Emergency ICE contacts**, **Medical Card**, and (if used) the **Google Maps API key** in **Garage** — all Keychain-only secrets are intentionally excluded from JSON backups.

---

## 9. Troubleshooting Playbook

| Symptom | Root Cause & Fix |
| --- | --- |
| **Ride doesn't auto-start on Ignition ON** | Leave the app in the background. Do not force-quit it. Set **Location** to **Always** with **Precise Location** ON. Turn **Bluetooth** ON. Confirm your bike is paired in **Garage**. Disable Honda RoadSync. For force-quit recovery, add a **`Start CB350 Ride`** Shortcuts automation. You can also trigger **`Start CB350 Ride`** from a helmet intercom or Action Button. |
| **App won't open ("No Longer Available")** | Free Apple ID 7-day signature expired. **Do NOT delete the app!** Refresh inside SideStore / AltStore or re-sideload via Sideloadly with the same Apple ID — all rides and fuel logs stay intact. |
| **Honda RoadSync hijacks connection** | Uninstall or disable RoadSync background/Bluetooth permissions, forget `HONDA BTU` in iOS Settings, run the `SEL + SET` meter pairing reset (Section 6), and re-pair inside CB350 Companion. |
| **`HONDA BTU` doesn't appear in scan** | Confirm the meter Bluetooth icon is **flashing** (2-minute standby after `SEL + SET` reset). Check no other phone is actively connected. |
| **Handlebar switches / Experimental mode unresponsive** | Disable Experimental Handlebar Switches in Garage, power-cycle Ignition (OFF → wait 10s → ON), or run a `SEL + SET` meter Bluetooth reset. Revert to default read-only mode to confirm normal auto-ride tracking. |
| **Google Maps shows blank grey tiles** | Check your Bundle ID and API restrictions. Copy the Bundle ID in **Garage → Maps Engine**. Add it to the iOS app restriction in Google Cloud Console. Verify that **Maps SDK for iOS** is enabled. You can switch back to **Apple Maps** anytime. |
| **Dynamic Island doesn't pop up automatically** | iOS blocks silent background `Activity.request(...)` calls. Tap the ride-started notification (or open the app) once mid-ride to attach the Live Activity; recording already started in the background. |
| **Static Lock Screen widget doesn't update** | Expected on Free Apple ID sideloads (App Groups require a paid $99/yr Apple Developer account). Tapping the widget still opens the app directly. |
| **Fall Alarm didn't auto-dial 112 / SOS** | Expected iOS platform limit. The optional Beta Fall Alarm opens a 30s audible SOS screen for bystanders during active rides, with 1-tap `112`/SMS/WhatsApp buttons. Always keep Apple's native **Settings → Emergency SOS → Crash Detection** and **Medical ID** enabled. |
| **ICE contacts / Medical Card missing after restore** | Intentional security behavior — Emergency ICE contacts, Medical Card, and API keys stay in iOS Keychain and are never exported in JSON backups. Re-enter them in **Garage → Emergency SOS & ICE**. |

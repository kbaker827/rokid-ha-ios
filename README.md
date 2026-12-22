# Rokid HA HUD

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/goofoo)


> **🔵 Connectivity Update — May 2025**
> The glasses connection has been migrated from **raw TCP sockets** to
> **Bluetooth via the Rokid AI glasses SDK** (`pod 'RokidSDK' ~> 1.10.2`).
> No Wi-Fi port forwarding is needed. See **SDK Setup** below.

iOS app that connects to **Home Assistant** via WebSocket and streams live entity state to **Rokid AR glasses** (TCP) as a heads-up display.

```
Home Assistant ──WS :8123──▶ iPhone (RokidHA) ──Bluetooth/RokidSDK──▶ Rokid Glasses
```

## What's displayed

### On the Rokid glasses (TCP :8091)

A JSON line is pushed every 10 seconds (or immediately on alert):

```json
{"type":"hud","text":"Front Door: Closed  |  Motion: Clear  |  Temp: 72°F","count":3}
{"type":"alert","text":"🏃 Motion: Living Room"}
{"type":"alert","text":"🚪 Front Door: Open"}
```

### In the app

- **Dashboard** — Pinned entity tiles with live state; recent alerts list; glasses client count
- **Entities** — Full searchable/filterable entity browser; swipe to pin/unpin; swipe to toggle alerts
- **Glasses** — Live format preview on a glasses mockup; raw JSON output
- **Settings** — HA URL + long-lived token; format picker; auto-reconnect toggle

## Display formats

| Format | Description |
|--------|-------------|
| **Compact** | All pinned entities on one line: `Name: State  \|  Name: State` |
| **Multiline** | Each entity on its own line: `• Name: State` |
| **Minimal** | State values only: `Closed \| Clear \| 72°F` |

## SDK Setup

The glasses now connect over **Bluetooth via the Rokid AI glasses SDK** — no Wi-Fi port or TCP server needed.

The only thing left for each app is filling in the three credential constants (`kAppKey`, `kAppSecret`, `kAccessKey`) from [account.rokid.com/#/setting/prove](https://account.rokid.com/#/setting/prove), then running `pod install`.

1. **Get credentials** at <https://account.rokid.com/#/setting/prove> and paste them into the glasses Swift file:
   ```swift
   private let kAppKey    = "YOUR_APP_KEY"
   private let kAppSecret = "YOUR_APP_SECRET"
   private let kAccessKey = "YOUR_ACCESS_KEY"
   ```

2. **Install CocoaPods dependencies** from the repo root:
   ```bash
   pod install
   open *.xcworkspace   # always open the .xcworkspace, not .xcodeproj
   ```

3. *(Glasses now connect automatically over Bluetooth — no TCP port needed.)*

## Setup

1. Open `RokidHA.xcworkspace` in Xcode 15+ (after running `pod install`) 15+.
2. Set your team in Signing & Capabilities.
3. Build and run on iPhone (iOS 17+).
4. Grant local network permission when prompted.
5. In **Settings**:
   - Enter your Home Assistant URL (e.g. `http://homeassistant.local:8123`)
   - Paste a [long-lived access token](https://developers.home-assistant.io/docs/auth_api/#long-lived-access-token) from your HA profile
6. Tap **Reconnect** — the status dot turns green when authenticated.
7. Go to **Entities**, search for what you want, and swipe right to pin.
8. Optionally swipe left on pinned entities to toggle change alerts.
9. *(Glasses now connect automatically over Bluetooth — no TCP port needed.)*

## Home Assistant WebSocket protocol

| Step | Message |
|------|---------|
| Server → Client | `{"type":"auth_required"}` |
| Client → Server | `{"type":"auth","access_token":"<token>"}` |
| Server → Client | `{"type":"auth_ok"}` |
| Client → Server | `{"id":1,"type":"subscribe_events","event_type":"state_changed"}` |
| Client → Server | `{"id":2,"type":"get_states"}` |
| Server → Client | `{"id":2,"type":"result","result":[...entities...]}` |
| Server → Client | `{"type":"event","event":{"data":{"new_state":{...}}}}` |

A ping is sent every 30 seconds to keep the connection alive.

## Alert system

Entities with **alert on change** enabled push an immediate notification to the glasses whenever their state changes. Domain-specific emoji are used:

| Domain / Class | Alert example |
|----------------|--------------|
| Door / window  | 🚪 Front Door: Open |
| Motion         | 🏃 Motion: Living Room |
| Presence       | 🏠 Person is Home |
| Smoke          | 🔥 SMOKE DETECTED: Kitchen! |
| Moisture/flood | 💧 WATER: Basement! |
| CO             | ⚠️ CO DETECTED: Garage! |
| Lock           | 🔒 Front Lock: Unlocked |

## Requirements

- iOS 17.0+
- Xcode 15+
- Home Assistant instance (any version with WebSocket API)
- Long-lived access token from HA user profile
- Rokid AI glasses (paired via Bluetooth — no Wi-Fi needed) network (optional — app works standalone)

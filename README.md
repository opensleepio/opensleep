# OpenSleep — Local Control for 8 Sleep Pods

OpenSleep is a fork of [Free Sleep](https://github.com/throwaway31265/free-sleep)
that adds authenticated multi-user access, nightly analytics, comfort
management, and Home Assistant integration — all running locally on the Pod,
without the Eight Sleep cloud or official app.

Each Pod runs a small Linux computer inside it. OpenSleep installs a server
on that computer and talks to the hardware directly (Franken socket), giving
you full local control: temperatures, schedules, alarms, vitals, and more.

## [Installation Instructions](./INSTALLATION.md)

## Compatibility
- Pod 1 — Not compatible
- Pod 2 — Not compatible
- Pod 3 — Supported (with SD card, and no-SD-card FCC `2AYXT61100001` via JTAG/UART)
- Pod 4 — Supported
- Pod 5 — Supported

## Features

### Core (from Free Sleep)
- **App**: web UI for temperatures, schedules, alarms, and settings
- **Biometrics**: heart rate, HRV, breathing rate, movement, and sleep
  stages from the Pod's piezo/capsense sensors
- **Schedules**: per-day temperature/power/alarm schedules with vibration
  ramps, plus per-side ambient-compensation rule tables

### OpenSleep additions
- **Authenticated multi-user**: owner + partner accounts (scrypt, hashed
  session tokens, login lockout). Each user is bound to a bed side.
- **Nightly analytics**: occupancy-gated sleep scoring (duration,
  restlessness, heart rate, HRV), sleep staging, Insights page with
  hypnogram, vitals and bed-temperature charts, and a morning wrap-up
  email per user.
- **Sleeper annotations**: fell-asleep / woke-up / restless markers are
  ground truth — reports are re-scored against them, so in-bed time is
  never counted as sleep.
- **Comfort management**: reactive, per-side temperature adjustments when
  restlessness is detected, with outcome tracking and learned direction.
- **Seasonal offsets**: per-side meteorological-season shifts (winter /
  spring / summer / fall, ±10°F) applied to scheduled targets — set it
  once, then it becomes a seasonal thing.
- **90-day rolling retention**: derived data (vitals, temps, movement,
  sleep records) rotates out after 90 days; raw piezo/capsense buffers
  keep 6 hours. Streaming CSV/JSON export for anything you want to keep
  longer.
- **Managed AI (Insights, $4/mo or $39/yr)**: license-key mode for
  nightly AI insights and schedule proposals via `api.opensleep.io`.
  Daily insights by email, stored on the Pod; SMTP credentials are
  encrypted to the license key (no valid key → no email). Control,
  scoring, and storage never require a subscription; cancel anytime.
  Local/bring-your-own-key mode also available.
- **Network isolation**: runtime Settings toggle that blocks all WAN
  traffic (Eight Sleep included) while keeping the LAN, with explicit
  holes for managed AI / email only when enabled. Remote access is
  VPN-only (WireGuard) — never port-forward the Pod.
- **AI insights & schedule proposals**: an AI provider you configure —
  our managed Insights service, your own local LLM, or a bring-your-own
  API key. Keys stay server-side only. Nightly insights and temperature
  schedule proposals you review and apply (never auto-applied).
- **MQTT / Home Assistant**: occupancy, vitals, bed temperatures, and
  health sensors published over MQTT with discovery (credential-gated).
- **State-fault detection**: pump-no-flow, fan-idle, TEC-no-response,
  priming-low-water, telemetry-stale, and more, surfaced on the Status page.
- **Wireless console bridge**: an Atom S3 Lite on Wi-Fi exposes the Pod's
  UART as a web terminal / TCP console (`atom-console/`), for reboot-proof
  serial access without a cable. **Security warning**: the bridge's web
  terminal, WebSocket, and TCP console have no authentication — keep it on
  an isolated network, never exposed to the internet.
- **Persistent install**: survives Pod reboots via `/persistent/tracks`
  bind mounts and a U-Boot bash boot (`scripts/persistent/`).

## Development

```bash
# App
cd app && npm install && VITE_POD_IP=<pod-ip> npm run dev
# Server
cd server && npm install && npx prisma generate && npx prisma migrate deploy && npm run dev:local
# Nightly analytics (runs on a host with Pod access)
cd analytics && python3 nightly.py   # config: see analytics/README.md
```

## Credits

Forked from [Free Sleep](https://github.com/throwaway31265/free-sleep).
See [LICENSE.md](./LICENSE.md) for the original license terms.

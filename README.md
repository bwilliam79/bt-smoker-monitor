# bt-smoker-monitor

Live web dashboard, push alerts, and optional ESP-32 Bluetooth relay for NXE-series Bluetooth pellet smokers.

![Live Smoker Monitor dashboard showing the smoker chamber at 223 degrees Fahrenheit, Probe 1 at 166 degrees Fahrenheit, Probe 2 at 192 degrees Fahrenheit, and a three-hour temperature history chart.](docs/images/dashboard-hero.png)

`bt-smoker-monitor` runs as a self-hosted Python and FastAPI web server (typically in Docker on a Linux host on your home network). It polls an NXE-series Bluetooth Low Energy (BLE) smoker either through the host's own Bluetooth adapter or through a LAN-connected ESP-32 relay, streams live readings over WebSockets to desktop and mobile browsers, plots a 24-hour temperature chart, estimates probe finish times, and sends push notifications through `ntfy.sh`.

## Table of Contents

- [Features](#features)
- [Setup and run](#setup-and-run)
- [Configuration](#configuration)
- [Usage](#usage)
- [API](#api)
- [Troubleshooting](#troubleshooting)
- [User guide](#user-guide)
- [Maintainers](#maintainers)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Live WebSocket dashboard** with dark Pit Instrument styling, Smoker chamber card, Probe 1 and Probe 2 cards, 24-hour Chart.js history, and a collapsible diagnostic log panel.
- **Read-only chamber target and editable probe targets:** the Smoker target comes directly from the grill over BLE, while Probe 1 and Probe 2 targets (32 to 500 °F) are editable in the web UI and persisted in `/data/config.json`.
- **Finish-time ETA and stall detection:** linear regression over the last 4 hours of probe readings estimates time to target and flags stalls (temperature range less than 2.0 °F over 20 minutes).
- **In-browser audio alarms:** spoken and siren alerts for at-temp, over-temp, and under-temp events, with a per-card **Silence alarm** button on each alarming card.
- **Push notifications via `ntfy.sh`:** edge-triggered connect/disconnect alerts plus chamber and probe temperature alerts, with a built-in **Test** button in Settings.
- **Two radio modes:** **This server** (local Linux BlueZ adapter via `bleak`) or **ESP-32 relay** (LAN HTTP polling of an ESP-32 board placed near the grill, firmware in `firmware/esp32-relay/` and 3D-printable case in `hardware/esp32-case-v2/`).
- **Optional public-host login and API auth:** LAN access stays open while requests matching `PUBLIC_HOST` require a PBKDF2-SHA256 session login, and `AUTH_TOKEN` can lock down `/api/*`.
- **Installable PWA:** includes `manifest.json`, app icons, and `service-worker.js` for home-screen install on iOS and Android.

## Setup and run

### Prerequisites

- Linux host with Docker and Docker Compose (or Python 3.12+ with BlueZ for direct execution).
- Either a Bluetooth adapter accessible through D-Bus (`/run/dbus`) or an ESP-32 relay on the same LAN.

### Run with Docker Compose

1. Clone the repository and enter the directory:

```sh
git clone https://github.com/bwilliam79/bt-smoker-monitor.git
cd bt-smoker-monitor
```

2. Optional: create a `.env` file or set environment variables in `docker-compose.yml` (such as `PUBLIC_HOST`, `NTFY_TOPIC`, or `AUTH_TOKEN`).

3. Build and start the container:

```sh
docker compose up -d --build
```

`docker-compose.yml` uses `network_mode: host`, mounts `/run/dbus:/run/dbus` for BlueZ, bind-mounts `./data:/data` so settings persist in `./data/config.json`, and runs `server.py --interval 30 --port 8888`.

### Run directly with Python

```sh
pip install -r requirements.txt
python3 server.py --interval 30 --port 8888
```

### Optional ESP-32 BLE relay

If the server is too far from the smoker for reliable Bluetooth, flash the PlatformIO sketch in [firmware/esp32-relay/README.md](firmware/esp32-relay/README.md) onto an ESP-32 board, join its `smoker-relay` SoftAP at `http://192.168.4.1/` to configure your house Wi-Fi and device password, and switch **Connection** to **ESP-32 relay** in Settings. Printable enclosure files live in [hardware/esp32-case-v2/README.md](hardware/esp32-case-v2/README.md).

The smoker allows only one BLE connection at a time. Close the official phone app before this monitor connects, or the connection can fail. Do not flash the ESP-32 relay during a live cook.

### Updating

```sh
git pull
docker compose up -d --build
```

## Configuration

### Environment variables

| Variable | Description | Default | Required |
| --- | --- | --- | --- |
| `BT_ADAPTER` | Linux BlueZ adapter ID (for example `hci0` or `hci1`). | System default | No |
| `NTFY_TOPIC` | `ntfy.sh` topic for push notifications. | Disabled (`""`) | No |
| `PUBLIC_HOST` | Public hostname that requires session login (for example `smoker.example.com`). | `smoker.example.com` (placeholder) | No |
| `AUTH_TOKEN` | Shared secret required in the `X-Auth-Token` header on `/api/*` routes. | Unset (open) | No |
| `CORS_ORIGINS` | Comma-separated allowed CORS origins. | Localhost ports 8080/8888 and `https://smoker.example.com` | No |
| `ALLOWED_NETS` | Comma-separated CIDR subnets allowed for ESP-32 relay polling (SSRF guard). | RFC 1918 private ranges, loopback, and link-local | No |

### CLI flags

| Flag | Description | Default |
| --- | --- | --- |
| `--interval` | Poll interval in seconds. | `30` |
| `--port` | HTTP and WebSocket listen port. | `8080` (`8888` in `docker-compose.yml`) |
| `--address` | Hardcode a BLE address (for example `AA:BB:CC:DD:EE:FF`) to skip discovery. | Auto-discover `NXE*` |
| `--adapter` | Bluetooth adapter ID (overrides `BT_ADAPTER`). | `BT_ADAPTER` or default |
| `--ntfy-topic` | `ntfy.sh` topic (overrides `NTFY_TOPIC`). | `NTFY_TOPIC` |
| `--debug` | Enable verbose logging. | Off |

### Persistent config file

Settings saved from the web UI are stored in `/data/config.json` (the `./data` directory bind-mounted by `docker-compose.yml`). Keys include `connection`, `adapter`, `relay_host`, `ntfy_topic`, `probe_targets`, `allowed_nets`, and hashed public-login credentials (`login_user`, `login_salt`, `login_hash`).

## Usage

1. Open `http://<host>:8888` in a browser on your LAN (or `http://<host>:8080` if running `server.py` with its default port).
2. Check the status pill in the top-right header. It turns green (**Connected**) once a valid 20-byte NXE temperature packet arrives.
3. Read the **Smoker** chamber temperature and its read-only **Target** (set on the smoker itself).
4. Enter target temperatures in the **Probe 1** and **Probe 2** **Target** boxes to track ETAs, stall alerts, and notifications.
5. Tap anywhere on the page once after loading to unlock browser alarm audio. When an over-temp or under-temp siren sounds, select **Silence alarm** on the alarming card to mute that siren.
6. Select the gear icon to open **Settings** and configure the radio mode (**This server** or **ESP-32 relay**), `ntfy.sh` topic, or public-host login credentials. The app version (for example `v1.4.0`) appears at the bottom of the Settings dialog.
7. Expand **Log** at the bottom of the dashboard to view the smoker IP, relay or adapter details, poll interval, Bluetooth and Wi-Fi RSSI, last error, and recent events.

## API

| Method and path | Description |
| --- | --- |
| `GET /` | Serves the single-page web dashboard. |
| `GET /login`, `POST /login`, `POST /logout` | Public-host session login and logout (`sid` HttpOnly cookie, 7-day TTL). |
| `GET /api/state` | Returns the latest reading, connection status, and history metadata as JSON. |
| `GET /api/config`, `POST /api/config` | Reads or updates persistent settings (`connection`, `adapter`, `relay_host`, `ntfy_topic`, LAN-only `login_user` and `login_password`). |
| `POST /api/probe-targets` | Saves Probe 1 and Probe 2 UI target temperatures (32 to 500 °F or null to clear). |
| `GET /api/adapters` | Lists available local BlueZ adapters. |
| `GET /api/relays` | Scans the local subnet for ESP-32 relays responding on `/health`. |
| `POST /api/ntfy-test` | Sends a test push notification to the configured `ntfy.sh` topic. |
| `POST /api/clear-history` | Clears the 24-hour chart history, log buffer, probe ETA history, and notification flags. |
| `WS /ws` | Streams initial history and live readings to connected browsers. |

## Troubleshooting

- **Status stays "Waiting for smoker" in local mode:** confirm the smoker is powered on and advertising an `NXE*` BLE name, and check that `/run/dbus` is mounted (`/run/dbus:/run/dbus` in `docker-compose.yml`) and the host Bluetooth service is running. If you have multiple adapters, pick the right one under **Settings > Bluetooth Adapter** or set `BT_ADAPTER`.
- **ESP-32 relay shows offline or `/api/reading` returns `503`:** the relay returns `503` while scanning or when the smoker is powered off. Expand **Log** to inspect **Signal**, **Wi-Fi**, and **Last err** (polled from the relay's `/health` endpoint even during `503`).
- **Relay rejected by server:** `server.py` refuses non-LAN relay hosts by default. If your relay sits on a custom private subnet, add its CIDR to `ALLOWED_NETS`.
- **No sound on browser alarms:** browsers block audio until the page receives a user gesture. Tap anywhere on the page once after opening the dashboard.
- **Public login not prompting:** set `PUBLIC_HOST` to your actual reverse-proxied hostname (not the `smoker.example.com` placeholder) and configure a username and 8+ character password from your LAN in **Settings**.

## User guide

Read the complete illustrated guide in [docs/user-guide.pdf](docs/user-guide.pdf) (see also [docs/USER-GUIDE.md](docs/USER-GUIDE.md)). It includes a first-cook tutorial, step-by-step how-to guides for local Bluetooth, ESP-32 relay setup, alarms, `ntfy.sh` alerts, and public login, plus full API, alert threshold, and protocol reference tables.

## Maintainers

- [@bwilliam79](https://github.com/bwilliam79)

## Contributing

Issues and pull requests are welcome on GitHub. Keep changes focused, avoid committing secrets or personal network details, and run `python3 -m pytest` before opening a pull request.

## License

UNLICENSED. No license file is included in this repository.

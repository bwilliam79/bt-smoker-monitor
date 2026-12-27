# bt-smoker-monitor user guide

Version: rev 1.1, 2026-12-27
Change note: Rev 1.1 corrects the Compose data mount, blank ntfy topic behavior, history Clear buttons, stall threshold, and /logout method, and adds relay poll, endpoint, and one-connection notes.

The full illustrated user guide is published as a styled PDF at [docs/user-guide.pdf](user-guide.pdf).

## What is inside

- **Tutorial:** First cook in five minutes (start the container, verify the live connection, set probe targets, and unlock alarm audio).
- **How-to guides:** Local Bluetooth vs ESP-32 relay setup, SoftAP provisioning and OTA updates, probe target and ETA tracking, silencing alarms, `ntfy.sh` push notifications, public-host login, clearing history, and PWA installation.
- **Reference:** Annotated dashboard and Settings screenshots, environment variables and CLI flags, alert thresholds, HTTP and WebSocket API endpoints, RSSI signal bands, and troubleshooting.
- **Explanation:** BLE GATT packet decoding, relay architecture, ETA regression and stall detection, and the LAN vs public-host security model.

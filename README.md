# Transformer Protection Dashboard

This project monitors transformer anti-vandalism and theft protection systems.

## Open in VS Code

Open this folder:

```text
C:\Users\ASHRAF\OneDrive\Desktop\GALANTA PROJECTS\transformer-protection-dashboard
```

In VS Code, use **File > Open Folder** and select `transformer-protection-dashboard`.

## Open the dashboard

Open the dashboard:

[https://transformer-protection-46790.web.app](https://transformer-protection-46790.web.app)

The `OPEN_DASHBOARD.bat` launcher opens the local HTML file for demo use. Use the hosted URL for the live demonstration.

## Main files

- `index.html`: dashboard layout
- `styles.css`: main dashboard styles
- `overrides.css`, `green-theme.css`, `maintenance.css`: visual theme and maintenance-mode styles
- `app.js`: Firebase listeners, dashboard actions, transformer registration, and maintenance commands
- `firebase-config.js`: Firebase connection settings
- `database.demo.rules.json`: active public demonstration rules for the application paths
- `database.rules.json`: earlier restricted rules, retained for reference
- `firmware/ESP32_FIREBASE_EXAMPLE/ESP32_FIREBASE_EXAMPLE.ino`: ESP32 telemetry and alarm example
- `docs/FIREBASE_SETUP.md`: Firebase setup and database structure

## Current Firebase project

Project ID: `transformer-protection-46790`

Database URL: `https://transformer-protection-46790-default-rtdb.firebaseio.com`

The dashboard reads live transformer and alarm records from Firebase without signing in. It does not seed demo installations into the live database. Register TX-001 in the website before starting the ESP32; the firmware only updates an existing transformer record.

The default Blantyre demonstration locations are:

- TX-001: Blantyre CBD Substation (`-15.7861, 35.0058`)
- TX-002: Limbe Feeder (`-15.8188, 35.0644`)
- TX-003: Chileka Feeder (`-15.6792, 34.9741`)
- TX-004: Queen Elizabeth Central Hospital (`-15.7936, 35.0063`)

Use the Malawi locations selector in the left sidebar to filter the dashboard by Northern, Central, or Southern Region and then by district. The transformer selector in the sensor panel is filtered to the selected area and is the transformer target used by Maintenance mode.

When a transformer is selected, the Live telemetry panel reads its ESP32-compatible fields from Firebase: `pirMotion`, `earthWireIntact`, `buzzerActive`, `vibrationG`, `tiltDegrees`, and `gsmSignalDbm`. The dashboard derives alert states using the same vibration and tilt thresholds as the ESP32 example.

## ESP32 setup

1. Open `firmware/ESP32_FIREBASE_EXAMPLE/ESP32_FIREBASE_EXAMPLE.ino` in Arduino IDE.
2. Install the `Firebase ESP Client` library by Mobizt.
3. Replace `YOUR_WIFI_NAME` and `YOUR_WIFI_PASSWORD` in the sketch. No Firebase email or password is needed in this public demo mode.
4. Connect the ESP32.
5. Select the ESP32 board and COM port.
6. Click **Upload**.

The ESP32 publishes sensor values to `/transformers/TX-001` and alarm events to `/alarms`.

## Maintenance mode

Select a transformer and click **Maintenance mode**. The dashboard writes a command to `/commands/<ID>`. The ESP32 keeps recording sensor values but suppresses buzzer and alarm output while maintenance mode is active.

## Important security step

The active rules in `database.demo.rules.json` are for a short prototype demonstration. Anyone with the database URL can write telemetry, create alarms, or change maintenance commands, including disabling local alarm output on an ESP32 that obeys those commands. Do not use this mode on a transformer protection installation. The rules and updated website must be deployed. The updated example sketch only needs uploading if you choose to use that sketch; existing firmware may work after the rules change if it continues sending database requests. See [docs/FIREBASE_SETUP.md](./docs/FIREBASE_SETUP.md) for the exact steps.

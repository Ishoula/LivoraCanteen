 # PaymentSys

## Live Web Dashboard URL
http://157.173.101.159:9233

## Overview
PaymentSys is an embedded RFID/NFC payment system:
- An ESP device + MFRC522 reader scans MIFARE cards and publishes card status over MQTT.
- A Flask + Socket.IO web dashboard listens to MQTT events and allows top-ups and checkout.

## Project Structure
- **`main.py`**
  MicroPython firmware (WiFi + MQTT + MFRC522 read/write).
- **`mfrc522.py`**
  MFRC522 driver used by the firmware.
- **`server/app.py`**
  Flask dashboard backend + MQTT bridge + SQLite database.
- **`server/templates/dashboard.html`**
  Dashboard UI.

## Configuration
- **MQTT broker**: `157.173.101.159`
- **Team ID**: `livora27`
- **Dashboard port**: `9233`

## MQTT Topics
- **Card status (ESP -> Server)**: `rfid/livora27/card/status`
- **Card balance write confirmations (ESP -> Server)**: `rfid/livora27/card/balance`
- **Top-up / deduction commands (Server -> ESP)**: `rfid/livora27/card/topup`

## Run the Web Dashboard (Server)
1. Ensure Python dependencies are installed:
  - `flask`
  - `flask-socketio`
  - `paho-mqtt`
2. Start the server:
  - Run `server/app.py`
3. Open:
  - http://157.173.101.159:9233

## Run the Embedded Firmware (ESP + MFRC522)
1. Flash MicroPython to your board.
2. Copy `main.py` and `mfrc522.py` to the device filesystem.
3. Update WiFi in `main.py`:
  - `SSID`
  - `PASSWORD`
4. Boot the device and watch the serial output.

## MFRC522 Wiring (as used in `main.py`)
Firmware initializes the reader as:
- `sck=14`
- `mosi=13`
- `miso=12`
- `rst=4`
- `cs=5`

Make sure the MFRC522 module is powered at **3.3V**.

## Troubleshooting
- **No card detected**
  - Verify 3.3V power and common GND.
  - Confirm your wiring matches the pin numbers in `main.py`.
  - Confirm the dashboard and ESP use the same `TEAM_ID` and MQTT broker.
- **Auth/read fails**
  - Default key is `FF FF FF FF FF FF` (MIFARE Classic default). Your cards/sectors may use a different key.
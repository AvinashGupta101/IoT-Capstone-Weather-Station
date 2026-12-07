# IoT Capstone - Smart Weather Station

ESP32 + DHT22 based weather station with MQTT transport and live web dashboard.
**Live Dashboard:** https://avinashgupta101.github.io/IoT-Capstone-Weather-Station/dashboard/

## System Architecture
DHT22 Sensor -> ESP32 -> MQTT (HiveMQ Broker) -> Web Dashboard

- **Device:** ESP32 + DHT22
- **Transport:** MQTT - broker.hivemq.com, Topic: `iot/capstone/avinash/weather`
- **Dashboard:** `dashboard/index.html` (MQTT over WebSocket)

## How to Run

### 1. Firmware
1. Copy `firmware/secrets.h.example` to `firmware/secrets.h`
2. Fill your WiFi SSID / Password in `secrets.h`
3. Upload `firmware/main.cpp` to ESP32 (Arduino IDE / Wokwi)
4. Open Serial Monitor at 115200 baud

### 2. Dashboard
Open `dashboard/index.html` in browser OR enable GitHub Pages.
Dashboard will show Live Temperature & Humidity.

## Power & Reliability
- Data sent every 5 seconds (power saving, not continuous)
- Auto-reconnect logic for WiFi & MQTT in `reconnect()`
- Invalid DHT readings are discarded (isnan check)
- Secrets kept in `secrets.h`, never committed (see `.gitignore`)

## Data Format (JSON)
```json
{"temperature": 27.5, "humidity": 60.2}

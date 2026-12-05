# Architecture Diagram

```mermaid
flowchart LR
    A[DHT22 Sensor<br/>Temp + Humidity] --> B[ESP32<br/>main.cpp]
    B -->|MQTT JSON<br/>Every 5 sec| C[HiveMQ Broker<br/>broker.hivemq.com]
    C -->|MQTT over WebSocket| D[Web Dashboard<br/>dashboard/index.html]
    B -->|Serial 115200| E[Serial Monitor<br/>Debug]

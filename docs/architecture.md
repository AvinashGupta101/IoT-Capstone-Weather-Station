# Architecture Diagram

```mermaid
flowchart LR
    A[DHT22 Sensor] --> B[ESP32]
    B -->|MQTT JSON Every 5 sec| C[HiveMQ Broker]
    C -->|MQTT WebSocket| D[Web Dashboard]
    B -->|Serial 115200| E[Serial Monitor]

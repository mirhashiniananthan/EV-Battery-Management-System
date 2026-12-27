# System Architecture – EV Battery Management System

```mermaid
flowchart TD
    A[Battery Cell Voltage Inputs] --> B[ESP32 DevKit V4]
    B --> C[Battery Analysis Engine]
    C --> D[Fault Detection and Safety State Machine]
    D --> E[Relay Control]
    D --> F[16x2 LCD Display]
    C --> G[Risk Analysis]
    G --> K[Offline Telemetry Queue]
    K --> H[Blynk IoT Cloud]
    D --> H
    B --> I[Wi-Fi Connection]
    I --> H
    H --> J[Web Dashboard]
```

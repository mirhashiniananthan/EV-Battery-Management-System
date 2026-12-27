# Workflow Diagram – EV Battery Management System

```mermaid
flowchart TD
    A([System Start]) --> B[Initialize ESP32, LCD and Wi-Fi]
    B --> C[Read Battery Cell Voltages]
    C --> D[Analyze Cell Voltages]
    D --> E[Calculate Imbalance and Trend]
    E --> F[Detect Battery and System Faults]
    F --> G{Determine System State}
    G --> H[Control Protection Relay]
    G --> I[Update LCD Display]
    G --> J[Calculate Battery Risk Score]
    H --> K[Prepare Telemetry Event]
    I --> K
    J --> K
    K --> L{Network Available?}
    L -->|Yes| M[Send Current and Queued Data to Blynk]
    L -->|No| N[Store Event in Offline Queue]
    N --> O[Wait for Network Recovery]
    O --> L
    M --> P[Update Dashboard]
    P --> C
```

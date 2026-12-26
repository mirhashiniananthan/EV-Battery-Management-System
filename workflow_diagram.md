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
    K --> L[Send Data to Blynk]
    L --> M[Update Dashboard]
    M --> C
```

# Bug Log – EV Battery Management System

## Project Overview
**Project:** ESP32-Based EV Battery Management System  
**Platform:** Wokwi Simulation, ESP32 and Blynk IoT

## Issues Observed During Development

| ID | Issue | Action Taken | Status |
|---|---|---|---|
| BUG-01 | Blynk connection initially failed during early testing. | Updated connection handling using Blynk.connect(5000) and periodic reconnection. Successful connection was later observed. | Resolved |
| BUG-02 | Blynk queue-depth display sometimes showed 1 while Serial Monitor showed 0 remaining events. | Identified that queue-depth telemetry was sent before the event was removed from the local queue. | Known display issue; correction pending |

## Testing Notes

- Normal, FAILSAFE and SHUTDOWN states were tested in Wokwi.
- Simulated network outage and restoration were tested.
- Queued telemetry was successfully processed after simulated network restoration.
- Four simulated battery-cell inputs were used in the main project.

## Known Limitations

- The 16-cell scalability design has not been physically validated with 16 independent inputs.
- Network outage testing was simulated in software rather than by physically disconnecting Wi-Fi.
- Relay mismatch checking uses software output readback, not physical relay feedback.

## Conclusion

Issues observed during development were recorded and addressed where possible. Remaining known issues and testing limitations are documented transparently.

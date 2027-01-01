# Assumptions Document –  EV Battery Management System

## 1. Project Environment
- The project is developed and demonstrated using the Wokwi simulation platform.
- ESP32 DevKit V4 is used as the main controller.
- The Blynk IoT platform is used for remote monitoring.

## 2. Battery Cell Inputs
- The main simulation uses four potentiometers as simulated battery-cell voltage inputs.
- The current main project configuration uses CELL_COUNT = 4.
- The software architecture is designed to support changes in the configured cell count.
- The 16-cell software configuration has not been physically or independently validated using 16 sensor inputs.

## 3. Voltage Monitoring
- The configured cell-voltage operating limits are 3.00 V and 4.20 V.
- Voltage imbalance is calculated using the difference between the highest and lowest monitored cell voltages.
- The configured thresholds are simulation parameters and may require adjustment for a real battery pack.

## 4. Battery Analysis
- State of charge is currently assigned a simulation value of 70%.
- Discharge rate is currently assigned a simulation value of 1.5.
- These values are used by the adaptive-threshold calculation and are not measurements from a real battery pack.

## 5. Fault Detection and Safety
- The system uses software-based fault detection and safety states.
- The relay is represented by a simulated output.
- Relay mismatch detection uses software output readback, not physical relay feedback.
- The simulation demonstrates safety-state responses but does not establish real-world battery protection.

## 6. IoT Communication
- Blynk communication depends on network availability.
- The offline telemetry queue is stored in ESP32 simulation memory and has a capacity of 10 events.
- Network outage and restoration are demonstrated using software simulation.
- Queued events may be lost if the controller restarts before they are sent.

## 7. Testing Limitations
- Testing is performed in Wokwi rather than on a physical EV battery pack.
- No real battery charging, discharging or cell-balancing tests are claimed.
- Actual hardware performance and safety require separate validation.

## Conclusion
These assumptions define the scope and limitations of the EV Battery Management System simulation. They should be reviewed before adapting the design to physical battery hardware.

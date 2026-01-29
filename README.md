### Electric Vehicle Battery Management System (BMS) Simulation ###

## Overview
This project simulates a complete Battery Management System (BMS) for a Lithium-Ion cell using MATLAB/Simulink and Simscape. It models the electrical, thermal, and logic domains to validate safety and state estimation algorithms.

## Key Features
* Physics-Based Plant: Table-based Li-Ion battery model with dynamic voltage characteristics ($f(SOC, Temp)$).
* State Estimation: Coulomb Counting algorithm implemented via discrete integration to estimate State of Charge (SOC) in real-time.
* Fault Protection: Hard-logic safety system using S-R Flip-Flops (Hysteresis) to detect Under-Voltage/Over-Voltage faults and prevent "Voltage Bounce" oscillation.
* Thermal Management: Integrated thermal model including specific heat capacity, convective cooling simulation (Fan/Airflow), and temperature monitoring.

## Simulation Results
* Discharge Cycle: Successfully monitors voltage sag under 7A load.
* Protection Logic: Triggers circuit breaker at <6.0V and latches the fault state.
* Thermal Response: Validated temperature rise ($I^2R$ losses) and cooling curve post-load (Newton's Law of Cooling).

## Tools Used
* MATLAB R2025b
* Simulink
* Simscape (Electrical & Thermal)
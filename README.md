
# PLC Program: Automated Water Treatment Program

## Overview

This PLC program is designed for water treatment engineering. It automatically controls water filtration and chemical dosing by regulating the operation and number of water pumps, enabling automated water purification and unattended operation.

## Features

- **Pump Control**: Automatically control the start and stop of water pumps based on real-time water flow rate, pressure, and indirect parameters (such as pH value and concentration of reaction by-products). Support multiple-pump rotation and backup pump operation to extend the service life of the equipment.

- **Chemical Dosing**: Accurately control the dosage of chemical dosing pumps, adjusting chemical concentrations according to water levels to optimize chemical reactions and water treatment performance.

- **Fault Handling**: Equipped with fault detection and alarm functions. When a water pump or sensor fails, the system automatically switches to the backup pump and issues an alarm, ensuring operational stability and safety in the water treatment plant.

## Applications

- Drinking water purification projects
- Automated water treatment systems
- Industrial pump control
- Stable and unattended equipment operation

## Environment Requirements

- **Operating System**: Windows 7 or higher (Windows 10 recommended)
- **Disk Space**: At least 2.1 GB of free storage
- **PLC Platform**: Siemens S7-300 series
- **Programming Software**: Siemens STEP 7
- **SCADA Software**: KingView 7.5 SP2
- **Simulation Support**: Integration with factory simulation software (optional)


---

## Flowchart

```mermaid
flowchart TD
    A[System Start] --> B{Read Sensor Data}
    B -->|Normal| C[Control Pumps]
    C --> D[Rotate Pumps]
    D --> E[Control Chemical Dosing Pump]
    E --> F{Target Concentration Reached?}
    F -->|Yes| G[Continue Operation]
    F -->|No| E
    B -->|Error| H[Switch to Backup Pump and Trigger Alarm]
    H --> G
```

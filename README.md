# Automated Arecanut Dryer Using Forced Convection

### Process Automation and Optimization of Areca Nut Drying Using Real-Time Moisture and Temperature Monitoring

**Final-Year Major Project | Department of Robotics and Artificial Intelligence**  
**J. N. N. College of Engineering, Shivamogga, Karnataka, India**

> **Project status:** Design and planning documented; hardware integration, software implementation, and experimental validation are in progress / planned. This repository will be updated as the project develops.

## Overview

Arecanut is an important agricultural crop, particularly in Karnataka. Traditional open-sun drying is weather-dependent and can take approximately **7–8 days**, according to our project study. Uncontrolled temperature, humidity, and airflow may also cause uneven drying and quality deterioration.

This project proposes a **Raspberry Pi–based forced-convection arecanut dryer** that combines a heated drying chamber, controlled airflow, and real-time sensor monitoring. The goal is to make drying more consistent and less dependent on outdoor conditions while exploring ways to improve energy efficiency and reduce manual intervention.

The system is designed to monitor **air temperature, relative humidity, heater-region temperature, and sample weight**. A Raspberry Pi processes these readings and is intended to control the heating and airflow equipment, display system status, and record data for evaluation.

**Note:** The system measures ambient/chamber conditions and weight. Arecanut moisture content is **estimated indirectly** from drying-related measurements; it is not directly measured by the DHT22 or thermocouple. The estimation method and its accuracy require experimental validation.

## Problem Statement

To design and develop a cost-conscious, automated arecanut drying system that aims to provide uniform, efficient, and weather-independent drying using real-time monitoring and control of important drying parameters.

## Project Objectives

- Design an enclosed dryer with a separate heating section and perforated trays to support forced-convection airflow.
- Monitor chamber temperature and humidity using a DHT22 sensor.
- Monitor elevated temperatures near the heating region using a K-type thermocouple and MAX6675 module.
- Track sample weight changes using a load cell and HX711 interface to study drying progress.
- Develop Raspberry Pi–based control logic for heater switching, fan operation, status display, and data logging.
- Incorporate electrical protection and fault-handling mechanisms into the prototype.
- Evaluate drying time, thermal uniformity, moisture reduction, and energy use through controlled experiments.
- Compare experimental observations against a traditional drying baseline when sufficient data is available.

## Proposed System Architecture

```mermaid
flowchart TD
    A[Arecanut on perforated trays] --> B[Enclosed drying chamber]
    H[PTC ceramic heater] --> B
    F[Forced-convection fan] --> B
    B --> S1[DHT22: air temperature and humidity]
    B --> S2[K-type thermocouple + MAX6675]
    A --> S3[Load cell + HX711: weight]
    S1 --> P[Raspberry Pi 4]
    S2 --> P
    S3 --> P
    P --> C[Control logic and safety checks]
    C --> R[SSR: heater switching]
    R --> H
    C --> FC[Compatible fan control interface]
    FC --> F
    P --> D[16x2 I2C LCD and user controls]
    P --> L[Drying data logs and analysis]
```

*This is a functional block diagram, **not an electrical wiring schematic**. Final GPIO connections, electrical isolation, load ratings, and fan-driver compatibility must be checked against the actual hardware.*

## Hardware Components

The latest component-planning documents include the following parts and materials:

| Subsystem | Proposed components | Purpose |
| --- | --- | --- |
| Computing | Raspberry Pi 4, microSD card, 5 V/3 A adapter and regulator | Central processing, control, and logging |
| Chamber sensing | DHT22 | Air temperature and relative humidity |
| High-temperature sensing | K-type thermocouple with MAX6675 | Monitoring near the heater |
| Weight measurement | Load cell with HX711 | Sample-weight measurement and drying-progress estimation |
| Heating | PTC ceramic heater and solid-state relay (SSR) | Heat generation and controlled heater switching |
| Airflow | Axial fan and a suitable control interface | Forced-convection air circulation |
| User interface | 16×2 I2C LCD, start/stop buttons, buzzer | Status, user input, and alerts |
| Electrical safety | MCB, fuse, terminal blocks, wiring | Power distribution and protection |
| Mechanical structure | Aluminium sheets, frame materials, insulation, fasteners, sealant | Dryer chamber and heat retention |

**Estimated project budget:** **₹44,800** in the revised components/support documentation. This is a planning estimate, **not a verified final expenditure**.

**Electrical-design note:** Some early documents specify a **230 V AC axial fan**, while the revised component list also mentions an **L298N fan driver**, which is for compatible DC motors. The final circuit must use a fan-control method appropriate to the actual fan voltage and type. Mains-voltage heater/fan wiring must be designed and reviewed by a qualified person; the Raspberry Pi GPIO must not be connected directly to mains circuitry.

## Proposed Working Principle

1. **Loading:** Arecanuts are placed on perforated trays inside the drying chamber.
2. **Heating and circulation:** A PTC heater warms air, and the fan moves it through the chamber.
3. **Monitoring:** The temperature, humidity, thermocouple, and weight interfaces supply periodic readings to the Raspberry Pi.
4. **Control:** The controller evaluates readings and is intended to regulate heater/fan operation according to the implemented safety rules and drying strategy.
5. **Display and logging:** Measurements and operating status are shown on the LCD and recorded for later analysis.
6. **Completion and cooling:** Once a *validated* completion criterion is met, heating can stop and a cooling stage can begin.

> Setpoints, sampling rates, safety limits, fan-control behavior, and drying-completion rules will be documented after hardware testing and calibration. No performance improvement is claimed before experimental validation.

## Software and Data Analysis Roadmap

The planned software work includes:

- Raspberry Pi sensor interfaces for DHT22, MAX6675, and HX711.
- Heater and compatible fan-control modules with safe failure behavior.
- LCD status updates, button handling, and buzzer alerts.
- Timestamped logging of temperature, relative humidity, thermocouple temperature, weight, and actuator states.
- Python-based data cleaning, plotting, and drying-performance analysis.
- Optional future work: calibrated drying-time prediction and data-driven control optimization.

**Planned technologies:** Python, Raspberry Pi GPIO interfaces, I2C, SPI, and data-analysis tools such as pandas and Matplotlib. These are proposed tools, not a claim that the complete application or an ML model has already been implemented.

## Validation Plan

Experiments are planned to examine:

| Metric | Planned evaluation |
| --- | --- |
| Drying duration | Time required to reach a defined, validated endpoint |
| Temperature stability | Time-series variation around the operating setpoint |
| Chamber uniformity | Temperature comparison at multiple tray locations, if instrumented |
| Weight reduction | Change in sample mass during drying |
| Moisture estimation | Compare estimated moisture with a suitable reference measurement |
| Energy consumption | Electrical energy used per drying run |
| Quality | Observations of consistency, discoloration, and other relevant outcomes |
| Baseline comparison | Compare against documented conventional/sun-drying measurements |

**Results:** Not published yet. Measurements, graphs, and conclusions will be added only after experiments are completed.

## Repository Organization

The directory structure below is **planned** and will be populated as documents, designs, source files, and experimental data become available:

```text
arecanut-dryer-automation/
├── README.md
├── docs/                    # Problem statement, architecture, methodology, references
├── presentations/           # Internal reviews and final presentation
├── hardware/
│   ├── circuit-diagrams/    # Schematics, wiring diagrams, GPIO map
│   ├── mechanical-design/   # CAD files, drawings, renders
│   └── datasheets/          # Component specifications / links
├── software/                # Raspberry Pi control and sensor code
├── data/                    # Non-sensitive sample and experiment datasets
├── analysis/                # Data analysis scripts and notebooks
├── results/                 # Validated reports, plots, comparisons
├── media/                   # Prototype photos and demo materials
└── reports/                 # Academic reports and supporting documents
```

## Current Progress

| Area | Status |
| --- | --- |
| Problem identification and proposed methodology | Documented |
| Literature review and engineering concepts | Documented in evaluation presentation |
| Preliminary system design and 3D concept | Documented in evaluation presentation |
| Component selection and revised cost estimate | Documented |
| Final electrical schematic and interface verification | To be finalized |
| Chamber fabrication and system integration | To be documented |
| Raspberry Pi control software | To be documented |
| Experimental validation and performance comparison | Planned |

## Project Team

**Department of Robotics and Artificial Intelligence, J. N. N. College of Engineering, Shivamogga**

- Khazi Mohammed Fahad
- Mohammed Nihal S
- Roshni Pujar
- Sumanth N

**Faculty guide:** Mr. V. K. Deepankar, Assistant Professor

## Documentation and Updates

This README reflects the **proposed design** described in the major-project evaluation and revised component-planning material. Circuit files, CAD originals, Raspberry Pi source code, experimental datasets, demonstrations, and the final report will be added as they become available.

## Safety and Reproducibility

This prototype includes components operating at mains voltage and elevated temperatures. The architecture above is for academic documentation only; it is **not** a ready-to-build electrical plan. Follow electrical isolation, grounding, appropriate protection, thermal cutoff, and supervised testing practices. Do not copy preliminary pin tables or motor-driver assumptions without checking the exact components.

---

*Academic engineering project — work in progress.*

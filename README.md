# Smart Urban Cooling Corridor

A conceptual design for a closed-loop outdoor cooling corridor that would reuse building air-conditioning condensate and coordinate distributed cooling equipment using local weather and thermal-comfort measurements.

> **Project status:** design specification only. This repository contains no controller software, firmware, sensor integration, deployment files, or measured pilot results. The values below are proposed operating requirements, not verified system behavior.

## Design concept

```mermaid
flowchart LR
    Sensors[Temperature, humidity, wind, globe temperature] --> Controller[Edge decision-support controller]
    Condensate[Building AC condensate] --> Storage[Water collection and storage]
    Controller --> Cooling[Hybrid outdoor cooling equipment]
    Storage --> Cooling
    Cooling --> Environment[Outdoor corridor]
    Environment --> Sensors
```

The proposed controller would use ambient temperature, relative humidity, wind speed, and black-globe temperature to estimate outdoor thermal comfort. A proposed sampling policy is 15-minute polling under normal conditions, increasing to 2-minute intervals above a specified UTCI threshold. If cloud data became stale for more than 30 minutes, local equipment would enter a conservative fallback mode.

These are specification targets; no runtime logic is implemented here. Sensor calibration, actuator safety, water quality, power demand, and independent safety review would be prerequisites to a field pilot.

## Proposed machine-learning extension

The concept describes a possible two-hour UTCI forecast using an LSTM after sufficient site sensor history is collected. This model, its training data, and validation results are not included in this repository.

## Contents

This repository currently consists of a system-specification README. It has no executable code, installation steps, dependencies, automated tests, or deployment configuration.

## Suggested next steps

- Convert this concept into a requirements document with measurable acceptance criteria.
- Define sensor and actuator interfaces, data retention, fail-safe ownership, and manual override procedures.
- Build a simulation or controller prototype and test stale-data and sensor-failure cases.
- Validate the thermal-comfort methodology and water-system constraints with qualified domain experts.
- Report pilot performance only after collecting and analyzing real measurements.

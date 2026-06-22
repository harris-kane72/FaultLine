# EV Fault Simulator & Diagnostics Platform

## Overview

Electric vehicle fleets depend on thousands of continuously changing battery, thermal, charging, and communication signals. In practice, identifying emerging failures often requires manual log analysis, expensive hardware testing, or waiting until a subsystem has already degraded enough to trigger an alarm.

This project is an end-to-end diagnostics platform that enables engineers to simulate realistic vehicle telemetry, inject controlled failure conditions, and automatically detect developing faults before they escalate into operational failures.

By combining telemetry simulation, fault injection, anomaly detection, and standardized OBD-II diagnostics, the platform provides a repeatable environment for validating predictive-maintenance strategies without requiring access to physical vehicles.

---

## Impact

This platform demonstrates the core capabilities behind modern fleet-health and predictive-maintenance systems used in electric vehicles, connected devices, and industrial equipment.

### Early Failure Detection

Detects battery, thermal, charging, and communication anomalies before traditional threshold-based alarms are triggered, enabling proactive maintenance and reducing the risk of unplanned downtime.

### Repeatable Validation

Provides a controlled environment for testing diagnostic logic against known failure conditions, eliminating the cost and safety risks associated with reproducing faults on physical vehicles.

### Standards-Aligned Diagnostics

Generates OBD-II-style Diagnostic Trouble Codes (DTCs), allowing detected failures to be represented using familiar automotive diagnostic workflows.

### Data-Driven Calibration

Uses battery degradation behavior from the NASA Prognostics Battery Dataset to ground detection thresholds in real-world aging patterns rather than synthetic assumptions.

### Production-Inspired Architecture

Implements the same telemetry → diagnostics → alerting → monitoring workflow commonly found in:

* EV fleet management platforms
* Connected vehicle systems
* Industrial IoT monitoring solutions
* Battery health analytics platforms
* Predictive-maintenance systems

---

## Results

The platform was validated through extensive automated testing and fleet simulation.

* 142 automated tests covering diagnostic logic, fault injection, and system behavior
* 42 end-to-end failure scenarios executed through the live simulator
* 600-tick healthy-vehicle validation runs with zero rule-based false positives
* 8 diagnostic trouble codes spanning 5 vehicle subsystems
* Separate detection paths for gradual degradation trends and sudden anomalous events
* NASA-calibrated battery diagnostics validated against real degradation behavior

---

## Architecture

```text
Vehicle Telemetry Simulator
            │
            ▼
     Fault Injection
            │
            ▼
    Diagnostic Engine
   ├─ Rule-Based Detection
   ├─ Trend Analysis
   └─ Statistical Anomaly Detection
            │
            ▼
      OBD-II DTCs
            │
            ▼
 FastAPI Backend API
            │
            ▼
 React Operator Dashboard
            │
            ▼
 Prometheus + Grafana
```

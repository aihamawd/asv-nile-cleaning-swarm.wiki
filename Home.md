# ASV Swarm for Nile Cleaning

Welcome to the engineering wiki for the **Cooperative Autonomous Surface Vessel Swarm for Nile Surface Cleaning** graduation project.

This wiki is the project’s navigable technical knowledge base. It complements the repository README, GitHub Issues, GitHub Project, Discussions, experiments, and evidence records without replacing them.

---

## Project

**MSA University — Mechatronics Systems Engineering Graduation Project 2026/2027**

**Students**
- Aiham Moustafa Awad
- Omar Mohamed Bakr

**Supervisors**
- Assoc. Prof. Dr. Amgad M. Bayoumy Aly
- Prof. Dr. Mostafa Zaki

---

## Objective

The project aims to design, integrate, and experimentally validate a cooperative fleet of Autonomous Surface Vessels (ASVs) for cleaning floating waste and invasive water hyacinth from representative Nile environments.

The current fleet baseline is:

- **1 newly designed and fabricated ASV**
- **2–3 inherited ASVs** to be assessed and retrofitted where technically feasible
- **3–4 physical vessels total** as the current target fleet

Engineering quality, safety, reliability, measurable performance, and experimental evidence take priority over maximizing vessel count.

---

## Core System Capabilities

The project is intended to develop and validate:

- autonomous marine navigation;
- differential propulsion;
- GNSS / IMU based localisation;
- local vessel failsafes;
- ROS 2 vessel integration;
- floating-waste collection;
- physical water-hyacinth cutting, capture, and retention;
- anti-entanglement and jam-aware operation;
- vessel health and power monitoring;
- multi-vessel communication;
- cooperative task allocation;
- fault-aware mission reassignment;
- environmental-current and disturbance handling;
- controlled and representative-field experimental validation.

---

## System Architecture

Each vessel retains its own local navigation and safety capability.

### Onboard ASV

- Marine autopilot
- GNSS / IMU / compass
- Differential-thrust control
- Local navigation
- Geofencing
- Hold / RTL
- RC/manual override
- Power and health monitoring
- ROS 2 mission interface
- Cleaning-system control
- Instrumentation and logging

### Shore Fleet Manager

- Mission planning
- Cleaning-area decomposition
- Shared task pool
- Vessel-state monitoring
- Task allocation
- Task reassignment
- Mission-progress tracking
- Fleet-level logging

The Fleet Manager operates at **mission level** and does not replace onboard safety or continuously command vessel motors.

---

## Team Responsibilities

### Aiham — Electrical, Control & Integration

Primary responsibility for:

- electrical architecture;
- power distribution and protection;
- batteries and BMS integration;
- embedded systems;
- autopilot and navigation;
- propulsion control;
- sensing and instrumentation;
- cutter electrical integration;
- controller tuning;
- simulation;
- ROS 2 / software integration;
- overall system integration.

### Omar — Mechanical, Collection & Fabrication

Primary responsibility for:

- hull and structural design;
- buoyancy and stability;
- mechanical CAD;
- floating-waste collection;
- water-hyacinth cutting and handling;
- anti-entanglement design;
- propulsion mounting;
- fabrication;
- mechanical testing.

### Shared Responsibilities

- ROS 2 interfaces
- Fleet coordination
- Cooperative task allocation
- System integration
- Requirements
- Safety
- Procurement
- Experimental validation
- Engineering documentation
- Final report
- Poster
- Presentation
- Viva preparation

---

## Engineering Roadmap

The project is organised into eleven milestone gates:

1. **M1 — Requirements & Legacy Vessel Characterisation**
2. **M2 — Fleet Mechanical Readiness**
3. **M3 — Electrical & Propulsion Integration**
4. **M4 — Single-Vessel Autonomous Navigation**
5. **M5 — Cleaning / Water-Hyacinth Handling Prototype**
6. **M6 — Multi-Vessel Communication**
7. **M7 — Cooperative Task Allocation**
8. **M8 — Fault-Aware Reallocation Behaviour**
9. **M9 — Controlled Experimental Validation**
10. **M10 — Representative Nile-Environment Validation**
11. **M11 — Final Engineering Book, Report, Poster & Viva**

**Planned project window:**  
**24 August 2026 → 20 June 2027**

The live detailed schedule is maintained in the GitHub Project Roadmap.

---

## Validation Philosophy

The project follows progressive engineering validation:

```text
Bench
  ↓
Subsystem Test
  ↓
Controlled Float / Propulsion
  ↓
Single-Vessel Autonomous Operation
  ↓
Cleaning / Hyacinth Handling
  ↓
Multi-Vessel Communication
  ↓
Cooperative Task Allocation
  ↓
Fault / Reallocation Testing
  ↓
Representative Field Validation
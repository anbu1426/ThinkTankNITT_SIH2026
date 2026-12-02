# ThinkTankNITT_SIH2026
# 🚘 Hardware-Fused Adaptive Path Planning via CAN-Bus Telemetry (SIH 2026 — SIH26037)

A custom **Printed Circuit Board (PCB)** and telemetry fusion architecture designed for **Smart India Hackathon 2026 (Problem Statement ID: SIH26037 — Sponsored by MathWorks)** to improve autonomous vehicle path planning and collision avoidance on unstructured Indian roads.

---

## 🎯 Problem Statement (`SIH26037`)
Standard autonomous navigation pipelines rely heavily on optical (cameras) and wave-based (LiDAR/Radar) perception. On unstructured Indian roads—characterized by missing lane markings, sudden dust clouds, heavy rain, potholes, and dense mixed traffic—sensor occlusion or perception errors can cause trajectory instability or navigation failure.

## 💡 The Solution: Grounding Perception in Physical Vehicle Telemetry
Instead of relying solely on external visual sensors, this project introduces a dedicated **CAN-Bus Interface PCB** that extracts real-time physical vehicle state data directly from the vehicle's internal network and fuses it with the path-planning loop.

### Core Architecture:
1. **Direct CAN-Bus Acquisition:** Custom PCB hardware taps into the vehicle's differential CAN lines (`CAN_H` / `CAN_L`) to read high-frequency telemetry including wheel speed sensors, steering angle, braking pressure, and IMU inertial loads.
2. **Sensor-Occlusion Failsafe:** When visual or LiDAR sensors experience temporary degradation (dust, glare, rain, or dynamic blind spots), the fusion layer cross-verifies trajectory predictions against physical wheel-to-ground dynamics (detecting slip, suspension load shifts, and momentum vectors).
3. **MathWorks Integration:** Telemetry packets stream directly into **MATLAB / Simulink** for real-time trajectory simulation and dynamic cost-function tuning.

---

## 📈 Projected & Simulated Impact
* **~20% Increase in Path-Planning Reliability:** Improves trajectory stability and collision-avoidance consistency under high-uncertainty, unstructured road conditions compared to vision-only baselines.
* **Low-Latency Hardware Layer:** Offloads raw CAN frame filtering onto dedicated embedded hardware before feeding clean state vectors to the main compute unit.

---

---

## 🛠️ Tech Stack
* **Hardware & Protocols:** Custom PCB Design, Controller Area Network (CAN 2.0B), Embedded Microcontrollers, IMU Telemetry.
* **Simulation & Control:** MATLAB, Simulink, Sensor Fusion & Adaptive Path Planning.

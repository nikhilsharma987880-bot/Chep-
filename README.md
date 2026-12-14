# AURA-UIC-64D: Ultra-Low-Power 64-D Autonomous Tensor & Safety SoC IP

*Vendor / Architect:* Harsh Sharma | *Aura Systems* (Punjab, India)  
*Target Process Node:* SkyWater 130nm CMOS (sky130A, 1.80V) — Portable RTL to TSMC / GlobalFoundries / GF180  
*Licensing Status:* Commercial Soft IP (Verilog RTL) & Hard IP (GDSII / LEF / LIB) Available under Mutual NDA

---

## 1. Executive Overview
*AURA-UIC-64D (aura_uic_nd_tensor_top)* is a deterministic, ultra-low-power hardware accelerator and autonomous safety supervisor engineered for battery-constrained *drones, autonomous robotics, zonal automotive ECUs, and aerospace edge nodes*.

* *64-D Time-Multiplexed RK2 Tensor Core (aura_nd_tensor_core):* 2-stage pipelined 32.32 fixed-point Runge-Kutta engine.
* *Chaotic Entropy & Trajectory Core (lorenz_core):* Sign-off verified non-linear Lorenz dynamics engine for trajectory prediction and stream masking.
* *Self-Healing & Swarm Mesh Telemetry (aura_swarm_resilience):* Hardware-level fault recovery, anti-freeze watchdog, and encrypted alert packets.
* **Autonomous Safety & Pipeline Fabric (aura_uic_*):** Deterministic safety supervisor (Normal, Avoid, Return, Land, Hold, Emergency Stop).

---

## 2. Foundry-Clean Sign-Off Scorecard (OpenLane / OpenROAD)

| Verification Metric | Certified Result (sky130A) | Status |
| :--- | :--- | :--- |
| *Total Power Consumption* | *0.349 W (349.3 mW @ 1.80V)* | *PASS (< 1W Target)* |
| *Setup & Hold Timing (25°C)* | *0.00 ns Setup WNS / 0.00 ns Hold WNS* | *PASS (Zero Violations)* |
| *Magic & KLayout DRC* | *0 Errors* | *PASS (Foundry-Clean)* |
| *Netgen LVS* | *0 Errors (100% Schematic Match)* | *PASS (Verified)* |

---

## 3. IP Evaluation & NDA Policy
* *Public Showcase:* Download [AURA_UIC_64D_IP_Datasheet.pdf](./AURA_UIC_64D_IP_Datasheet.pdf) in this repository for full specifications and sign-off metrics.
* *Protected Deliverables (.v RTL & .gds Layout):* Synthesizable Verilog RTL, Hardened GDSII, LEF, and LIB files are shared *strictly after* executing AURA_SYSTEMS_MUTUAL_NDA_FINAL.pdf.

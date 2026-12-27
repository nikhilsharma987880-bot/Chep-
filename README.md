# AURA-UIC-64D: Hardened 64-D Autonomous Tensor & Safety SoC IP

**Founder & Lead Silicon Architect:** Harsh Sharma | **Aura Cyber Systems** (Punjab, India)  
**MSME Registration:** `UDYAM-PB-16-0029959` | **Process Node:** SkyWater 130nm CMOS (`sky130A`, 1.80V)

---

## Executive Overview
**AURA-UIC-64D (`aura_uic_nd_tensor_top`)** is a deterministic, ultra-low-power (`0.349 W`) 64-dimensional RK2 tensor accelerator and autonomous fault-recovery SoC IP engineered for UAVs/drones, autonomous robotics, zonal automotive ECUs, and mission-critical edge platforms.

### Edge Robotics & UAV Benchmark (vs. Embedded GPU)

| Metric | AURA-UIC-64D (130nm ASIC) | Typical Edge GPU (Jetson Orin Nano) |
| :--- | :--- | :--- |
| **Total Power Envelope** | **0.349 W (349 mW)** | 15.0 W – 25.0 W (~43x Higher) |
| **Control Loop Latency** | **Deterministic (< 1.0 µs)** | 5.0 ms – 20.0 ms (OS Jitter) |
| **Fault Recovery** | **Hardware-Autonomous (< 10 cyc)** | Software Watchdog Dependent |
| **Security & Entropy** | **On-Chip Chaotic Lorenz Core** | External Software Stack |
| **Thermal Requirement** | **Zero Heatsink / Passive** | Active Fan / Heavy Heatsink |

---

## Foundry-Clean Sign-Off Proof (`sky130A` @ 1.80V)
* **Official IP Datasheet (v2.0):** [Download AURA_UIC_64D_IP_Datasheet_v2.pdf](./AURA_UIC_64D_IP_Datasheet_v2.pdf..pdf)
* **Raw OpenROAD/OpenLane Telemetry:** [View metrics.json](./signoff_evidence/metrics.json)
* **SoC Port Interface (Black-Box Pinout):** [View aura_uic_nd_tensor_top_blackbox.v](./signoff_evidence/aura_uic_nd_tensor_top_blackbox.v)
* **Physical & Timing Sign-Off:** `0` Magic DRC | `0` KLayout DRC | `0` Netgen LVS | `0.00 ns` Setup/Hold WNS

---

## Licensing & Mutual NDA Policy
Full synthesizable Verilog RTL (`.v`), Hardened GDSII (`.gds`), LEF, Liberty (`.lib`), and verification testbenches are shared strictly after executing `AURA_SYSTEMS_MUTUAL_NDA_FINAL.pdf`.

**Licensing & Evaluation Inquiries:** `nikhilsharma876789@gmail.com`

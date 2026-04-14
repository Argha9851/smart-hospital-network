# 🏥 Smart Hospital Network with ML-Based Patient Risk Prediction

> **A full-stack network engineering + machine learning project** — secure VLAN-segmented hospital LAN simulated in Cisco Packet Tracer, integrated with a Random Forest ICU risk classifier (92.30% accuracy) and a real-time web dashboard (MedNet Pro).

📍 *Computer Networks Project | PCCECE 692 | Dept. of Electronics & Communication Engineering | IEM Kolkata | 2025–2026*

---

## 📌 Project Overview

Traditional hospital networks suffer from flat, unsegmented architectures that expose sensitive ICU records to unauthorized access, provide no intelligent layer for real-time patient monitoring, and lack a unified clinical dashboard.

This project addresses all three gaps through a **three-layer end-to-end smart hospital system**:

| Layer | Component | Technology |
|-------|-----------|------------|
| **Layer 1 — Network** | VLAN-segmented hospital LAN | Cisco Packet Tracer |
| **Layer 2 — Intelligence** | ICU risk prediction model | Random Forest (Python, scikit-learn) |
| **Layer 3 — Presentation** | Real-time monitoring dashboard | MedNet Pro (Web Dashboard) |

---

## ⚙️ System Architecture

```
Patient Sensors → Hospital LAN (VLANs) → CoreSwitch (Inter-VLAN Routing)
                → ML-Server → DB-Server → Admin Dashboard → SOS Alert
```

### Network Topology (Three-Tier Hierarchical Design)

- **Core Layer** — 1× Cisco 3011 Core Router (external connectivity, default gateway)
- **Distribution Layer** — 1× Cisco 2960-24PS CoreSwitch with Layer 3 SVIs for inter-VLAN routing
- **Access Layer** — 5× Department Access Switches (ICU, Ward, Emergency, Admin, Server)

---

## 🔐 VLAN Segmentation & Security

Five isolated departments — security by design:

| VLAN ID | Department | Subnet |
|---------|-----------|--------|
| VLAN 10 | ICU (Intensive Care Unit) | 192.168.10.0/24 |
| VLAN 20 | General Ward | 192.168.20.0/24 |
| VLAN 30 | Emergency | 192.168.30.0/24 |
| VLAN 40 | Administration | 192.168.40.0/24 |
| VLAN 60 | Server Room (ML, DB, DNS) | 192.168.60.0/24 |

### Access Control Lists (Extended IP ACLs)

```
PROTECT_ICU   → deny ip 192.168.20.0/24 → 192.168.10.0/24
               (General Ward CANNOT access ICU patient records)

PROTECT_ADMIN → deny ip 192.168.50.0/24 → 192.168.40.0/24
               (Emergency staff CANNOT access Admin financial data)

permit ip any any   (All other authorized traffic flows normally)
```

---

## 🤖 ML-Based ICU Risk Prediction

- **Model:** Random Forest Classifier (scikit-learn)
- **Accuracy:** **92.30%** on test set
- **Input Features:** Heart Rate, SpO₂, Blood Pressure, Temperature, Respiration Rate, EtCO₂
- **Output:** Numerical ICU risk percentage per patient
- **Deployment:** ML-Server at `192.168.60.10` within the Server Room VLAN

---

## 📊 MedNet Pro — Real-Time Clinical Dashboard

The web-based monitoring dashboard (hosted on DB-Server, accessed from Admin-PC1) provides:

- ✅ Live patient vitals display
- ✅ ECG waveform visualization
- ✅ ML risk score per patient
- ✅ Automated **SOS alerts** when critical thresholds are exceeded

---

## 📈 Results

| Metric | Value |
|--------|-------|
| ML Model Accuracy | **92.30%** |
| VLANs Configured | 5 |
| ACL Rules Enforced | Department-level security |
| Dashboard Features | Vitals + ECG + Risk Score + SOS Alert |
| Network Simulation | Verified in Cisco Packet Tracer |

### Comparison with Existing Systems

| Feature | Traditional Hospital Network | Basic ML Health System | This Project |
|---------|------------------------------|------------------------|--------------|
| VLAN Segmentation | Rarely | No | ✅ Yes (5 VLANs) |
| ACL Security | Sometimes | No | ✅ Yes (Extended ACLs) |
| ML Risk Prediction | No | Yes | ✅ Yes (92.3% accuracy) |
| Real-Time Dashboard | Sometimes | Sometimes | ✅ Yes (MedNet Pro) |
| Automated SOS Alerts | No | Rarely | ✅ Yes (threshold-based) |
| ECG Waveform Display | Standalone monitors | No | ✅ Yes (integrated) |

---

## 🛠️ Tools & Technologies

| Category | Tools |
|----------|-------|
| Network Simulation | Cisco Packet Tracer |
| ML Framework | Python, scikit-learn (Random Forest) |
| Dashboard | MedNet Pro (Web-based) |
| Networking Concepts | VLAN, Inter-VLAN Routing (SVI), ACLs, Three-Tier Hierarchy |

---

## 📁 Repository Structure

```
smart-hospital-network/
├── network/
│   └── SmartHospital.pkt          # Cisco Packet Tracer simulation file
├── ml_model/
│   ├── train_model.py             # Random Forest training script
│   ├── predict.py                 # Risk prediction script
│   └── dataset/                   # Patient vital signs dataset
├── dashboard/
│   └── mednet_pro/                # MedNet Pro web dashboard
├── docs/
│   ├── SmartHospital_Report.pdf   # Full project report
│   └── SmartHospital_PPT.pdf      # Presentation slides
└── README.md
```

---

## 📄 Documentation

- 📘 [Full Project Report](docs/SmartHospital_Report.pdf)
- 📊 [Presentation Slides](docs/SmartHospital_PPT.pdf)

---

## 👤 Author

**Arghadeep Pandit**
B.Tech, Electronics & Communication Engineering
Institute of Engineering & Management, Kolkata
📧 arghadeep2nddec@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/arghadeeppanditb7946528b)

---

> *This project demonstrates how properly designed computer networks serve as the backbone of modern smart healthcare systems — enabling secure, efficient, and intelligent patient data management.*

# Privacy-Preserving Multi-Protocol Federated IoT NIDS & Autonomous IPS

**Author:** Antony Jose ([github.com/antonyjose681](https://github.com/antonyjose681) · [Portfolio](https://antonyjose681.github.io))  
**Target Platform:** 4× Vicharak AXON RK3588 + 1× Raspberry Pi 5 (SX1302) + Central FL Gateway  
**Presentation Theme:** Wireless Deep Ocean & Marine Teal *(12-Slide Technical Architecture & Evaluation Case Study)*

> Live 6-board edge security system uniting 5 incompatible wireless radios (Wi-Fi, BLE 5.2, Zigbee 3.0, LoRaWAN IN865, Thread/Matter) via a pure-NumPy Split-ResNet-SE, 32-D FedProto, PI-ADSE, and mTLS 1.3.

---

## View Technical Presentation (12 Slides)

- **[Open 12-Slide Technical Case Study Directly in Browser (PDF)](https://github.com/antonyjose681/multi-protocol-iot-federated-nids-ips/blob/main/ANTONY_Multi_Protocol_IoT_FL_NIDS_IPS_Portfolio.pdf)** *(Recommended for instant recruiter & interviewer review)*
- **[Download Editable PowerPoint Presentation (PPTX)](https://github.com/antonyjose681/multi-protocol-iot-federated-nids-ips/raw/main/ANTONY_Multi_Protocol_IoT_FL_NIDS_IPS_Portfolio.pptx)** *(Includes timed speaking notes & technical interview Q&A on every slide)*

*Note: This repository publishes the technical case-study presentation deck only (no source code or raw datasets are hosted here).*

---

## Key Verified Project Highlights

| Metric / Outcome | Verified Technical Scope |
|---|---|
| **96.41% Acc** | 66,853 Unseen Windows (+20.76% F1) |
| **14/14 Live PASS** | 100% Real HW Detection • 0% FP |
| **46.5 MB RAM** | Pure NumPy = 14× Lighter vs PyTorch |
| **≤ 3.0s Immune** | <0.26s Block • 1,895× Less Traffic |

### Architectural Decision Summary
> Key Architectural Decision: Hand-coding Split-ResNet-SE + Focal Loss + FedProx + FedProto in Pure NumPy eliminated 600 MB of runtime bloat per board while lifting 5-protocol F1 by +20.76% and vaccinating all 5 radios in ≤3.0 seconds.

---

## Hardware & Software Components

### Hardware & Edge Compute
- **4× Vicharak AXON (RK3588):** Dedicated gateways for Wi-Fi (`wlan0`), BLE 5.2 (`hci0`), Zigbee (`ttyUSB0`), Thread (`ttyACM0`).
- **1× Raspberry Pi 5 + Semtech SX1302:** Live LoRaWAN `IN865` Packet Forwarder concentrator.
- **1× Central FL Gateway:** Coordinates 5 radio boards over encrypted LAN/Wi-Fi mTLS 1.3.
- **Radio Dongles & Sensors:** EmberZNet Zigbee, OpenThread RCP, BTHome v2 BLE, Sonoff Zigbee, Matter sensors.

### Software Frameworks, SDKs & Protocols
- **Pure-NumPy Deep Engine:** Custom analytical backprop, `Split-ResNet-SE`, Focal Loss, FedProx (`μ=0.01`), AdamW.
- **Zero-Trust FL Transport:** Python `ssl` **mTLS 1.3 (`:8444`)**, 25-yr Root CA, in-RAM Base64 `.npz` hot-swap (`1 ms`).
- **Anomaly & Prevention:** `32-D FedProto`, `PI-ADSE` physics engine, Mahalanobis OOD, `14 ms` Rollback Guard, 45s IPS.
- **Dashboard & Sniffing:** Native `iw`/`hciconfig`/`ot-ctl`/`SX1302` + Vanilla-JS 4-Tab NGFW Dashboard (`:8000`).

---

## ATS Technical Skills & Keywords

`Multi-Protocol IoT Security` · `Federated Learning (Non-IID)` · `NIDS / Autonomous IPS` · `Split-ResNet-SE` · `Pure-NumPy Backpropagation` · `FedProx / FedProto` · `Mutual TLS 1.3 (mTLS)` · `Zero-Trust Architecture` · `Wi-Fi / BLE / Zigbee / LoRaWAN` · `Thread / Matter (6LoWPAN)` · `Out-of-Distribution (OOD)` · `Anomaly Detection` · `Embedded Linux ARM64` · `Raspberry Pi 5 / RK3588` · `Real-Time Edge Inference` · `Full-Stack Dashboard`

---

### Presentation Contents (12 Slides)
1. Executive Project Overview & Key Metrics
2. Problem Statement & Engineering Motivation
3. Project Objectives, Outputs & Industry Applications
4. Dataset Architecture & Preprocessing Pipeline
5. Proposed End-to-End System Architecture & Data Flow
6. Model Architecture & Algorithmic Working Principle
7. Explainable Architectural & Baseline Comparison Matrix
8. Hardware Components, Software Stack & ATS Skills Matrix
9. Implementation, Hyperparameters & Deployment Methodology
10. Experimental Results & Empirical Performance Evaluation
11. Engineering Challenges, Solutions & Antony's Individual Contributions
12. Conclusion, Production Roadmap & Q&A

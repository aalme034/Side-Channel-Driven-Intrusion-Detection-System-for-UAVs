# Side-Channel-Driven Intrusion Detection System for UAVs [![Paper](https://img.shields.io/badge/Paper-IEEE%20Blue-blue)](https://ieeexplore.ieee.org/document/10528691) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Side-Channel-Driven Intrusion Detection System for Mission Critical Unmanned Aerial Vehicles**  
> Alejandro Almeida, Muneeba Asif, Md Tauhidur Rahman, Mohammad Ashiqur Rahman — Florida International University  
> Published in 2024 25th International Symposium on Quality Electronic Design (ISQED)  

Fully reproducible side-channel-based IDS for detecting Hardware Trojans (HTs) in UAVs, implemented on Pixhawk flight controller.

### Key Results
| Metric                        | Value                     |
|-----------------------------|---------------------------|
| ROC Score                   | **99.5%**                 |
| Accuracy                    | **98%**                   |
| F1-Score                    | **98%**                   |
| HT Activation Rate Detected | <6.25%                    |
| Parameters Used             | Impedance, Resistance, Reactance |
| ML Model                    | XGBoost                   |
| Computational Load          | ~86ms, 197MB memory      |

Detects stealthy HTs (e.g., PWM-inverting, info-leakage payloads) via impedance side-channel analysis.

## Features
- **Side-Channel Analysis**: Uses VNA for impedance, resistance, reactance measurements.
- **HT Design**: PWM-inverting trigger/payload circuit with variable activation frequencies.
- **ML-Based IDS**: XGBoost classifier for anomaly detection; handles varying thresholds and features.
- **Validation**: Tested on Pixhawk 2.4.8 with jMAVSim simulator; Arduino for activation counting.
- **Attack Resistance**: Effective against low-activation HTs (<3% frequency).
- **Applications**: Mission-critical UAV security (military, disaster response, IoT).

## Citation

@INPROCEEDINGS{almeida2024sidechannel,
  author={Almeida, Alejandro and Asif, Muneeba and Rahman, Md Tauhidur and Rahman, Mohammad Ashiqur},
  booktitle={2024 25th International Symposium on Quality Electronic Design (ISQED)}, 
  title={Side-Channel-Driven Intrusion Detection System for Mission Critical Unmanned Aerial Vehicles}, 
  year={2024},
  pages={1-9},
  doi={10.1109/ISQED60706.2024.10528691}}

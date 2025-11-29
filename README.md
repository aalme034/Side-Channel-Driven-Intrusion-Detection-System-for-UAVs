# Side-Channel-Driven Intrusion Detection System for UAVs [![Paper](https://img.shields.io/badge/Paper-IEEE%20Blue-blue)](https://ieeexplore.ieee.org/document/10528691) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Side-Channel-Driven Intrusion Detection System for Mission Critical Unmanned Aerial Vehicles**  
> Alejandro Almeida, Muneeba Asif, Md Tauhidur Rahman, Mohammad Ashiqur Rahman — Florida International University  
> Published in 2024 25th International Symposium on Quality Electronic Design (ISQED)  

Fully reproducible side-channel-based IDS for detecting Hardware Trojans (HTs) in UAVs, implemented on Pixhawk flight controller.
Publication is available at: https://ieeexplore.ieee.org/document/10528691


DOI: 10.1109/ISQED60706.2024.10528691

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

## Testbed Setup
![test_setup](https://github.com/user-attachments/assets/b6cca7c7-c5f6-4ee0-a48f-1305fca3a6b3)

## Arduino Setup
<img width="745" height="328" alt="arduino" src="https://github.com/user-attachments/assets/492c8306-6cb7-42b3-8fff-c557dba8eed3" />

## Case Study Results
<img width="2163" height="1787" alt="case_study" src="https://github.com/user-attachments/assets/93b41f09-8a7d-4250-9f28-09559adab321" />

## Performance with varying trigger frequencies
<img width="2288" height="1303" alt="perfvsfreq" src="https://github.com/user-attachments/assets/a7de5753-83fb-4a25-a19c-442567819331" />

## Metrics
<img width="2736" height="1790" alt="metrics" src="https://github.com/user-attachments/assets/ece7b1f7-74f6-4fb6-a48a-48c5dcf01e00" />


## Acknowledgement
This research was supported in part by the National Security Agency (NSA) under award H98230-22-1-0327, and the Department of Energy (DOE) under awards DE-CR0000024 and DE-NA0004016.

<img width="200" height="200" alt="Seal_of_the_U S _National_Security_Agency svg" src="https://github.com/user-attachments/assets/49cd3ef6-0647-41a5-b126-eb935f1e6dae" />
<img width="200" height="200" alt="Seal_of_the_Department_of_Energy svg" src="https://github.com/user-attachments/assets/3070fc3a-e9aa-485d-b5bb-4d413d301de1" />

## Citation
@INPROCEEDINGS{almeida2024sidechannel,
  author={Almeida, Alejandro and Asif, Muneeba and Rahman, Md Tauhidur and Rahman, Mohammad Ashiqur},
  booktitle={2024 25th International Symposium on Quality Electronic Design (ISQED)}, 
  title={Side-Channel-Driven Intrusion Detection System for Mission Critical Unmanned Aerial Vehicles}, 
  year={2024},
  pages={1-9},
  doi={10.1109/ISQED60706.2024.10528691}}

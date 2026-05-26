# CMOS_ANALOG_OTA

Low Power 2-Stage OTA Design (CMOS Analog IC Design)

## Overview
This project focuses on the design and layout of a **Low Power 2-stage Operational Transconductance Amplifier (OTA)** with RC compensation in **GPDK 45nm technology**. 
The project includes schematic design, simulation, layout, DRC/LVS verification, and post-layout parasitic extraction. 

## Design Specifications
- DC Gain ≥ 48 dB
- Unity Gain Frequency ≥ 70 MHz
- Slew Rate ≥ 60 V/μs
- Phase Margin ≥ 60°
- Power Consumption ≤ 0.25 mW
- Output Swing ≥ 0.6 Vpk-pk
- Low input referred noise
- Supply Voltage = 1.2 V 

## Project Components
### Course Project I
- Hand calculations and transistor sizing
    <img width="2035" height="2891" alt="pg1" src="https://github.com/user-attachments/assets/e98ea7bb-8197-40dd-9e9d-118c27103523" />
    <img width="2109" height="2802" alt="pg2" src="https://github.com/user-attachments/assets/a397d31d-65e6-48d7-bc03-9be48da90868" />
    <img width="1280" height="798" alt="pg3" src="https://github.com/user-attachments/assets/1e8e2bf9-695f-4261-ad4e-24941433c4d4" />

- Schematic design in Cadence Virtuoso
    <img width="1920" height="1080" alt="Screenshot 2023-11-03 224637" src="https://github.com/user-attachments/assets/d38ac499-6e97-4a84-b33f-d59a2a97a3ee" />

- Stability analysis
- AC and transient simulations
 <img width="1920" height="1080" alt="Screenshot 2023-11-04 025851" src="https://github.com/user-attachments/assets/5212458b-6eca-46fe-9cb4-3f732a60725a" />
<img width="1920" height="1080" alt="Screenshot 2023-11-04 005939" src="https://github.com/user-attachments/assets/21c0496e-2e44-4bbc-857b-41a2bac295e7" />


- Noise analysis
    <img width="1920" height="1080" alt="Screenshot 2023-11-04 000110" src="https://github.com/user-attachments/assets/f86c311f-e9ed-495e-aedf-c2f77f9f64a2" />

- CMRR and offset analysis
- Performance verification across specifications 

### Course Project II
- OTA layout implementation in GPDK 45nm
  <img width="802" height="590" alt="Screenshot 2023-11-20 230148" src="https://github.com/user-attachments/assets/feb07b41-d24f-4020-84b9-7f4901d3b2da" />

- DRC and LVS verification
  
- Parasitic RC extraction using Quantus PVS
- Post-layout simulation and comparison
- Area optimization and performance analysis 

## Tools Used
- Cadence Virtuoso
- ADE-XL
- Quantus PVS
- GPDK 45nm Technology

## Simulations Performed
- DC Operating Point Analysis
- Stability Analysis
- Differential & Common Mode Gain Analysis
- Transient Response
- Slew Rate Measurement
- Noise Analysis
- Post-layout Verification

## Learning Outcomes
- CMOS analog circuit design
- OTA compensation techniques
- Analog layout design
- DRC/LVS verification
- Post-layout parasitic analysis

---

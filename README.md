# Microscopic Traffic Simulation: Planitzer Straße Corridor

## 📌 Project Overview
This project evaluates and compares two traffic signal control strategies for a critical three-intersection corridor along **Planitzer Straße in Zwickau, Germany**. The study focuses on maintaining "Green Wave" coordination during a real-world construction scenario that drastically reduces side-street traffic volumes.

## 🚦 Control Strategies
1. **Task 1: Coordinated Fixed-Time Control**
   - Implemented a standardized 90-second cycle across all nodes.
   - Established an optimized green band for main-road throughput.
2. **Task 2: Traffic-Actuated Adaptive Control**
   - Developed "Permanent Green" logic for the main corridor.
   - Used a **Permission Plan** approach to serve minimal side-street demand (4 veh/hr) without breaking platoon integrity.

## 📈 Key Performance Results
The adaptive strategy (Task 2) significantly outperformed the fixed-time baseline:
- **Average Vehicle Delay**: -21.6% reduction.
- **Average Waiting Time**: -25.8% reduction.
- **Average Queue Length**: -30.2% reduction.
- **Level of Service (LOS)**: Increased movements achieving LOS A from 5 to 8.

## 🛠 Software & Methodology
- **LISA+**: Used for signal group planning, intergreen matrices, and adaptive logic programming.
- **PTV VISSIM 2025**: Microscopic simulation platform used for network integration and evaluation.
- **Evaluation**: Results averaged over 7 independent simulation runs (random seeds) and classified according to **HBS 2015** (German Highway Capacity Manual) standards.

## 🎓 Academic Context
- **Institution**: WHZ Westsächsische Hochschule Zwickau (Hochschule für Mobilität).
- **Course**: KFT81030 - Microscopic Traffic Simulation Project.
- **Instructor**: Prof. Dr.-Ing. Felix Rudolph.
- **Author**: Abdul Hadi Mohammed.

---
**Note:** *This simulation confirms that modern traffic-actuated control can successfully balance local responsiveness with strategic corridor coordination during urban traffic disruptions.*

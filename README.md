<div align="center">

# 🔧 Thermodynamic Review of Four-Stroke Diesel Engines and Biodiesel

*A literature-based thermodynamic study of diesel engine operation, the ideal Diesel cycle, and biodiesel as an alternative fuel.*

![Domain](https://img.shields.io/badge/Domain-Thermodynamics-1f6feb) ![Tool](https://img.shields.io/badge/Tool-EES-orange) ![Type](https://img.shields.io/badge/Project-Academic-2ea043)

</div>

## 📖 Project Overview

Academic team project for **AE-203 Thermodynamics** at Delhi Technological University.
We reviewed how four-stroke diesel engines operate and analysed the ideal Diesel cycle.
Biodiesel was compared with petroleum diesel on performance and emissions.
The work is theoretical and literature-based: **no physical engine experiments were conducted.**

## 🎯 Project Objectives

- Understand the working principle of four-stroke diesel engines
- Study the ideal Diesel cycle and how compression and cut-off ratio affect thermal efficiency
- Study Specific Fuel Consumption (SFC)
- Compare biodiesel with conventional petroleum diesel
- Understand how alternative fuels affect engine performance and emissions

## 🧠 Key Concepts Covered

| Area | Topics |
|---|---|
| **Engine fundamentals** | Four-stroke cycle, compression ignition, fuel injection |
| **Thermodynamics** | Ideal Diesel cycle, compression ratio, cut-off ratio, thermal efficiency, SFC |
| **Fuels** | Biodiesel, transesterification, blends (B5, B20, B100) |
| **Simulation** | Simplified EES model of the four-stroke cycle (pressure vs. crank angle) |

## ⚙️ Four-Stroke Diesel Engine

| Stroke | Piston | Valves | What happens |
|---|---|---|---|
| **Intake** | TDC → BDC | Intake open | Only air is drawn into the cylinder |
| **Compression** | BDC → TDC | Both closed | Air is compressed (typically 14:1 to 22:1), becoming hot enough to ignite fuel; fuel is injected near the end |
| **Power** | TDC → BDC | Both closed | Fuel ignites by compression; expanding gases push the piston and produce work |
| **Exhaust** | BDC → TDC | Exhaust open | Burnt gases are expelled |

## 🔥 Thermodynamic Analysis

The ideal Diesel cycle has four processes: isentropic compression, constant-pressure heat addition, isentropic expansion and constant-volume heat rejection.

| Parameter | Meaning | Effect |
|---|---|---|
| **Compression ratio** ($r$) | $V_1 / V_2$ | Higher $r$ raises efficiency, but also peak pressure and material demands |
| **Cut-off ratio** ($r_c$) | $V_3 / V_2$, the volume expansion during heat addition | Higher $r_c$ lowers efficiency |
| **Thermal efficiency** ($\eta$) | Fraction of heat input converted to work | See equation below |
| **SFC** | Fuel consumed per unit power (kg/kWh) | Lower is better; inversely related to efficiency |

$$\eta = 1 - \frac{1}{r^{\gamma-1}}\left[\frac{r_c^{\gamma}-1}{\gamma\,(r_c-1)}\right]$$

## 🌱 Biodiesel vs. Petroleum Diesel

| Parameter | Biodiesel | Petroleum diesel |
|---|---|---|
| **Power and fuel efficiency** | Slightly lower (about 5–10%) due to lower energy content | Slightly higher |
| **Lubricity** | Better | Lower |
| **CO and particulates** | Lower | Higher |
| **NOx** | May be higher | Lower |
| **Cold weather** | Prone to gelling | Better |
| **Engine compatibility** | Low blends (B5, B20) suit modern engines; high blends may affect older seals and hoses | Stable in all engines |

## 🛠️ Tools & Technologies

- **Engineering Equation Solver (EES)**: the team's simplified four-stroke simulation, coded by teammate Pushkar Dev and documented in the report
- **Thermodynamics**: Diesel cycle analysis, efficiency and SFC
- **IC Engines**: four-stroke operation, injection, alternative fuels

## 👤 My Contribution

My part was the **literature review and thermodynamic study**:

- Reviewed four-stroke diesel engine fundamentals
- Studied the ideal Diesel cycle and its deviations in real engines
- Examined the effect of compression ratio and cut-off ratio on thermal efficiency
- Studied Specific Fuel Consumption
- Compared biodiesel and petroleum diesel on power output, fuel efficiency, lubrication and emissions (lower CO and particulates, potentially higher NOx)

**Team:** Pushkar Dev (EES coding), Shivansh Vats (literature review), Suraj Yadav (literature review). I did not write the EES code or conduct physical experiments.

## 💡 Key Learnings

- Higher compression ratio improves ideal efficiency, while a larger cut-off ratio reduces it
- SFC and thermal efficiency are two views of the same fuel-economy question
- Biodiesel trades slightly lower power and possible NOx increases for lower CO and particulates and better lubricity
- A simplified air-standard simulation shows cycle shape, but real engines also lose efficiency to heat loss, incomplete combustion and friction

## ✅ Conclusion

Thermodynamic analysis explains why diesel engines are efficient and which parameters control that efficiency.
Biodiesel is a promising alternative fuel, especially in low blends, though cold-weather handling and NOx remain challenges.

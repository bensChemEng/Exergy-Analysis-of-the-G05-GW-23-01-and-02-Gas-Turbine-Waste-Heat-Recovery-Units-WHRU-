[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Exergy Analysis of the G05-GW-23-01 and 02 Gas-Turbine Waste Heat Recovery Units (WHRU) from Booster Gas Compressors (Excel), Rhourde-Nouss

**Rhourde-Nouss's Natural Gas Central Processing Facility, Southeastern Algeria**

<p align="center">
  <img src="Images/figure1_whru_schematic.png" alt="Schematic view of the G05-GW-23-01 and 02 Waste Heat Recovery Units" width="900">
  <br>
  <em>Figure 1: G05-GW-23-01 and 02 Waste Heat Recovery Units from Booster Gas Compressors, schematic view (not to scale).</em>
</p>

## Contents

- [Overview](#overview)
- [Method](#method)
- [Key Results](#key-results)
- [Why the UA Split Matters](#why-the-ua-split-matters)
- [Figures](#figures)
- [Tools](#tools)
- [Skills](#skills)
- [Notes](#notes)

## Overview
Exergy analysis of a double Waste Heat Recovery Unit (WHRU) installation recovering heat from the exhaust gases of the booster gas compressor turbines in a Central Processing Facility (CPF) for natural gas treatment.

The exergy efficiency of a gas-turbine WHRU is calculated from the gas and oil exergies evaluated row by row over the 15 rows of the model. Two temperature profile configurations are compared to show how the modeling assumption changes the location and magnitude of the exergy destruction.

## Method
- Gas and oil exergies computed for each of the **15 rows** of the model.
- Two configurations compared:
  - **Linear temperature profile:** linear temperature rise of the oil and linear temperature decay of the exhaust gas between the unit inlets and outlets.
  - **UA split:** row-specific UA, temperatures and pressures.
- Exergy destruction (ΔĖ<sub>destruction</sub>) and exergy efficiency (η<sub>ex</sub>) evaluated per row, together with the cumulative share of the total exergy destruction.

## Key Results
- **Exergy efficiency:** η<sub>ex</sub> = **56,899 %**, with **2,825 MW** of exergy destroyed (the same for both configurations, which share the same inlet and outlet states).
- **Distribution of the exergy destruction:**

| Configuration | Share of destruction in the first 3 rows | Cumulative share reached |
|---|---|---|
| UA split (row-specific UA) | 50,31 % | 92,05 % by row 9 |
| Linear temperature profile | 27,80 % | 90,38 % by row 12 |

## Why the UA Split Matters
A linear temperature profile between the inlets and outlets of both streams forces the same thermal duty on every row (12436 kW / 15 = **829 kW**). The gas-to-oil temperature difference shrinks from about 403 K at the hot end to about 35 K at the cold end, so carrying a constant duty would require a UA rising from about **2,1 kW/K** on the first row to about **17,9 kW/K** on the last, a factor of about 8, whereas the installed rows have a nearly uniform UA of about 4 to 6 kW/K. This is not physically possible, because UA is set by the geometry and the film coefficients of each row, not by the temperature profile imposed on the unit. The UA split uses the row-specific UA, so the row duty decays from about 1,7 MW on the first row to about 0,2 MW on the last, and it shows that the exergy destruction is concentrated in the first rows of the unit (18,8 % in the first row against 9,5 % with the linear profile), which the linear profile spreads out over many more rows.

## Figures

<p align="center">
  <img src="Images/figure2_row_by_row_comparison.png" alt="Row-by-row linear temperature vs UA split profiles, exergy efficiency and exergy destruction comparison" width="900">
  <br>
  <em>Figure 2: Row-by-Row Linear Temperature vs UA Split profiles, Exergy Efficiency (η<sub>ex</sub>) and Exergy Destruction (ΔĖ<sub>destruction</sub>) Comparison.</em>
</p>

<p align="center">
  <img src="Images/figure3_combined_comparison.png" alt="Combined row-by-row linear temperature vs UA split profiles, exergy efficiency and exergy destruction comparison" width="900">
  <br>
  <em>Figure 3: Combined Row-by-Row Linear Temperature vs UA Split profiles, Exergy Efficiency (η<sub>ex</sub>) and Exergy Destruction (ΔĖ<sub>destruction</sub>) Comparison.</em>
</p>

The combined Veusz plots show the importance of using a row-specific UA (UA split) rather than a linear temperature profile between the inlets and outlets of both streams. The linear profile forces a constant thermal duty of 829 kW on each row, which would require UA to vary by a factor of about 8 along the unit, and this is physically not possible for the installed geometry.

## Tools
Microsoft Excel: Mode Establishment and Calculations

Veusz: Scientific Plots

## Skills
Exergy Analysis - Exergy Efficiency - Exergy Destruction - Waste Heat Recovery Unit Modeling and Analysis

## Notes

Inputs are sanitized; no confidential plant or vendor data is included.

*This repository is only a preview of some results from the model developed in Excel (no workbook is attached).*

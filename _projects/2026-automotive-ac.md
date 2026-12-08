---
layout: project
title: Lightweight Pedestrian Truss Bridge Design
description: Structural analysis and optimization of a pedestrian truss bridge to minimize material weight while satisfying strength and deflection requirements.
technologies:
  - Statics
  - Mechanics of Solids
  - Structural Analysis
  - Engineering Design
featured: true

image: /assets/images/pedestrian-bridge/part-h.jpg
imagealt: Final lightweight pedestrian truss bridge design

---

## Executive Summary

This project evaluates the conversion of an automobile air-conditioning system from R-134a to R-1234yf while maintaining a cooling capacity of 6.50 kW, an evaporator temperature of 5°C, and a condenser temperature of 50°C.

Using refrigerant property tables and thermodynamic equations, I determined the operating pressures, state properties, and overall performance of the redesigned system. The results showed a 33.65% increase in required refrigerant mass flow rate, a 14.52% increase in required compressor displacement at constant speed and volumetric efficiency, and a 9.64% decrease in cooling COP.

Based on these results, modifications to the compressor and expansion valve may be necessary to maintain the original cooling capacity.

## Project Objectives and Requirements

The objective of this project is to evaluate the thermodynamic performance of an automobile air-conditioning system when converting from R-134a to R-1234yf refrigerent while maintaining the same cooling capacitym, evaporator temperature, and condenser temperature.

Using refrigerant property tables and thermodynamic relationships, the replacement system is analyzed to determine changes in operating pressures, refrigerant mass flow rate, compressor power, and cooling efficiency. The results are used to evaluate potential modifications to the compressor and expansion valve.

### Design Requirements
The following requirements apply to the original and replacement system. Both saturation temperatures are held fixed during the refrigerant conversion to isolate the effects of changing refrigerant.

| Parameter | Specified Value |
|---|---|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5°C |
| Condenser saturation temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve | Isenthalpic process |

## System Configuration and Assumptions

The automobile air-conditioning system operates using a conventional vapor-compression refrigeration cycle consisting of four primary components: a compressor, condenser, expansion valve, and evaporator.

![Vapor-compression refrigeration cycle]({{ '/assets/images/ac-system.jpg' | relative_url }})

*Figure 1. Vapor-compression refrigeration cycle with specified operating conditions.*

### Modeling Assumptions

- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines
- Saturated vapor enters the compressor 
- Saturated liquid leaves the condenser 
- The expansion valve is isenthalpic: h₄ = h₃.
- Compressor isentropic efficiency is 75% for both refrigerants
- Changes in kinetic and potential energy are negligible

## R-134a Baseline

The original automobile air-conditioning system operates using R-134a refrigerant. The baseline operating conditions and performance values provided in the project specifications are summarized below. These values serve as a reference for evaluating the thermodynamic performance of the replacement R-1234yf system.

| Quantity | R-134a Baseline |
|---|---:|
| Evaporator pressure (bar absolute) | 3.626 |
| Condenser pressure (bar absolute) | 13.189 |
| Refrigeration effect (kJ/kg) | 129.20 |
| Refrigerant mass flow rate (kg/s) | 0.05031 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 |
| Compressor power (kW) | 1.79 |
| Cooling COP | 3.63 |
| Condenser heat rejection (kW) | 8.29 |
| Compressor inlet volume flow (m³/h) | 10.19 |
| Compressor pressure ratio | 3.64 |

## Part A: Operating Pressure Analysis

The operating pressures of the replacement R-1234yf system were determined using the saturated-temperature property table at the specified evaporator and condenser temperatures. The compressor pressure ratio was then calculated and compared with the original R-134a system.

![Part A operating pressure calculations]({{ '/assets/images/thermo-part-a.jpg' | relative_url }})

*Figure 2. Operating pressure and compressor pressure ratio calculations for R-1234yf.*

### Operating Pressure Results

| Parameter | R-134a | R-1234yf |
|---|---:|---:|
| Evaporator pressure (bar absolute) | 3.626 | 3.73075 |
| Condenser pressure (bar absolute) | 13.189 | 13.023 |
| Compressor pressure ratio | 3.64 | 3.49 |

The conversion to R-1234yf results in a 4.12% reduction in compressor pressure ratio while maintaining the specified evaporator and condenser saturation temperatures.

## Part B: Thermodynamic State Analysis

The thermodynamic properties of R-1234yf were determined at each of the four states using the supplied refrigerant property tables. The compressor discharge enthalpy was calculated using the specified isentropic efficiency of 75%, and the expansion valve was modeled as an isenthalpic process.

![Part B thermodynamic state calculations]({{ '/assets/images/thermo-part-b.jpg' | relative_url }})

*Figure 3. Thermodynamic state property calculations for the R-1234yf refrigeration cycle.*

### Thermodynamic State Results

| State | Description | Pressure (bar absolute) | Temperature or Phase | Enthalpy (kJ/kg) |
|---|---|---:|---|---:|
| 1 | Compressor inlet | 3.73075 | Saturated vapor, 5°C | 366.52 |
| 2s | Isentropic compressor outlet | 13.023 | Saturated mixture, 50°C | 388.59 |
| 2 | Actual compressor outlet | 13.023 | Superheated vapor | 395.95 |
| 3 | Condenser outlet | 13.023 | Saturated liquid, 50°C | 269.85 |
| 4 | Expansion valve outlet | 3.73075 | Saturated mixture, 5°C | 269.85 |

### Additional Thermodynamic Properties

| Property | Value |
|---|---:|
| Compressor inlet entropy (kJ/kg·K) | 1.5987 |
| Isentropic compressor outlet entropy (kJ/kg·K) | 1.5987 |
| Compressor inlet specific volume (m³/kg) | 0.048235 |
| Expansion valve outlet quality | 0.396 |
| Isentropic compressor outlet quality | 0.97222 |

The isentropic compressor outlet was determined to lie within the saturation dome, whereas the actual compressor outlet was determined to be in the superheated vapor region. The expansion valve outlet has a vapor quality of approximately 39.6%, indicating a liquid-vapor mixture entering the evaporator.

## Part C: System Performance Calculations

Using the thermodynamic properties determined in Part B, the performance of the R-1234yf refrigeration system was evaluated while maintaining the required evaporator cooling capacity of 6.50 kW. The analysis includes the refrigeration effect, required refrigerant mass flow rate, compressor power, cooling coefficient of performance, condenser heat rejection, and compressor inlet volumetric flow rate.

![Part C system performance calculations]({{ '/assets/images/thermo-part-c.jpg' | relative_url }})

*Figure 4. System performance calculations for the R-1234yf refrigeration cycle.*

### System Performance Results

| Parameter | R-1234yf Result |
|---|---:|
| Evaporator cooling capacity (kW) | 6.50 |
| Refrigeration effect (kJ/kg) | 96.67 |
| Required refrigerant mass flow rate (kg/s) | 0.06724 |
| Compressor power (kW) | 1.979 |
| Cooling COP | 3.28 |
| Condenser heat rejection (kW) | 8.479 |
| Compressor inlet volumetric flow rate (m³/s) | 0.003243 |
| Compressor inlet volumetric flow rate (m³/h) | 11.67 |

The redesigned system maintains the required cooling capacity of 6.50 kW with a compressor power input of 1.979 kW and a cooling COP of 3.28. These results are used in Part D to evaluate the performance differences and component modifications associated with the refrigerant conversion.

## Part D: Refrigerant Conversion Evaluation

The performance of the redesigned R-1234yf system was compared with the original R-134a system to evaluate the effects of refrigerant conversion while maintaining the same cooling capacity and evaporator and condenser saturation temperatures.

![Part D refrigerant conversion calculations]({{ '/assets/images/thermo-part-d.jpg' | relative_url }})

*Figure 5. Performance comparison and percentage-change calculations for the refrigerant conversion.*

### Refrigerant Performance Comparison

| Parameter | R-134a | R-1234yf | Percentage Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar absolute) | 3.626 | 3.73075 | +2.89% |
| Condenser pressure (bar absolute) | 13.189 | 13.023 | -1.26% |
| Compressor pressure ratio | 3.64 | 3.49 | -4.12% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.95 | N/A |
| Compressor power (kW) | 1.79 | 1.979 | +10.56% |
| Cooling COP | 3.63 | 3.28 | -9.64% |
| Condenser heat rejection (kW) | 8.29 | 8.479 | +2.28% |
| Compressor inlet volumetric flow rate (m³/h) | 10.19 | 11.67 | +14.52% |
| Relative compressor displacement | 1.0000 | 1.1452 | +14.52% |

The compressor discharge enthalpies are included for completeness. A direct percentage comparison is not meaningful because the refrigerant property tables may use different enthalpy reference states.

### D.8 – Engineering Implications of Refrigerant Conversion

**Compressor**

Even though the cooling capacity stays the same, the compressor requirements change when switching to R-1234yf. The new refrigerant absorbs less heat per kilogram, meaning more refrigerant needs to circulate through the system. Assuming the compressor speed and volumetric efficiency stay the same, the compressor displacement would need to increase by 14.52%. The compressor would also need to handle a 10.56% increase in power.

**Expansion Valve**

The expansion valve may need to be resized or adjusted because the required refrigerant mass flow rate increases by 33.65%. The change in operating pressures and refrigerant properties may also affect how much refrigerant can flow through the original valve.

**Condenser**

The condenser needs to reject 2.28% more heat due to the increase in compressor power. The original condenser should be evaluated to determine if it can handle this additional heat while maintaining the required temperature of 50°C.

**Energy Efficiency**

The cooling COP decreases from 3.63 to 3.28. This means that although the new system provides the same amount of cooling, it requires more energy to do so.

Overall, these results show that changing the refrigerant is not as simple as replacing one fluid with another. Several components may need to be modified to maintain the original cooling capacity.

## Engineering Recommendations and Conclusion

Based on the results of this analysis, the R-1234yf refrigeration system can provide the required cooling capacity of 6.50 kW, but several changes to the original system may be necessary.

The main recommendations are:

- Increase the compressor displacement by approximately 14.52% if compressor speed and volumetric efficiency remain unchanged.
- Evaluate the compressor's ability to handle the 10.56% increase in power requirements.
- Resize or recalibrate the expansion valve to accommodate the increased refrigerant mass flow rate.
- Verify that the condenser can handle the additional 2.28% heat rejection requirement.

Although the redesigned system maintains the original cooling capacity and operating temperatures, its cooling COP decreases by 9.64%. This shows that maintaining the same cooling capacity does not necessarily mean maintaining the same energy efficiency.

This analysis is based on a simplified refrigeration cycle. In an actual automobile air-conditioning system, additional factors such as pressure losses, superheat, subcooling, compressor speed, and component design would need to be considered before implementing these changes.

Overall, this project demonstrates how changing the refrigerant can affect the performance and design requirements of an air-conditioning system, even when the required cooling capacity remains unchanged.

## References

1. Cornell University, MAE 2210: Homework 11 – Automobile Air-Conditioning System, R-134a Baseline and Conversion to R-1234yf.
2. MAE 2210, R-1234yf Property Tables, supplied Excel spreadsheet.
3. Chemours, Opteon™ YF Refrigerant Thermodynamic Properties, as provided in the course property tables.
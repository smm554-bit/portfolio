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

**ENGRD 2020 – Statics and Mechanics of Solids | Fall 2026**

## Executive Summary

This project investigates a lightweight pedestrian bridge spanning a 12 m gorge. The objective was to develop a truss that supports a uniformly distributed 30 kN pedestrian load, meets a minimum factor of safety of 2.0 and limits vertical deflection to 25 mm while reducing material usage.

Two iterations of a six-panel Pratt-style steel truss were evaluated. The initial solid circular members failed the diagonal buckling requirement. The improved hollow circular members increased buckling resistance while reducing the mass of the two longitudinal trusses from approximately 574 kg to 303 kg. Including member self-weight, the improved design has an idealized minimum factor of safety of 2.29 and a maximum calculated deck-joint vertical deflection of 2.57 mm.

## Design Requirements

| Parameter | Requirement |
|---|---|
| Span | 12 m |
| Truss height | 2–3 m |
| Bridge width | 2 m |
| Distributed pedestrian load | 30 kN total |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |
| Configuration | Symmetric planar pin-jointed trusses |
| Self-weight | Included in final verification |
| Objective | Reduce structural material usage |

## A. Initial Truss Design and Geometry

A symmetric Pratt-style configuration was selected because its interior diagonal members primarily carry tension under the specified pedestrian load, reducing the number of long compression members. The 2.5 m height satisfies the specified range. Six equal panels simplify fabrication and the force analysis. Two identical longitudinal trusses are spaced 2 m apart.

| Geometry | Value |
|---|---:|
| Span | 12 m |
| Height | 2.5 m |
| Width | 2 m |
| Number of panels | 6 |
| Panel length | 2 m |
| Diagonal angle to horizontal | 51.34° |
| Members per truss | 21 |
| Total members | 42 |

| Member category | Quantity per truss | Length per member (m) | Total per truss (m) |
|---|---:|---:|---:|
| Horizontal | 10 | 2.000 | 20.000 |
| Vertical | 5 | 2.500 | 12.500 |
| Diagonal | 6 | 3.202 | 19.212 |
| **Total** | **21** | | **51.712** |

Total member length for both trusses: approximately 103.424 m using rounded member lengths.

![Initial sketches and dimensioned truss geometry]({{ '/assets/images/pedestrian-bridge/part-a.jpg' | relative_url }})

## B. Loading and Support Reactions

The 30 kN pedestrian load is divided equally between the two longitudinal trusses. Each truss therefore carries 15 kN, equivalent to 1.25 kN/m. The distributed load is converted into concentrated bottom-joint loads using tributary lengths. End joints have half the tributary length of interior joints.

| Joint(s) | Tributary length per joint (m) | Pedestrian load per joint (kN) |
|---|---:|---:|
| A, G | 1 | 1.25 |
| B, C, D, E, F | 2 | 2.50 |

| Reaction | Pedestrian loading only (kN) |
|---|---:|
| Ax | 0 |
| Ay | 7.50 |
| Gy | 7.50 |

![Initial free-body diagram and support reactions]({{ '/assets/images/pedestrian-bridge/part-b.jpg' | relative_url }})

## C. Member Force Analysis

The method of joints was used to calculate the axial member forces. Unknown forces were initially assumed to act in tension. Negative results indicate compression. Symmetry allows corresponding members on opposite sides to share the same calculated force.

| Members | Quantity per truss | Force per member (kN) | Type |
|---|---:|---:|---|
| AB, FG | 2 | 5.000 | Tension |
| BC, EF | 2 | 5.000 | Tension |
| CD, DE | 2 | 8.000 | Tension |
| AH, GL | 2 | 8.004 | Compression |
| BH, FL | 2 | 2.500 | Tension |
| HC, LE | 2 | 4.802 | Tension |
| HI, LK | 2 | 8.000 | Compression |
| CI, EK | 2 | 1.250 | Compression |
| ID, KD | 2 | 1.601 | Tension |
| IJ, JK | 2 | 9.000 | Compression |
| JD | 1 | 0 | Zero-force |

The maximum tensile force is 8 kN and the maximum compressive force is 9 kN. The longer end diagonals also require special attention because buckling resistance depends on member length.

![Method of joints calculations]({{ '/assets/images/pedestrian-bridge/part-c.jpg' | relative_url }})

## D. Initial Design: Solid Steel Members

ASTM A36 structural steel was selected for the initial model because of its strength and stiffness. Material properties were taken from the course textbook table and converted to SI units. A uniform 30 mm solid circular cross-section was selected as an initial trial dimension.

| Property | Textbook value | Rounded SI value used |
|---|---:|---:|
| Young's modulus | 29 million psi | 200 GPa |
| Yield strength | 36 ksi | 250 MPa |
| Specific weight | 0.284 lbf/in³ | 77.1 kN/m³ |
| Mass density | Derived from specific weight | 7850 kg/m³ |

| Cross-sectional property | Value |
|---|---:|
| Diameter | 30 mm |
| Area | 706.86 mm² |
| Area moment of inertia | 39,760.78 mm⁴ |

Axial stress was calculated using force divided by cross-sectional area. Euler buckling loads were calculated using an effective length factor of 1 for ideal pin-ended members. The initial design was evaluated under pedestrian loading before including self-weight.

| Failure mode | Applied force (kN) | Critical load (kN) | Factor of safety | Result |
|---|---:|---:|---:|---|
| Yielding | 9.00 | 176.71 | 19.64 | Pass |
| Horizontal buckling | 9.00 | 19.62 | 2.18 | Pass |
| Vertical buckling | 1.25 | 12.56 | 10.05 | Pass |
| Diagonal buckling | 8.004 | 7.66 | 0.96 | Fail |

| Initial design mass calculation | Value |
|---|---:|
| Material volume | 0.07310 m³ |
| Combined longitudinal truss mass | 573.9 kg |
| Combined weight | 5.63 kN |

The initial design was rejected because the end diagonals were predicted to buckle even before reaching the yield strength. Increasing the solid diameter would add material, so a hollow cross-section was investigated instead. Deflection was not evaluated for the rejected iteration.

![Initial cross-section, stress, buckling and mass calculations]({{ '/assets/images/pedestrian-bridge/part-d.jpg' | relative_url }})

## E. Improved Design: Hollow Steel Members

The second iteration retains the original geometry but replaces the solid rods with hollow circular members. Moving material farther from the centroid increases the area moment of inertia while reducing the cross-sectional area and mass. The same nominal steel properties were assumed for this classroom model; a commercially available structural tubing grade would need separate confirmation.

| Cross-sectional property | Value |
|---|---:|
| Outer diameter | 50 mm |
| Inner diameter | 45 mm |
| Wall thickness | 2.5 mm |
| Area | 373.06 mm² |
| Area moment of inertia | 105,507.20 mm⁴ |

| Failure mode | Applied force (kN) | Critical load (kN) | Factor of safety | Result |
|---|---:|---:|---:|---|
| Yielding | 9.00 | 93.27 | 10.36 | Pass |
| Horizontal buckling | 9.00 | 52.07 | 5.79 | Pass |
| Vertical buckling | 1.25 | 33.32 | 26.66 | Pass |
| Diagonal buckling | 8.004 | 20.31 | 2.54 | Pass |

| Improved design mass calculation | Value |
|---|---:|
| Material volume | 0.03858 m³ |
| Combined longitudinal truss mass | 302.9 kg |
| Combined weight | 2.97 kN |
| Mass reduction relative to solid trial | 47.22% |

The improved design satisfies the preliminary strength requirements under pedestrian loading alone. The selected dimensions are a successful trial, not a demonstrated global minimum-mass solution.

![Improved cross-section, stress, buckling and mass calculations]({{ '/assets/images/pedestrian-bridge/part-e.jpg' | relative_url }})

### Design Iteration Comparison

| Parameter | Solid steel | Hollow steel |
|---|---:|---:|
| Outer diameter (mm) | 30 | 50 |
| Inner diameter (mm) | 0 | 45 |
| Area (mm²) | 706.86 | 373.06 |
| Moment of inertia (mm⁴) | 39,760.78 | 105,507.20 |
| Yielding FOS | 19.64 | 10.36 |
| Horizontal buckling FOS | 2.18 | 5.79 |
| Vertical buckling FOS | 10.05 | 26.66 |
| Diagonal buckling FOS | 0.96 | 2.54 |
| Longitudinal truss mass (kg) | 573.9 | 302.9 |
| Preliminary strength result | Fail | Pass |

## F. Self-Weight and Updated Loading

The hollow members have a weight per unit length of approximately 28.73 N/m. Half of each member's weight is assigned to each end joint as an equivalent nodal load. This maintains the idealized axial-force truss model.

| Member category | Length (m) | Weight per member (N) |
|---|---:|---:|
| Horizontal | 2.000 | 57.46 |
| Vertical | 2.500 | 71.83 |
| Diagonal | 3.202 | 91.99 |

| Joint(s) | Connected member weights, divided by 2 | Self-weight per joint (N) | Total load per joint (kN) |
|---|---|---:|---:|
| A, G | H + D | 74.73 | 1.325 |
| B, F | 2H + V | 93.38 | 2.593 |
| C, E | 2H + V + D | 139.37 | 2.639 |
| D | 2H + V + 2D | 185.37 | 2.685 |
| H, L | H + V + 2D | 156.64 | 0.157 |
| I, K | 2H + V + D | 139.37 | 0.139 |
| J | 2H + V | 93.38 | 0.093 |

Here H, V and D in the weight expression denote horizontal, vertical and diagonal member weights, not joint labels.

| Updated loading and reactions | Value (kN) |
|---|---:|
| Self-weight per truss | 1.485 |
| Pedestrian load per truss | 15.000 |
| Combined load per truss | 16.485 |
| Ax | 0 |
| Ay | 8.243 |
| Gy | 8.243 |

The method of joints was repeated with the updated loads. The member previously identified as zero-force, JD, now carries compression because of its top-joint self-weight loading.

| Members | Quantity | Pedestrian only (kN) | Combined load (kN) | Type |
|---|---:|---:|---:|---|
| AB, FG | 2 | 5.00 | 5.53 | T |
| BC, EF | 2 | 5.00 | 5.53 | T |
| CD, DE | 2 | 8.00 | 8.87 | T |
| AH, GL | 2 | 8.004 | 8.86 | C |
| BH, FL | 2 | 2.50 | 2.593 | T |
| HC, LE | 2 | 4.802 | 5.34 | T |
| HI, LK | 2 | 8.00 | 8.87 | C |
| CI, EK | 2 | 1.25 | 1.53 | C |
| ID, KD | 2 | 1.601 | 1.78 | T |
| IJ, JK | 2 | 9.00 | 9.98 | C |
| JD | 1 | 0 | 0.093 | C |

![Self-weight, updated free-body diagram and member force calculations]({{ '/assets/images/pedestrian-bridge/part-f.jpg' | relative_url }})

## G. Vertical Deflection Analysis

The unit-load method was used to determine the vertical deflection at the center of the bridge. The actual loading was removed and a virtual downward 1 kN load was applied at joint D. Virtual support reactions were 0.5 kN each. Virtual member force coefficients were obtained using the method of joints and dividing the virtual member forces by the 1 kN applied load.

Deflection is calculated by summing NnL/(AE) for every member, where N is the signed actual axial force, n is the signed virtual force coefficient, L is the member length, A is the cross-sectional area and E is the elastic modulus. For the hollow members, AE is approximately 74,612,000 N.

| Members | Quantity | N (kN) | n | L (mm) | Deflection contribution (mm) |
|---|---:|---:|---:|---:|---:|
| AB, FG | 2 | 5.53 | 0.4000 | 2000 | 0.1187 |
| BC, EF | 2 | 5.53 | 0.4000 | 2000 | 0.1187 |
| CD, DE | 2 | 8.87 | 0.8000 | 2000 | 0.3804 |
| AH, GL | 2 | −8.86 | −0.6403 | 3202 | 0.4868 |
| BH, FL | 2 | 2.593 | 0 | 2500 | 0 |
| HC, LE | 2 | 5.34 | 0.6403 | 3202 | 0.2933 |
| HI, LK | 2 | −8.87 | −0.8000 | 2000 | 0.3804 |
| CI, EK | 2 | −1.53 | −0.5000 | 2500 | 0.0512 |
| ID, KD | 2 | 1.78 | 0.6403 | 3202 | 0.0978 |
| IJ, JK | 2 | −9.98 | −1.2000 | 2000 | 0.6421 |
| JD | 1 | −0.093 | 0 | 2500 | 0 |
| **Total** | **21** | | | | **2.5693** |

Contributions were independently recomputed using unrounded member lengths and forces, so small differences from handwritten intermediate values are expected.

| Deck joint(s) | Downward vertical deflection (mm) |
|---|---:|
| A, G | 0 |
| B, F | 1.405 |
| C, E | 2.206 |
| D | 2.569 |

An additional numerical joint-equilibrium and unit-load check confirms that D has the largest downward deflection among the deck joints. The calculated maximum of 2.57 mm is below the allowable 25 mm.

![Virtual free-body diagram, unit-load member forces and deflection calculation]({{ '/assets/images/pedestrian-bridge/part-g.jpg' | relative_url }})

## H. Final Design Verification

The final strength checks use the combined pedestrian and member self-weight loading. The governing compressive force is approximately 9.98 kN, corresponding to a maximum axial stress of 26.75 MPa. The longest compression members govern the idealized buckling check.

| Failure mode | Final applied force (kN) | Capacity (kN) | Factor of safety | Result |
|---|---:|---:|---:|---|
| Yielding | 9.98 | 93.27 | 9.35 | Pass |
| Horizontal buckling | 9.98 | 52.07 | 5.22 | Pass |
| Vertical buckling | 1.53 | 33.32 | 21.78 | Pass |
| Diagonal buckling | 8.86 | 20.32 | 2.29 | Pass |

| Parameter | Requirement | Final result |
|---|---|---|
| Span | 12 m | 12 m |
| Height | 2–3 m | 2.5 m |
| Width | 2 m | 2 m |
| Pedestrian load | 30 kN | 30 kN |
| Minimum factor of safety | ≥ 2.0 | 2.29 |
| Vertical deflection | ≤ 25 mm | 2.57 mm |
| Member self-weight | Included | Included |
| Longitudinal truss mass | Minimize | 302.9 kg |
| Mass reduction | — | 47.22% |

![Final strength verification calculations and dimensioned design drawing]({{ '/assets/images/pedestrian-bridge/part-h.jpg' | relative_url }})


## Conclusion and Engineering Recommendations

The hollow circular member design is preferable to the initial solid member design because it reduces the longitudinal truss mass by approximately 47.2% while increasing the area moment of inertia and buckling resistance. The improved design satisfies the specified strength and deck-joint deflection criteria within the idealized planar model, including member self-weight. The governing failure mode is buckling of the end diagonals.

Further improvements could involve varying cross-sections according to the force and buckling requirements of each member rather than using one uniform size. A subsequent design stage should verify the actual tubing grade, connection capacity, local buckling, lateral bracing, out-of-plane stability, deck and transverse member weights, and additional applicable bridge loads. This is a conceptual classroom design rather than a construction-ready bridge. The reported mass includes only the two longitudinal trusses.

## References

- Cornell University, ENGRD 2020, Fall 2026, Portfolio Problem: Pedestrian Bridge.
- ENGRD 2020 course textbook, material properties table (U.S. customary units), Structural Steel (ASTM A36). [Add textbook title, edition and page number.]
- Course notes: method of joints, axial stress, and factor of safety. [Add relevant lecture references.]
- Euler buckling and unit-load method: [Add the actual reference consulted and verified for these methods.]

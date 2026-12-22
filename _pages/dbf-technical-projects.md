---
layout: project
title: Technical Projects
description: Fuselage design, composite manufacturing, and landing gear development.
permalink: /dbf/technical-projects/
nav: false
image: /assets/images/dbf/composites/fuselage.webp
imagealt: Manufactured carbon fiber fuselage
---

[← Back to Cornell Design Build Fly]({{ '/projects/cornell-dbf/' | relative_url }})

## Carbon Fiber Fuselage Design & Manufacturing

**2025–Present**

### Fuselage Design

I developed the fuselage geometry in SolidWorks around the aircraft's internal components, mission payloads, and structural mounting requirements.

I also used ANSYS airflow simulations to investigate changes in rear fuselage geometry and understand how the external shape influenced the surrounding flow.

![ANSYS fuselage pressure contour]({{ '/assets/images/dbf/composites/fuselage-cfd.webp' | relative_url }})

*ANSYS pressure visualization used during fuselage geometry development.*

### Manufacturing & Process Improvements

Through my experience manufacturing carbon fiber fuselages, I identified several opportunities to improve the consistency and quality of our layup process.

After conducting research and experimenting with different fabrication techniques, I implemented the following improvements:

- Introduced wax-based mold release.
- Improved vacuum bag positioning and breather placement.
- Achieved a vacuum reading of approximately 30 inHg.
- Improved corner quality and excess resin removal.

![Fuselage vacuum bagging]({{ '/assets/images/dbf/composites/vacuum-layup.webp' | relative_url }})

*Vacuum bagging during carbon fiber fuselage fabrication.*

### Composite Sandwich Construction

The increased payload requirements for the 2026–2027 competition introduced additional structural demands on the fuselage.

To address these requirements while limiting weight, I incorporated Nomex honeycomb core between carbon fiber skins in selected regions of the fuselage.

This design increases the effective thickness of the fuselage walls while limiting the amount of carbon fiber required.

### Current Results

The Iteration 1 aircraft incorporating the Nomex-reinforced fuselage has been successfully flight-tested. Mission-specific testing and further design improvements are planned for subsequent aircraft iterations.

---

## Main Landing Gear Design & Structural Analysis

**2026–Present | In Progress**

### Design Problem

The transition from a taildragger to a tricycle landing gear configuration, along with the addition of a belly hatch, required a redesign of the main landing gear attachment system.

As the primary designer of the main landing gear, I developed a concept consisting of two external legs and an internal U-shaped reinforcement frame intended to distribute landing loads through the fuselage structure.

<div style="display: flex; gap: 24px; align-items: center;">
  <div style="flex: 1; text-align: center;">
    <img src="{{ '/assets/images/dbf/landing-gear/lg-legs.webp' | relative_url }}" alt="External landing gear legs" style="width: 100%;">
    <em>External landing gear legs</em>
  </div>
  <div style="flex: 1; text-align: center;">
    <img src="{{ '/assets/images/dbf/landing-gear/lg-frame.webp' | relative_url }}" alt="Internal U-shaped reinforcement frame" style="width: 100%;">
    <em>Internal reinforcement frame</em>
  </div>
</div>

### Design Considerations

- Landing impact loads and structural strength.
- Aircraft overturn stability.
- Weight and material selection.
- Fuselage attachment integrity.
- Clearance for mission payloads and the belly hatch.

### Preliminary Engineering Analysis

I developed preliminary structural calculations using a conservative 4g landing load approximation and a single-wheel loading scenario.

The analysis includes bending stress, laminate thickness, adhesive shear and peel, and mechanical fastener loading.

| Preliminary design parameter | Value |
|---|---:|
| Estimated single-wheel load | 180 lbf |
| Main bending moment | 639 lbf·in |
| Trial laminate thickness | 0.27 in |
| Trial laminate width | 2.0 in |
| Estimated leg strength factor of safety | 1.80 |
| Landing gear angle | 37° |
| Calculated overturn angle | 61.8° |

![Preliminary landing gear structural calculations]({{ '/assets/images/dbf/landing-gear/lg-math.webp' | relative_url }})

*Preliminary landing load, bending stress, and attachment calculations.*

### Material Selection & Design Iteration

Carbon fiber is my preferred material due to its strength-to-weight ratio and promising preliminary strength calculations.

The initial solid carbon fiber design required approximately 27 plies. To further optimize weight and stiffness, I am currently investigating alternative composite cross-sections, including carbon fiber skins wrapped around a lightweight foam core.

Steel has also been considered as an alternative material.

### Attachment Development

I am developing a combined adhesive and mechanical fastening approach for connecting the landing gear to the fuselage structure.

My preliminary calculations identified adhesive peel as a potential failure mode, despite favorable predicted shear strength. Mechanical fasteners are therefore being incorporated to provide additional resistance to separation.

I am also exploring reinforced inserts within the Nomex honeycomb at attachment locations to distribute concentrated loads and reduce the risk of local core crushing.

### Current Development

The redesigned main landing gear is currently being integrated into the Iteration 2 aircraft assembly.

Manufacturing and initial physical testing are planned by the end of winter. Further analysis and testing will be used to evaluate structural strength, stiffness, and attachment performance.

---

## Future Development

The 2026–2027 aircraft development process consists of three development iterations followed by a fourth, final competition aircraft.

Further design refinement, manufacturing, mission validation, and flight testing are planned throughout spring 2027 in preparation for the April competition.

This portfolio will be updated as these projects progress.

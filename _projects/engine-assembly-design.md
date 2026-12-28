---
layout: page
title: Radial Engine Assembly & Structural Analysis
permalink: /projects/engine-assembly-design/
description: CATIA V5 part modeling, assembly design, and finite element analysis of a connecting rod.
track: Course project
importance: 3
---

**Computer-Aided Design | Sejong University | 2026**

## Overview

I modeled and assembled a radial engine mechanism in CATIA V5 as part of a project-based learning (PBL) module. The project combined component-level design, assembly constraints, mass-property evaluation, engineering drawings, and finite element analysis (FEA) of a connecting rod.

## CAD modeling and assembly

- Modeled 10 component types, including the main rod, connecting rod, piston, piston ring, bearings, bushings, and pins.
- Created main-rod, connecting-rod, and piston subassemblies and integrated them into the radial engine assembly.
- Applied assembly constraints and evaluated the mass properties of the completed CAD assembly.

| Assembly property | Reported value |
| :--- | ---: |
| Total CAD assembly mass | 13.065 kg |
| Distance to center of mass, measured from the assigned reference | 243.301 mm |

## Connecting rod FEA

The static analysis approximated compressive force transmitted from the piston to the connecting rod during combustion. The force was calculated from piston area and an assumed combustion pressure: **F = P × A**.

| Analysis input | Value |
| :--- | :--- |
| Piston diameter | 92 mm |
| Assumed combustion pressure | 5 MPa |
| Applied axial compressive force | 33.238 kN |
| Global mesh size / sag | 4 mm / 0.4 mm |
| Local mesh size / sag | 1.2 mm / 0.15 mm |
| Element type | Parabolic |
| Boundary condition | Clamp at the main-rod connection bore |
| Load location | Piston connection bore |

### Reported results

| Metric | Value |
| :--- | ---: |
| Maximum von Mises stress | 336.956 MPa |
| Maximum displacement | 0.165 mm |
| Estimated equivalent elastic strain | 0.001605 |
| Estimated factor of safety | 0.742 |

The reported factor of safety was below 1 under the assumed material and load conditions, indicating potential yielding. I identified connection geometry and material strength as potential areas for improvement. This static, linear-elastic estimate did not account for cyclic loading, inertia, or nonlinear material behavior, so it is not a validation of operating-engine durability.

## Engineering takeaways

During assembly, I encountered difficulties applying angular constraints and selecting the correct reference axis for mass-property measurements. Resolving these issues reinforced my understanding of degrees of freedom, constraint relationships, and systematic CAD troubleshooting.

**Tools and skills:** CATIA V5 · Part Design · Assembly Design · Drafting · Finite Element Analysis · Mechanical Design

*The numerical values above are from my 2026 course project report; the analysis has not been independently rerun.*

[← Back to projects]({{ '/projects/' | relative_url }})

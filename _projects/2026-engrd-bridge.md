---
layout: project
title: "2026 ENGRD Bridge"
description: "Design and weight reduction of a pedestrian truss bridge."
permalink: /projects/2026-engrd-bridge/
featured: true
image: /bridge-12.png
imagealt: Final pedestrian bridge design
---

## Project Overview

ENGRD 2020 - Fall 2026 Portfolio Project

The goal of this project was to design a 12 m pedestrian bridge across a gorge in Ithaca using as little structural material as possible. The bridge is 2 m wide and has two identical trusses that share the 30 kN pedestrian load. The minimum factor of safety is 2, and the maximum allowable vertical deflection is 25 mm. The weight of the truss members is also included in the final calculations.

## Truss Geometry

The proposed design is a modified Pratt truss with six 2 m panels. Rather than keeping the height constant, the upper chord rises from 2 m at the first interior joint to 3 m at the center. The larger depth near the center is intended to help resist the higher bending demand there. Each truss has 12 joints, 21 members, a pin support and a roller support. Since 21 + 3 = 2(12) and the geometry is triangulated, the planar truss is stable and statically determinate.

![Dimensioned side and top views](/portfolio/bridge-01.png)

## Free-Body Diagram and Member Forces

The pedestrian load is divided equally between the two trusses, giving 15 kN per truss. The distributed load is represented by 2.5 kN at each interior deck joint and 1.25 kN at each end joint. The initial vertical reactions are 7.5 kN each, before adding the weight of the members.

![Free-body diagram and reactions](/portfolio/bridge-02.png)

The method of joints was used to determine the axial force in each member. Because both the loading and geometry are symmetrical, the forces on the right half are equal to those in the corresponding members on the left. The upper chord is in compression and the bottom chord is in tension. The two inner diagonals also carry compression.

![Method of joints A through C](/portfolio/bridge-03.png)

![Method of joints I through D and symmetry](/portfolio/bridge-04.png)

![Member forces under pedestrian loading only](/portfolio/bridge-05.png)

## Material Selection and Structural Mass

ASTM A500 Grade C structural steel was selected because its stiffness is useful for long compression members. Square hollow tubes were chosen because they place material away from the center of the section, increasing the second moment of area without requiring a solid cross-section. The upper chord and end posts use 40 x 40 x 3 mm tubes, while the remaining members use 30 x 30 x 3 mm tubes. The calculations use nominal dimensions and ideal square corners.

![Cross-sections, material properties, mass and updated reactions](/portfolio/bridge-06.png)

The calculated mass of both longitudinal trusses is 280.35 kg. One truss weighs approximately 1.375 kN. This increases each vertical support reaction to 8.188 kN. The mass estimate is for the truss members only, not the deck, joints or lateral bracing.

## Stress Analysis and Factor of Safety

To account for self-weight, half the weight of each member was assigned to each of its end joints. The method of joints was then repeated with these additional loads.

![Self-weight at the joints](/portfolio/bridge-07.png)

![Updated member force calculations](/portfolio/bridge-08.png)

The table below includes the final forces, axial stresses and factors of safety. Positive values represent tension and negative values represent compression. Euler buckling was checked for each compression member using a pin-ended effective length factor of 1.

| Members | Force (kN) | Stress (MPa) | Yielding FS | Buckling FS |
|---|---:|---:|---:|---:|
| AB, FG | +6.864 | +21.19 | 16.28 | - |
| BC, EF | +6.864 | +21.19 | 16.28 | - |
| CD, DE | +8.808 | +27.18 | 12.69 | - |
| AH, LG | -9.708 | -21.86 | 15.78 | 2.59 |
| HI, KL | -9.079 | -20.45 | 16.87 | 5.22 |
| IJ, JK | -8.519 | -19.19 | 17.98 | 5.56 |
| BH, FL | +2.575 | +7.95 | 43.41 | - |
| CI, EK | +0.673 | +2.08 | 166.15 | - |
| DJ | +4.025 | +12.42 | 27.77 | - |
| HC, LE | +2.749 | +8.48 | 40.67 | - |
| ID, KD | -0.869 | -2.68 | 128.61 | 8.83 |

![Yielding and buckling calculations](/portfolio/bridge-09.png)

Members CD and DE have the highest axial stress, but yielding is not the limiting failure mode. Members AH and LG have the lowest buckling factor of safety at 2.59. This is why the larger tubes were retained along the upper chord and end posts. The minimum factor of safety exceeds the required value of 2 for the idealized planar model.

## Vertical Deflection

The unit-load method was used to find the deflection at joint D. A 1 kN downward virtual load was placed at D, and the resulting member forces were divided by 1 kN to obtain the dimensionless virtual-force coefficients, n. The products of the actual force, virtual-force coefficient and member length were divided by the axial stiffness of each member and added together.

![Unit-load diagram and deflection calculations](/portfolio/bridge-10.png)

| Members | Number | Length (m) | Virtual coefficient n | Contribution per member (mm) |
|---|---:|---:|---:|---:|
| AB, FG | 2 | 2.000 | +0.500000 | +0.105930 |
| BC, EF | 2 | 2.000 | +0.500000 | +0.105930 |
| CD, DE | 2 | 2.000 | +0.800000 | +0.217477 |
| AH, LG | 2 | 2.828 | -0.707107 | +0.218637 |
| HI, KL | 2 | 2.062 | -0.824621 | +0.173808 |
| IJ, JK | 2 | 2.062 | -1.030776 | +0.203868 |
| BH, FL | 2 | 2.000 | 0 | 0 |
| CI, EK | 2 | 2.500 | -0.300000 | -0.007787 |
| DJ | 1 | 3.000 | +0.500000 | +0.093161 |
| HC, LE | 2 | 2.828 | +0.424264 | +0.050901 |
| ID, KD | 2 | 3.202 | +0.320156 | -0.013748 |

Multiplying each contribution by the number of corresponding members and adding the results gives a downward deflection of 2.203 mm at D. This is well below the 25 mm limit.

## Design Iterations

The three designs use the same truss geometry so that the effect of changing the tube sizes can be compared directly. The first design uses 50 mm tubes for every member. The second reduces all tubes to 40 mm. The third uses larger tubes only for the upper chord and end posts, and smaller tubes for the remaining members. Self-weight was recalculated for each design.

| Design | Tube sizes (mm) | Mass of both trusses (kg) | Minimum FS | Center deflection (mm) |
|---|---|---:|---:|---:|
| 1 | 50 x 50 x 3 | 442.41 | 5.03 | 1.60 |
| 2 | 40 x 40 x 3 | 348.28 | 2.53 | 1.98 |
| 3 | 40 x 40 x 3 and 30 x 30 x 3 | 280.35 | 2.59 | 2.20 |

![Weight reduction calculation](/portfolio/bridge-11.png)

Using two tube sizes reduced the mass by 36.63% compared with the first design. Although deflection increased slightly, it remained well within the limit. Reducing the size of the less heavily loaded members also reduced the self-weight acting on the critical compression members. Design 3 was therefore selected as the lightest of the three alternatives tested.

## Final Design and Recommendations

![Final design showing the two tube sizes](/portfolio/bridge-12.png)

The final design weighs 280.35 kg for both trusses, with a minimum calculated factor of safety of 2.59 and a center deflection of 2.203 mm. Both requirements are satisfied in the planar model. Before constructing a real bridge, the connections, deck loads, lateral bracing and out-of-plane stability would need to be checked. The end posts AH and LG should receive particular attention because buckling controls their design.



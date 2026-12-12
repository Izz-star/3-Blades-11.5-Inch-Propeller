11.5 × 5 Inch UAV Propeller

A 3D CAD design of a custom propeller featuring a three-blade configuration, developed using Autodesk Fusion 360 for a fixed-wing Unmanned Aerial Vehicle (UAV).

"11.5 Inch UAV Propeller" (preview.png)

🔍 "View the 3D Model in Your Browser" (3-blade-uav-propeller.stl)

Software & Tools

"Fusion 360" (https://img.shields.io/badge/Fusion_360-FF6D00?style=for-the-badge&logo=autodesk&logoColor=white)

"GitHub" (https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

📌 Overview

This project focuses on the design and development of a custom propeller for a fixed-wing UAV propulsion system.

The propeller features a three-blade configuration with a nominal diameter of approximately 11.5 inches and a target pitch of approximately 5 inches.

The blade geometry incorporates variable chord dimensions and a progressive twist distribution, with the blade angle gradually decreasing from the root toward the tip. This configuration is intended to accommodate the increasing tangential velocity along the blade span.

The design also incorporates a custom hub assembly with a central shaft mounting hole and a recessed section for the propeller cover.

The project explores the relationship between blade geometry, aerodynamic considerations, structural dimensions, and 3D CAD modeling for small-scale UAV propulsion systems.

About Propeller Geometry

A propeller is a rotating aerodynamic component that converts mechanical power from a motor into thrust by accelerating air.

Several geometric parameters influence propeller characteristics:

- Diameter – The total distance across the rotating blade tips.
- Pitch – The theoretical distance a propeller advances during one complete revolution under ideal conditions.
- Chord Length – The width of the blade section measured along the chord direction.
- Blade Twist – The variation in blade angle along the radial direction.
- Blade Thickness – The thickness of the blade profile, which contributes to its structural characteristics.

The blade geometry uses a progressive twist distribution, where the blade angle decreases toward the tip to account for the increasing tangential velocity at larger radial positions.

---

📐 Specifications

Parameter| Value
Component| UAV Propeller
Blade Configuration| 3 Blades
Alternative Configuration| 2 Blades
Nominal Diameter| ~11.5 inches
Target Pitch| ~5 inches
Additional Root Chord| 20 mm
Maximum Designed Chord| 28 mm
Minimum Designed Chord| 10 mm
Blade Thickness| ~10% of Chord
Hub Outer Diameter| 25 mm
Hub Thickness| 12 mm
Shaft Mounting Hole| 6 mm
Propeller Cover Recess Diameter| 14 mm
Propeller Cover Recess Depth| ~2.5 mm
CAD Software| Autodesk Fusion 360
Manufacturing Method| FDM 3D Printing
Application| Fixed-Wing UAV

Note: Diameter and pitch represent nominal design targets. Actual dimensions and aerodynamic performance require further verification and physical testing.

---

⚙️ Design Process

The design process involves developing individual blade sections, establishing the twist distribution, constructing the central hub, and preparing the model for manufacturing.

1. Initial Blade Geometry

The initial blade geometry is established using construction lines in Autodesk Fusion 360.

Five primary sections are defined along the blade span, each with an individual chord length and angular orientation to establish the overall blade geometry.

2. Chord and Dimensioning

The blade is developed with varying chord dimensions to create a wider central region and a narrower tip section.

The nominal chord dimensions are established as follows:

- 20 mm for the additional root section.
- 22 mm for S1.
- 28 mm for S2.
- 22 mm for S3.
- 10 mm for S4.

The final blade geometry is constructed using Three Point Slot and Overall Slot features in Fusion 360.

3. Blade Twist Distribution

A progressive twist is incorporated along the blade span to accommodate the variation in tangential velocity during rotation.

The nominal blade angles are defined as follows:

- 27° for the additional root section.
- 26.8° for S1.
- 16.4° for S2.
- 11.7° for S3.
- 8.5° for S4.

The angular distribution gradually decreases toward the blade tip, following the intended aerodynamic twist configuration.

4. Blade Thickness

The blade thickness is designed at approximately 10% of the corresponding chord length.

The nominal thickness dimensions are:

- 2.0 mm for the additional root section.
- 2.2 mm for S1.
- 2.8 mm for S2.
- 2.2 mm for S3.
- 1.0 mm for S4.

This approach establishes varying blade thickness along the span while maintaining the intended section proportions.

5. Hub Construction

The central hub is designed with an outer diameter of 25 mm and an axial thickness of 12 mm.

A 6 mm central shaft opening is incorporated for motor shaft mounting.

Additionally, a recessed section with a 14 mm diameter and approximately 2.5 mm depth is designed to accommodate the propeller cover.

6. Blade Configuration

The propeller is developed in two configurations:

- Two-blade configuration with 180° angular separation.
- Three-blade configuration with 120° angular separation.

Both configurations are intended to maintain the same nominal diameter, hub dimensions, and general blade geometry.

7. CAD Refinement and Export

The final blade and hub geometries are refined in Fusion 360 and exported into STL format for 3D model visualization, mesh inspection, and subsequent FDM 3D printing.

---

Challenges & What I Learned

- Understanding propeller geometry and pitch distribution.
- Developing variable chord dimensions along the blade span.
- Applying progressive twist to individual blade sections.
- Constructing blade profiles using Three Point Slot and Overall Slot tools.
- Designing a custom hub with shaft mounting and cover recess features.
- Maintaining geometric consistency between two-blade and three-blade configurations.
- Understanding the relationship between blade geometry and rotational aerodynamics.
- Preparing complex 3D CAD models for additive manufacturing.

---

📁 Files

File| Description
"3-blade-uav-propeller.stl" (3-blade-uav-propeller.stl)| STL mesh of the three-blade propeller for 3D printing and visualization
"preview.png" (preview.png)| Main CAD model preview

<!-- Kalau file di bawah ini sudah di-upload ke folder yang sesuai, hapus tanda komentar ini biar barisnya muncul di tabel:

| [model/3-blade-uav-propeller.step](model/3-blade-uav-propeller.step) | STEP file for CAD interoperability |
| [model/3-blade-uav-propeller.f3d](model/3-blade-uav-propeller.f3d) | Original Autodesk Fusion 360 project |
| [model/2-blade-uav-propeller.stl](model/2-blade-uav-propeller.stl) | Two-blade propeller STL model |
| [images/technical-drawing.png](images/technical-drawing.png) | Technical drawing and dimensions |

-->---

🖨️ Print Settings

Manufacturing Status: Not printed yet.

The following manufacturing parameters will be documented after the first physical prototype is produced.

Setting| Value
Printer| Not finalized
Material| Not finalized
Layer Height| Not tested
Infill| Not tested
Wall Count| Not tested
Supports| Not determined
Print Time| Not available
Printed Weight| Not available

---

🚧 Status & Next Steps

- [x] Initial propeller geometry established.
- [x] Five primary blade sections developed.
- [x] Variable chord dimensions incorporated.
- [x] Progressive blade twist established.
- [x] Blade thickness distribution defined.
- [x] Custom hub geometry modeled.
- [x] Central shaft mounting hole incorporated.
- [x] Propeller cover recess incorporated.
- [x] Three-blade configuration modeled in Fusion 360.
- [x] STL model exported.
- [ ] Complete the two-blade configuration.
- [ ] Verify final blade dimensions and diameter.
- [ ] Evaluate structural strength and blade balance.
- [ ] Determine suitable 3D printing material.
- [ ] Manufacture the first physical prototype.
- [ ] Measure and document printed propeller weight.
- [ ] Conduct controlled RPM and vibration testing.
- [ ] Measure static thrust and current consumption.
- [ ] Evaluate propulsion performance with the fixed-wing UAV.

---

📚 Project Context

This project is part of an ongoing fixed-wing UAV development initiative focused on aerodynamic design, structural engineering, propulsion systems, and additive manufacturing.

The development process explores the practical application of custom propeller geometry, CAD modeling, and 3D printing in small-scale UAV propulsion development.

---

Designed and developed using Autodesk Fusion 360.

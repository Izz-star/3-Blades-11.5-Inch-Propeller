11.5 × 5 Inch UAV Propeller

A 3D CAD design of a three-blade propeller for a fixed-wing Unmanned Aerial Vehicle (UAV), developed using Autodesk Fusion 360. The design focuses on blade geometry, aerodynamic twist distribution, hub construction, and dimensional optimization for a small fixed-wing UAV propulsion system.

"11.5 Inch UAV Propeller" (preview.png)

🔍 "View the 3D Model in Your Browser" (3%20Blades%2011%2C5%20Inch%20Propeller.stl)

Software & Tools

"Fusion 360" (https://img.shields.io/badge/Fusion_360-FF6D00?style=for-the-badge&logo=autodesk&logoColor=white)

"GitHub" (https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

📌 Overview

This project focuses on the design and development of a multi-blade propeller for a fixed-wing UAV propulsion system.

The propeller is designed with a nominal diameter of approximately 11.5 inches and a target pitch of 5 inches (11.5 × 5). The blade geometry incorporates a progressive twist distribution, with the blade angle decreasing from the root toward the tip.

The design uses a three-blade configuration, with a corresponding two-blade version also included in the development plan. Both configurations are intended to maintain the same nominal diameter and aerodynamic design principles.

The model is developed in Autodesk Fusion 360, incorporating custom blade sections, variable chord dimensions, tapered geometry, and a centrally mounted hub.

About Propeller Geometry

A propeller converts rotational power from an electric motor into thrust by accelerating air through its rotating blades.

Several geometric parameters influence propeller performance:

- Diameter: The total distance across the rotating blade tips.
- Pitch: The theoretical distance a propeller advances during one complete revolution in an idealized condition.
- Chord: The width of the blade section.
- Blade Twist: The progressive change in blade angle along the radial direction.
- Blade Thickness: The structural thickness of each blade section.

The blade twist is designed to decrease toward the tip because the tangential velocity increases with radial distance from the rotational axis.

---

📐 Specifications

Parameter| Value
Component| UAV Propeller
Blade Configuration| 3 Blades
Alternative Configuration| 2 Blades
Nominal Diameter| ~11.5 inches
Target Pitch| ~5 inches
Hub Outer Diameter| 25 mm
Hub Thickness| 12 mm
Shaft Mounting Hole| 6 mm
Propeller Cover Recess Diameter| 14 mm
Propeller Cover Recess Depth| ~2.5 mm
CAD Software| Autodesk Fusion 360
Manufacturing Method| 3D Printing (Planned)
Application| Fixed-Wing UAV

Note: The 11.5 × 5 designation represents the nominal design target. Actual aerodynamic pitch and thrust performance have not yet been experimentally verified.

---

⚙️ Blade Section Specifications

The blade geometry is developed using five primary sections, starting from the additional root section and extending toward the blade tip.

Each section has an individually defined chord length and blade angle to establish the desired twist distribution.

Section| Chord| Blade Angle| Thickness
Root Additional| 20 mm| 27°| 2.0 mm
S1| 22 mm| 26.8°| 2.2 mm
S2| 28 mm| 16.4°| 2.8 mm
S3| 22 mm| 11.7°| 2.2 mm
S4| 10 mm| 8.5°| 1.0 mm

The blade thickness is approximately 10% of the corresponding chord length.

Note: These values represent the nominal section design references. Final slot geometry may produce slightly different measured dimensions.

---

🛠️ Hub Design

The central hub is designed to accommodate the motor shaft and provide a mounting structure for the propeller blades.

The hub incorporates a central shaft opening and a recessed section intended for the propeller cover.

Hub Dimensions

Parameter| Value
Outer Diameter| 25 mm
Axial Thickness| 12 mm
Central Shaft Hole| 6 mm
Cover Recess Diameter| 14 mm
Cover Recess Depth| ~2.5 mm

The recessed geometry is designed to accommodate the propeller cover while maintaining the overall hub configuration.

---

🔧 Design Process

The design process involves developing the blade geometry, establishing the twist distribution, constructing the hub, and preparing the model for 3D manufacturing.

1. Initial Blade Geometry

The initial blade geometry is established using reference construction lines in Autodesk Fusion 360.

Each blade section is assigned an individual chord length and angular orientation to define the overall blade shape.

2. Chord and Section Development

Five primary blade sections are developed with varying chord dimensions.

The section dimensions are adjusted to establish a wider central blade region and a narrower tip region.

3. Blade Twist Distribution

A progressive twist is incorporated along the blade span.

The blade angle decreases from 27° at the additional root section to 8.5° at the outermost section.

This configuration accounts for the increasing tangential velocity toward the blade tip.

4. Slot Geometry Construction

Three Point Slot and Overall Slot tools in Fusion 360 are used to develop the final blade section geometry.

These features establish the final blade profiles while maintaining the intended section orientation and dimensions.

5. Hub Construction

The central hub is modeled with a 25 mm outer diameter and 12 mm thickness.

A 6 mm central shaft hole is incorporated, together with a 14 mm diameter recessed section approximately 2.5 mm deep for the propeller cover.

6. Blade Configuration

The propeller design is developed in two configurations:

- Two-blade configuration with 180° blade separation.
- Three-blade configuration with 120° blade separation.

Both configurations are intended to maintain the same nominal diameter and hub dimensions.

7. CAD Refinement and Export

The final geometry is refined in Fusion 360 and exported into STL format for 3D visualization, mesh inspection, and subsequent manufacturing preparation.

---

🧠 Challenges & What I Learned

- Understanding propeller geometry and blade pitch distribution.
- Developing variable chord dimensions across multiple blade sections.
- Applying progressive blade twist along the radial direction.
- Constructing blade profiles using Three Point Slot and Overall Slot tools.
- Designing a compact hub with a dedicated shaft opening and cover recess.
- Maintaining geometric consistency between two-blade and three-blade configurations.
- Working with complex 3D geometry in Autodesk Fusion 360.
- Preparing and inspecting STL meshes for additive manufacturing.

---

📁 Files

File| Description
"3 Blades 11,5 Inch Propeller.stl" (3%20Blades%2011%2C5%20Inch%20Propeller.stl)| Three-blade propeller STL model
"preview.png" (preview.png)| Main CAD model preview

<!-- Uncomment the following entries after uploading the corresponding files:

| [model/3-blade-propeller.step](model/3-blade-propeller.step) | STEP file for CAD interoperability |
| [model/3-blade-propeller.f3d](model/3-blade-propeller.f3d) | Original Autodesk Fusion 360 project |
| [model/2-blade-propeller.stl](model/2-blade-propeller.stl) | Two-blade propeller STL model |
| [images/technical-drawing.png](images/technical-drawing.png) | Technical drawing and dimensions |

-->---

🖨️ Manufacturing & Testing

Manufacturing Status: Not physically tested yet.

The propeller is being prepared for physical prototyping and subsequent performance evaluation.

Parameter| Value
Manufacturing Method| FDM 3D Printing (Planned)
Material| Not finalized
Printer| Not finalized
Layer Height| Not tested
Infill| Not tested
Wall Count| Not tested
Supports| Not determined
Printed Weight| Not available
Thrust| Not measured
Operating RPM| Not measured
Current Consumption| Not measured

Because propellers operate under substantial centrifugal and aerodynamic loads, structural integrity and material suitability must be evaluated before powered testing.

---

🚧 Status & Next Steps

- [x] Initial propeller geometry established.
- [x] Five primary blade sections developed.
- [x] Variable chord dimensions incorporated.
- [x] Progressive blade twist established.
- [x] Hub geometry constructed.
- [x] Central 6 mm shaft opening incorporated.
- [x] Propeller cover recess incorporated.
- [x] Three-blade CAD model completed.
- [x] STL model exported.
- [ ] Complete the two-blade configuration.
- [ ] Verify final blade dimensions and diameter.
- [ ] Finalize suitable manufacturing material.
- [ ] Evaluate structural strength and blade balance.
- [ ] Manufacture the first physical prototype.
- [ ] Conduct controlled RPM and vibration testing.
- [ ] Measure static thrust and current consumption.
- [ ] Evaluate propeller performance with the UAV propulsion system.

---

📚 Project Context

This project is part of an ongoing fixed-wing UAV development initiative focused on aerodynamic design, structural engineering, and practical CAD-based manufacturing.

The propeller development explores the relationship between blade geometry, chord distribution, twist angle, hub construction, and propulsion performance.

The project also serves as an application of 3D CAD modeling and additive manufacturing in the development of custom UAV components.

---

Designed and developed using Autodesk Fusion 360.

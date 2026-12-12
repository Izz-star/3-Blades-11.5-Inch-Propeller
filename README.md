11.5 Inch Propeller

A 3D CAD design of a three-blade propeller for a fixed-wing aircraft, developed using Autodesk Fusion 360.

"11.5 Inch Propeller" (preview.png)

🔍 "View the 3D Model in Your Browser" (3%20Blades%2011%2C5%20Inch%20Propeller.stl)

Software & Tools

"Fusion 360" (https://img.shields.io/badge/Fusion_360-FF6D00?style=for-the-badge&logo=autodesk&logoColor=white)

"GitHub" (https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

📌 Overview

This project focuses on the design and development of a propeller for a fixed-wing aircraft.

The propeller features a three-blade configuration with a nominal diameter of approximately 11.5 inches and a target pitch of 5 inches. The blade geometry incorporates a tapered chord distribution, varying twist angles, and gradually changing thickness along the blade radius.

The design incorporates a central hub with a shaft mounting hole and a recessed section for the mounting cover, while aiming to balance geometric considerations, structural requirements, and compatibility with FDM 3D printing.

The propeller geometry is developed using multiple blade sections, starting from the additional root section and extending toward the blade tip.

About the Propeller Geometry

A propeller blade is designed with several geometric parameters that influence its aerodynamic characteristics:

- Chord Length – The width of the blade measured from the leading edge to the trailing edge.
- Blade Angle – The angular orientation of each blade section relative to the plane of rotation.
- Twist Distribution – The gradual change in blade angle from root to tip.
- Blade Thickness – The thickness of the blade profile, adjusted along its radial length.

The propeller uses a gradually decreasing blade angle toward the tip to accommodate the increasing tangential velocity at larger radii.

For a nominal diameter of approximately 11.5 inches:

- Nominal diameter: approximately 292.1 mm.
- Nominal radius: approximately 146.05 mm.
- Target pitch: approximately 5 inches or 127 mm.
- Blade configuration: three blades positioned 120° apart.

---

📐 Specifications

Parameter| Value
Component| Propeller
Blade Configuration| 3 Blades
Alternative Configuration| 2 Blades
Nominal Diameter| ~11.5 inches
Target Pitch| ~5 inches
Root Chord| 20 mm
Maximum Chord| 28 mm
Minimum Chord| 10 mm
Blade Thickness| Varies along blade sections
Hub Outer Diameter| 25 mm
Hub Thickness| 12 mm
Shaft Hole Diameter| 6 mm
Cover Recess Diameter| 14 mm
Cover Recess Depth| ~2.5 mm
CAD Software| Autodesk Fusion 360
Material| Not determined
Manufacturing Method| FDM 3D Printing
Application| Fixed-Wing Aircraft

Blade Section Geometry

Blade Section| Chord Length| Blade Angle| Thickness
Additional Root| 20 mm| 27°| 2.0 mm
S1| 22 mm| 26.8°| 2.2 mm
S2| 28 mm| 16.4°| 2.8 mm
S3| 22 mm| 11.7°| 2.2 mm
S4| 10 mm| 8.5°| 1.0 mm

Note: The blade section values represent the intended geometric design parameters. The target pitch is not yet experimentally verified.

---

⚙️ Design Process

The design process involves developing the blade geometry, establishing the chord and twist distribution, constructing the hub structure, and preparing the model for manufacturing.

1. Initial Blade Geometry

The initial blade geometry is developed by defining several sections along the blade radius. Each section establishes the chord length, blade angle, and thickness required to form the overall propeller profile.

2. Chord Distribution

The blade geometry uses a varying chord distribution along its radial length, with a maximum chord of approximately 28 mm and a minimum chord of approximately 10 mm.

The chord gradually changes from the additional root section toward the blade tip, creating a tapered blade profile.

3. Blade Twist and Thickness

The blade angle gradually decreases from the root toward the tip, following the intended twist distribution:

- 27° for the additional root section.
- 26.8° for section S1.
- 16.4° for section S2.
- 11.7° for section S3.
- 8.5° for section S4.

The blade thickness also varies according to the chord distribution, ranging from approximately 1.0 mm to 2.8 mm across the defined sections.

This approach is intended to maintain the required blade geometry while accounting for the changing rotational conditions along the blade radius.

4. Hub Construction

A central hub is incorporated into the propeller design to accommodate the motor shaft and mounting components.

The hub includes a 6 mm shaft hole, an outer diameter of 25 mm, and an axial thickness of 12 mm.

A recessed section with a diameter of approximately 14 mm and a depth of 2.5 mm is also incorporated for the mounting cover.

5. Blade Configuration

The propeller design considers two different blade configurations:

- 2-blade configuration with blades positioned 180° apart.
- 3-blade configuration with blades positioned 120° apart.

Both configurations are intended to maintain the same nominal propeller diameter.

6. CAD Refinement and Export

The complete propeller geometry is refined in Autodesk Fusion 360, including the blade transitions, hub dimensions, and mounting features.

The final model is exported into STL format for subsequent slicing and FDM 3D printing.

Challenges & What I Learned

- Understanding the geometric principles of propeller blade design.
- Developing blade geometry using multiple radial sections.
- Establishing chord distribution and blade twist along the radial length.
- Maintaining consistent transitions between individual blade sections.
- Designing the central hub and shaft mounting features.
- Balancing geometric requirements and structural considerations.
- Preparing 3D CAD models for additive manufacturing.

---

📁 Files

File| Description
"3 Blades 11,5 Inch Propeller.stl" (3%20Blades%2011%2C5%20Inch%20Propeller.stl)| STL mesh of the three-blade propeller for 3D printing and visualization
"preview.png" (preview.png)| Main CAD model preview

<!-- Kalau file di bawah ini udah di-upload ke folder yang sesuai, hapus tanda komentar ini biar barisnya muncul di tabel:
| [model/propeller.step](model/propeller.step) | STEP file for CAD interoperability |
| [model/propeller.f3d](model/propeller.f3d) | Original Autodesk Fusion 360 project |
| [images/technical-drawing.png](images/technical-drawing.png) | Technical drawing and dimensions |
-->---

🖨️ Print Settings

Manufacturing Status: Not printed yet.

The following manufacturing parameters will be documented after the first physical prototype is produced.

Setting| Value
Printer| Not determined
Material| Not determined
Layer Height| Not tested
Infill| Not tested
Wall Count| Not tested
Supports| Not determined
Print Time| Not available
Printed Weight| Not available

---

🚧 Status & Next Steps

- [x] Initial propeller blade geometry established.
- [x] Blade chord distribution defined.
- [x] Blade twist angles established.
- [x] Blade thickness distribution defined.
- [x] Hub geometry and shaft mounting hole incorporated.
- [x] Three-blade configuration modeled.
- [x] STL model exported.
- [ ] Finalize alternative two-blade configuration.
- [ ] Evaluate structural strength and weight.
- [ ] Manufacture the first physical prototype.
- [ ] Measure and document printed propeller weight.
- [ ] Verify shaft fit and mounting alignment.
- [ ] Conduct rotational and thrust testing.
- [ ] Evaluate propeller performance on a fixed-wing aircraft.

---

📚 Project Context

This project is part of an ongoing fixed-wing development initiative focused on aerodynamic design, mechanical engineering, and additive manufacturing.

The development process explores the practical integration of propeller geometry, CAD modeling, and 3D printing in fixed-wing aircraft design.

---

Designed and developed using Autodesk Fusion 360.

<div align="center">

<h1>45° Commercial Leg Press — CAD &amp; ANSYS FEA</h1>

<p>
  Structural, fatigue, transient motion, and free-fall impact verification of a 45° commercial Leg Press machine
  designed in <strong>SOLIDWORKS</strong> and analyzed in <strong>ANSYS Workbench</strong>, referencing
  <strong>TS EN ISO 20957-1/2 (Class S)</strong>.
</p>

<p>
  <img src="https://img.shields.io/badge/SOLIDWORKS-E2231A?style=for-the-badge&amp;logo=solidworks&amp;logoColor=white" alt="SOLIDWORKS" />
  <img src="https://img.shields.io/badge/ANSYS_Workbench-FFB71B?style=for-the-badge&amp;logo=ansys&amp;logoColor=black" alt="ANSYS Workbench" />
  <img src="https://img.shields.io/badge/TS_EN_ISO_20957-Class_S-1F6FEB?style=for-the-badge" alt="TS EN ISO 20957 Class S" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY_4.0-555555?style=for-the-badge&amp;logo=creativecommons&amp;logoColor=white" alt="License: CC BY 4.0" /></a>
</p>

<p>
  <a href="docs/Leg_Press_CAE_Summary.pdf"><img src="https://img.shields.io/badge/Summary-7_pp._Slides-0B2142?style=flat-square" alt="Summary Slides" /></a>
  <a href="docs/Leg_Press_Structural_Analysis_Report_EN.pdf"><img src="https://img.shields.io/badge/Report-69_pp._PDF-B31B1B?style=flat-square" alt="Full Technical Report" /></a>
  <a href="https://grabcad.com/library/45-commercial-leg-press-1"><img src="https://img.shields.io/badge/GrabCAD-3D_STEP_Model-DA291C?style=flat-square" alt="GrabCAD Model" /></a>
  <a href="https://vimeo.com/1258133063"><img src="https://img.shields.io/badge/Vimeo-Stroke_Motion_FEA-1AB7EA?style=flat-square&amp;logo=vimeo&amp;logoColor=white" alt="Stroke Motion Animation" /></a>
  <a href="https://vimeo.com/1258131557"><img src="https://img.shields.io/badge/Vimeo-Impact_FEA-1AB7EA?style=flat-square&amp;logo=vimeo&amp;logoColor=white" alt="Impact Analysis Animation" /></a>
</p>

</div>

---

## Overview

This repository documents the full CAD/CAE workflow for a commercial-grade 45° Leg Press machine developed as a senior mechanical engineering team project. It combines the complete 3D assembly design, static and fatigue verification under extreme gym loading, dynamic stroke kinematics, and accidental free-fall impact scenarios.

- **Quick Summary (7 pp., Slides):** [docs/Leg_Press_CAE_Summary.pdf](docs/Leg_Press_CAE_Summary.pdf)
- **Full Technical Report (69 pp., EN):** [docs/Leg_Press_Structural_Analysis_Report_EN.pdf](docs/Leg_Press_Structural_Analysis_Report_EN.pdf)
- **3D CAD Assembly (STEP & Renders):** [GrabCAD — 45° Commercial Leg Press](https://grabcad.com/library/45-commercial-leg-press-1)
- **FEA Animations (Vimeo):** [Transient Stroke Motion](https://vimeo.com/1258133063) · [Transient Impact Analysis](https://vimeo.com/1258131557)

## Design Basis & Materials

- **Target Loads:** 360 kg carriage (18 × 20 kg plates) + 240 kg weight storage (12 × 20 kg plates), 150 kg maximum athlete weight, 1.5× static overload factor, and 10⁶-cycle fatigue life target (exceeding the 100,000-cycle standard requirement).
- **Structural Materials:**
  - **S235JR structural steel:** main frame, carriage, and footplate
  - **C45 quenched & tempered steel:** 30 mm guide shafts and safety locking pins
  - **PUR elastomer:** lower impact bumpers
  - **POM acetal:** guide bushings (specified for manufacturing)

## Summary of Results

| Scenario | Max. Stress (MPa) | Max. Deformation (mm) | Min. FoS | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Static – Case 1 (Locked Waiting) | 73.64 (Carriage frame) | 1.51 (Upper horn) | 3.20 | Elastic region |
| Static – Case 2 (Active Pushing) | 109.33 (Carriage frame) | 4.05 (Footplate) | 2.15 | Elastic region |
| Fatigue (Case 2) | — (Nominal service load) | — | 1.91 | Life: 10⁶ cycles |
| Stroke Motion (0–4 s) | 68.45 (Shaft) / 64.33 (Carriage) | 0.71 (Guide shaft) | 3.65 (Carriage) / 5.41 (Shaft) | L/1553 &lt; L/1000 |
| Lower Shaft Housing Impact (710 mm) | 1288.9 (Housing) / 2054.8 (Carriage) | 53.4 (Footplate) / 6.03 (Sleeve) | — | Accident / no stopper; PUR stopper mandatory |
| Safety Locking Pin Impact (584 mm) | 1796.6 (Locking pin root) | 48.0 (Footplate) / 8.47 (Shaft) | — | Local yielding; reinforcement recommended |

## Key Engineering Highlights

- **Singularity Verification:** Mesh refinement isolated sharp-corner contact peaks at the safety locking pin as numerical singularities before evaluating true structural stresses on the carriage frame.
- **Dynamic Validation:** A 5th-degree polynomial stroke profile (0–4 s, 700 mm net stroke) confirmed symmetric load sharing across both cylindrical joints, and the lower shaft housing metal-to-metal impact peak force aligned with analytical impulse–momentum estimates.
- **Recommended Production Upgrades:** Keep optimized PUR lower bumpers as serviceable wear parts, add a root gusset/fillet and evaluate 42CrMo4 alloy steel for the locking pins, and offer a removable angled wedge on the footplate for ankle ergonomics.

## Gallery

### CAD Assembly & Safety Mechanism
![CAD Assembly Overview](media/01_cad_assembly.png)
*General 3D CAD assembly overview of the 45° commercial Leg Press (SOLIDWORKS).*

![Safety Locking Mechanism](media/02_safety_mechanism.png)
*Detail view of the safety locking mechanism, handle, and guide bushing.*

### Mesh Model
![Global FEA Mesh Overview](media/03_mesh_overview.png)
*Global ANSYS Workbench finite element mesh across the frame, carriage, and guide shafts.*

### Static Structural — Case 1 & Case 2
![Static Case 1 Equivalent Stress](media/04_static_case1_stress.png)
*Case 1 (Locked Waiting): True structural equivalent stress on the carriage frame — 73.64 MPa max (probes: 67.4–67.6 MPa).*

![Static Case 2 Total Deformation](media/05_static_case2_deformation.png)
*Case 2 (Active Pushing): Total deformation — 4.05 mm max at the footplate edge.*

![Static Case 2 Equivalent Stress](media/06_static_case2_stress.png)
*Case 2 (Active Pushing): True structural equivalent stress on the carriage frame — 109.33 MPa max.*

### Fatigue Analysis (10⁶ Cycles)
![Fatigue Factor of Safety](media/07_fatigue_fos.png)
*Fatigue safety factor distribution — minimum 1.91 (upper contour limit capped at 15).*

### Transient Stroke Motion (0–4 s)
![Transient Stroke Dynamic Stress](media/08_stroke_stress.png)
*Dynamic equivalent stress at t = 1.24 s — 68.45 MPa max on the guide shaft and 64.33 MPa on the carriage frame.*

### Transient Free-Fall Impact (No Stopper)
![Impact Total Deformation](media/09_impact_deformation.png)
*Total deformation during free-fall impact at t = 0.012 s — 47.49 mm max.*

![Impact Equivalent Stress](media/10_impact_carriage_stress.png)
*Carriage equivalent stress during impact at t = 0.00895 s — 2054.8 MPa max (confirming the need for a PUR stopper).*

## FEA Animations

| Simulation | Stream | Raw File |
| :--- | :--- | :--- |
| Transient Stroke Motion (0–4 s) | [Watch on Vimeo](https://vimeo.com/1258133063) | [Stroke Video.wmv](media/Stroke%20Video.wmv) |
| Transient Free-Fall Impact | [Watch on Vimeo](https://vimeo.com/1258131557) | [Impact Video.wmv](media/Impact%20Video.wmv) |


## Repository Structure

```text
leg-press-analysis/
├── docs/
│   ├── Leg_Press_CAE_Summary.pdf
│   └── Leg_Press_Structural_Analysis_Report_EN.pdf
├── media/
│   ├── 01_cad_assembly.png
│   ├── 02_safety_mechanism.png
│   ├── 03_mesh_overview.png
│   ├── 04_static_case1_stress.png
│   ├── 05_static_case2_deformation.png
│   ├── 06_static_case2_stress.png
│   ├── 07_fatigue_fos.png
│   ├── 08_stroke_stress.png
│   ├── 09_impact_deformation.png
│   ├── 10_impact_carriage_stress.png
│   ├── Impact Video.wmv
│   ├── Photo 1.PNG
│   ├── Photo 2.PNG
│   ├── Photo 3.PNG
│   └── Stroke Video.wmv
├── LICENSE
└── README.md
```

## Team, Attribution & License

- **Course:** MAK 4280 — Computer Aided Engineering with Industrial Applications, Dokuz Eylül University (Department of Mechanical Engineering, İzmir, 2026)
- **Instructor:** Prof. Dr. Okan Özdemir
- **Authors:** Harun Ülgen, Atakan Zavrak, Eren Öztürk, Eren Karadavut, Tunay Nergis
- **License:** Distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license — see [LICENSE](LICENSE) for full terms.

> **Disclaimer:** This repository presents a numerical CAD/CAE study for portfolio and educational purposes only. It does not replace physical prototype testing, weld inspection, or regulatory certification.

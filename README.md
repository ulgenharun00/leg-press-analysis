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
  <a href="docs/Leg_Press_Structural_Analysis_Report_EN.pdf"><img src="https://img.shields.io/badge/Report-69_pp._PDF-B31B1B?style=flat-square" alt="Full Technical Report" /></a>
  <a href="https://grabcad.com/library/45-commercial-leg-press-1"><img src="https://img.shields.io/badge/GrabCAD-3D_STEP_Model-DA291C?style=flat-square" alt="GrabCAD Model" /></a>
  <a href="https://vimeo.com/1258133063"><img src="https://img.shields.io/badge/Vimeo-Stroke_Motion_FEA-1AB7EA?style=flat-square&amp;logo=vimeo&amp;logoColor=white" alt="Stroke Motion Animation" /></a>
  <a href="https://vimeo.com/1258131557"><img src="https://img.shields.io/badge/Vimeo-Impact_FEA-1AB7EA?style=flat-square&amp;logo=vimeo&amp;logoColor=white" alt="Impact Analysis Animation" /></a>
</p>

</div>

---

## Overview

This repository documents the full CAD/CAE workflow for a commercial-grade 45° Leg Press machine developed as a senior mechanical engineering team project. It combines the complete 3D assembly design, static and fatigue verification under extreme gym loading, dynamic stroke kinematics, and accidental free-fall impact scenarios.

- **Full Technical Report (69 pp., EN):** [docs/Leg_Press_Structural_Analysis_Report_EN.pdf](docs/Leg_Press_Structural_Analysis_Report_EN.pdf)
- **3D CAD Assembly (STEP &amp; Renders):** [GrabCAD — 45° Commercial Leg Press](https://grabcad.com/library/45-commercial-leg-press-1)
- **FEA Animations (Vimeo):** [Transient Stroke Motion](https://vimeo.com/1258133063) · [Transient Impact Analysis](https://vimeo.com/1258131557)

## Design Basis & Materials

- **Target Loads:** 360 kg carriage (18 × 20 kg plates) + 240 kg weight storage (12 × 20 kg plates), 150 kg maximum athlete weight, 1.5× static overload factor, and 10⁶-cycle fatigue life target (exceeding the 100,000-cycle standard requirement).
- **Structural Materials:**
  - **S235JR structural steel:** main frame, carriage, and footplate
  - **C45 quenched &amp; tempered steel:** 30 mm guide shafts and safety locking pins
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
- **Recommended Production Upgrades:** Keep optimized PUR lower bumpers as

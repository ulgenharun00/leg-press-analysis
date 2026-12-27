# 45° Commercial Leg Press — CAD & ANSYS FEA

Structural, fatigue, transient motion, and free-fall impact verification of a 45° commercial Leg Press machine designed in **SOLIDWORKS** and analyzed in **ANSYS Workbench**, referencing **TS EN ISO 20957-1/2 (Class S)**.

- **Full Technical Report (69 pp., EN):** [docs/Leg_Press_Structural_Analysis_Report_EN.pdf](docs/Leg_Press_Structural_Analysis_Report_EN.pdf)
- **3D CAD Assembly (STEP & renders):** [GrabCAD — 45° Commercial Leg Press](GRABCAD_LINKINI_YAPISTIR)
- **FEA Animations (Browser Playback):** [Transient Stroke Motion (Vimeo)](https://vimeo.com/1258133063) · [Transient Impact (Vimeo)](IMPACT_VIMEO_LINKINI_YAPISTIR)

## Design Basis & Materials
- **Target Loads:** 360 kg carriage (18 × 20 kg plates) + 240 kg storage (12 × 20 kg plates), 150 kg max. athlete weight, 1.5× static overload factor, and 10⁶ cycle fatigue target (exceeding the 100,000-cycle standard requirement).
- **Materials:** S235JR structural steel (frame, carriage, footplate), C45 quenched & tempered steel (30 mm guide shafts & locking pins), PUR elastomer impact bumpers, and POM acetal bushings (specified for manufacturing).

## Summary of Results
| Scenario | Max. Stress (MPa) | Max. Deformation (mm) | Min. FoS | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Static – Case 1 (Locked Waiting) | 73.64 (Carriage frame) | 1.51 (Upper horn) | 3.20 | Elastic region |
| Static – Case 2 (Active Pushing) | 109.33 (Carriage frame) | 4.05 (Footplate) | 2.15 | Elastic region |
| Fatigue (Case 2) | — (Nominal service load) | — | 1.91 | Life: 10⁶ cycles |
| Stroke Motion (0–4 s) | 68.45 (Shaft) / 64.33 (Carriage) | 0.71 (Guide shaft) | 3.65 (Carriage) / 5.41 (Shaft) | L/1553 < L/1000 |
| Lower Shaft Housing Impact (710 mm) | 1288.9 (Housing) / 2054.8 (Carriage) | 53.4 (Footplate) / 6.03 (Sleeve) | — | Accident / no stopper; PUR stopper mandatory |
| Safety Locking Pin Impact (584 mm) | 1796.6 (Locking pin root) | 48.0 (Footplate) / 8.47 (Shaft) | — | Local yielding; reinforcement recommended |

## Key Engineering Highlights
- **Singularity Verification:** Mesh-refinement check isolated sharp-corner contact peaks at the locking pin as numerical singularities before reading true structural stresses on the carriage frame.
- **Dynamic Validation:** 5th-degree polynomial stroke profile (0–4 s) confirmed symmetric load sharing across both cylindrical joints, and metal-to-metal impact peak forces matched analytical impulse–momentum estimates.
- **Recommended Production Upgrades:** Retain optimized PUR lower bumpers as serviceable wear parts, add a root gusset/fillet and consider 42CrMo4 steel for the locking pins, and offer a removable angled wedge on the footplate for ankle ergonomics.

## Gallery

### CAD Assembly Overview
![CAD Assembly Overview](media/Photo%201.PNG)

### Detail Views
![CAD Detail View 2](media/Photo%202.PNG)

![CAD Detail View 3](media/Photo%203.PNG)

## Transient Analysis Videos
GitHub does not render `.wmv` files inline. Watch them directly on Vimeo above, or download the raw simulation captures below:
- **Stroke Motion (0–4 s):** [media/Stroke Video.wmv](media/Stroke%20Video.wmv)
- **Free-Fall Impact:** [media/Impact Video.wmv](media/Impact%20Video.wmv)

## Team & License
- **Course:** MAK 4280 — Computer Aided Engineering with Industrial Applications, Dokuz Eylül University (Department of Mechanical Engineering, İzmir, 2026)
- **Instructor:** Prof. Dr. Okan Özdemir
- **Authors:** Harun Ülgen, Atakan Zavrak, Eren Öztürk, Eren Karadavut, Tunay Nergis
- **License:** Licensed under **CC BY 4.0** ([LICENSE](LICENSE)). This repository presents a numerical CAD/CAE study only and does not replace physical prototype testing or regulatory certification.

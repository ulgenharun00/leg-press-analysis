# 45° Commercial Leg Press — CAD & ANSYS FEA

Structural, fatigue, transient motion, and free-fall impact verification of a 45° commercial Leg Press machine designed in **SOLIDWORKS** and analyzed in **ANSYS Workbench**, referencing **TS EN ISO 20957-1/2 (Class S)**.

- **Full Report (69 pp., EN):** [docs/Leg_Press_Structural_Analysis_Report_EN.pdf](docs/Leg_Press_Structural_Analysis_Report_EN.pdf)
- **3D CAD Assembly (STEP & renders):** GrabCAD — *45° Commercial Leg Press* (link in **About → Website**)
- **FEA Animations:** Vimeo — Transient Stroke Motion (`https://vimeo.com/1258133063`) & Impact analysis

## Design Basis & Materials
- **Target Loads:** 360 kg carriage (18 × 20 kg) + 240 kg storage (12 × 20 kg), 150 kg user, 1.5× static overload factor, 10⁶ cycle fatigue target.
- **Materials:** S235JR structural steel (frame, carriage, footplate), C45 quenched & tempered steel (guide shafts, locking pins), PUR impact bumpers.

## Summary of Results (Table 4.3)
| Scenario | Max. Stress (MPa) | Max. Deformation (mm) | Min. FoS | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Static – Case 1 (Locked) | 73.64 | 1.51 | 3.20 | Elastic region |
| Static – Case 2 (Pushing) | 109.33 | 4.05 | 2.15 | Elastic region |
| Fatigue (Case 2) | — | — | 1.91 | 10⁶ cycles |
| Stroke Motion (0–4 s) | 68.45 / 64.33 | 0.71 | 3.65 / 5.41 | L/1553 < L/1000 |
| Lower Housing Impact (710 mm) | 1288.9 / 2054.8 | 53.4 / 6.03 | — | PUR stopper mandatory |
| Locking Pin Impact (584 mm) | 1796.6 | 48.0 / 8.47 | — | Local yielding; gusset/42CrMo4 advised |

## Key Visuals
![CAD Assembly](images/cad_assembly.png)
![Static Case 2 Stress](images/static_case2_stress.png)
![Fatigue Factor of Safety](images/fatigue_fos.png)

## Team & License
Team project (Dokuz Eylül University, MAK 4280): Harun Ülgen, Atakan Zavrak, Eren Öztürk, Eren Karadavut, Tunay Nergis. Licensed under **CC BY 4.0** (`LICENSE`). Numerical FEA study only; does not replace physical prototype testing or certification.

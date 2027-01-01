# Design and Stress Analysis of a Wastebin for the NAF Base

Group project for **CAD/CAM** (Department of Mechatronics Engineering, Air Force Institute of Technology, Kaduna) [add course code].

A 17-litre HDPE wastebin was designed in SolidWorks and analysed in SimScale to find its stress response and load-bearing capacity. The analysis covers three load cases and is checked against hand calculations based on classical plate theory.

![Orthographic views of the wastebin](drawings/Wastebin_Orthographic_Views.png)

## Contents

- [Design summary](#design-summary)
- [Analysis method](#analysis-method)
- [Results](#results)
- [Repository structure](#repository-structure)
- [How to open and reproduce](#how-to-open-and-reproduce)
- [Status and future work](#status-and-future-work)
- [Group members](#group-members)

## Design summary

| Item | Value |
|---|---|
| Application | General waste container for the NAF base |
| Material | HDPE |
| Body outer size at rim | about 300 mm × 240 mm |
| Body height (including base pad) | about 318 mm |
| Wall and base thickness | 2 mm |
| Wall draft | about 3° |
| Internal capacity | about 17 L |
| Design load | 10 kg of waste |
| Estimated mass (HDPE, 950 kg/m³) | about 1.0 kg (body, lid and lid component) |

The assembly has three solid components: the body, a lid, and a lid component. Main features are tapered walls for moulding, a rim lip, a raised base pad, and rounded corners.

**HDPE properties used:** Young's modulus 800 MPa, Poisson's ratio 0.42, density 950 kg/m³, yield strength 22 MPa, tensile strength 28 MPa.

## Analysis method

- **Software:** SolidWorks (CAD) and SimScale (linear static FEA, solved with Code_Aster).
- **Model:** the body only, exported as a STEP file. The lid and lid component were left out.
- **Mesh:** 131,063 second-order tetrahedral elements, 262,097 nodes, with every quality metric inside its acceptable range.
- **Solver:** converged in all cases (residual about 3 × 10⁻⁷).
- **Hand calculations:** plate bending of the base, plate bending of the side wall under content pressure, and wall buckling under a rim load.

### Load cases

| Case | Fixed support | Load |
|---|---|---|
| A: bin resting on the floor | Underside of the base | 1,990 Pa on the inside floor (10 kg) |
| B: pressure on the walls | Underside of the base | 1,730 Pa on the inside walls |
| C: bin lifted by the rim | Rim lip | 1,990 Pa on the inside floor (10 kg) |

Gravity (9.81 m/s²) acts in every case.

## Results

| Case | Max von Mises stress | Max displacement | Factor of safety (22 MPa yield) |
|---|---|---|---|
| A: bin on floor | 0.067 MPa | 0.019 mm | about 326 |
| B: wall pressure | 10.0 MPa | 29.8 mm | about 2.2 |
| C: lifted by rim | 2.03 MPa | 1.87 mm | about 10.8 |

**Main findings**

- Resting on the floor, the bin is very lightly stressed.
- Content pressure on the large flat side walls is the critical case. The walls bulge by about 30 mm in the linear analysis, so the unribbed 2 mm walls are the weakest feature.
- The FEA wall stress (10.0 MPa) agrees with the hand calculation (11.4 MPa) to within about 12%.
- The design carries its 10 kg design load with a factor of safety of about 2.2 on the walls. A working limit of 10 kg is recommended for the present design.

<!-- Add result images here once they are uploaded, for example:
![Case B von Mises stress](simulation/screenshots/caseB_vonMises.png)
![Case B displacement](simulation/screenshots/caseB_displacement.png)
-->

SimScale project: [add the public project link here]

## Repository structure

```
wastebin-naf-base/
├── README.md
├── cad/            SolidWorks files (.SLDPRT, .SLDASM) and STEP exports
├── drawings/       Orthographic views (PNG and PDF)
├── simulation/     Screenshots, solver logs and notes for Cases A, B and C
├── report/         Full project report (Word)
└── .gitignore
```

## How to open and reproduce

1. **CAD:** open `cad/` in SolidWorks, or import the `.STEP` files into any CAD package.
2. **Simulation:** upload the body STEP file to a new [SimScale](https://www.simscale.com) project and create a **Static** structural simulation.
3. **Material:** add a custom material with density 950 kg/m³, Young's modulus 8 × 10⁸ Pa and Poisson's ratio 0.42.
4. **Boundary conditions:** set up each case as in the table above. Gravity is set under *Model*, and the fixed support and pressure under *Boundary conditions*.
5. **Mesh and run:** use the standard tetrahedral mesher with second-order elements (fineness 7.7), then start the run and read the von Mises stress and displacement.

## Status and future work

- [x] CAD model of the body, lid and lid component
- [x] Hand calculations
- [x] FEA of Cases A, B and C
- [x] Project report
- [ ] Mesh convergence check (refine and compare against the first mesh)
- [ ] Ribbed design (vertical wall ribs) and re-analysis of Case B
- [ ] Larger fillets at the base-to-wall corner and the base pad edge
- [ ] Lid fit: an interference check found about 9 cm³ of overlap between the lid and the body rim
- [ ] Large-deformation (nonlinear) analysis, creep and impact checks

## Group members

| Name | Matric number |
|---|---|
| [add name] | U23MTE1047 |
| [add name] | U23MTE1048 |
| [add name] | U23MTE1049 |
| [add name] | U23MTE1050 |
| [add name] | U23MTE1051 |
| [add name] | U23MTE1052 |
| [add name] | U23MTE1053 |
| [add name] | U23MTE1055 |
| [add name] | U23MTE1056 |
| [add name] | U20MTE1068 |
| [add name] | U22MTE1004 |

Course lecturer: [add name]

## Licence

This is coursework. [Choose a licence, or state that all rights are reserved.]

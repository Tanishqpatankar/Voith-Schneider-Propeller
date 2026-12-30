# Voith-Schneider Propeller (VSP) — SolidWorks CAD Project

![SolidWorks](https://img.shields.io/badge/CAD-SolidWorks-red?style=flat-square)
![Course](https://img.shields.io/badge/Course-ME202%20CAD%20Project-blue?style=flat-square)
![Institution](https://img.shields.io/badge/IIT%20Ropar-2025MEB1605-informational?style=flat-square)
![Files](https://img.shields.io/badge/Download-Complete%20CAD%20ZIP%20(15.38%20MB)-brightgreen?style=flat-square)

A complete **3D CAD model, mechanical assembly, engineering drawings, animations, and documentation** of a **5-blade Voith-Schneider Propeller (VSP)** designed in **SolidWorks** as part of the **ME202 CAD Project** at **IIT Ropar**.

> **Download Everything in One Click:**
> **[Download Complete SolidWorks Assembly & Parts (.zip)](./downloads/Voith-Schneider-Propeller-CAD.zip)** *(15.38 MB — includes `Assembly.SLDASM`, all 44 `.SLDPRT` files, `sketch of assembly.SLDDRW`, and PDF documentation)*

---

## Preview

| Isometric View | Front / Side View |
| :---: | :---: |
| ![Voith-Schneider Propeller Isometric View](./assets/images/vsp-isometric-view.png) | ![Voith-Schneider Propeller Front View](./assets/images/vsp-front-view.png) |

| Bottom View (5 Hydrofoil Blades & Pitch Linkage) |
| :---: |
| ![Voith-Schneider Propeller Bottom View](./assets/images/vsp-bottom-view.png) |

---

## Project Overview

- **Project:** Voith-Schneider Propeller (VSP) — Cycloidal Marine Propulsion System
- **Author:** Tanishq Patankar
- **Entry No.:** `2025MEB1605`
- **Group / Section:** Group 12, Section C
- **Course:** ME202 CAD Project, IIT Ropar
- **Units:** Millimeters (`mm`)

### Objective

Design and model a working **cycloidal propeller** inspired by the Voith-Schneider Propeller in SolidWorks, accurately representing the internal kinematics required to generate **360° omnidirectional thrust** for marine vessels without requiring a separate rudder.

### Working Principle

1. A **cylindrical main housing** encloses the internal transmission and pitch-control linkages, while a **central rotating rotor plate** carries **five vertical hydrofoil blades** extending downward into the water.
2. During operation, the lower rotor plate rotates at a constant speed, carrying all five blades along a circular path.
3. Each blade pivots about its own vertical axis (**blade trunnion**) via a **tiller arm** linked to the **eccentric steering ring**.
4. Shifting the central control ring off-center varies each blade's **angle of attack (pitch)** cyclically over every revolution. This cyclic pitch variation directs water in a chosen vector, generating thrust. Changing the direction of the offset immediately redirects thrust across a full **360°**.

### Internal Mechanics

- **Power Transmission:** A horizontal **drive input shaft** drives a **DIN straight bevel pinion** meshed with a **bevel gear**, transferring torque 90° to the vertical **power transmission shaft** and rotor assembly.
- **Steering & Pitch Actuation:** Two orthogonal control arms (`Control arm` and `y axis arm`) link through the slotted **actuator housing** to shift the **eccentric center pin** and steering ring laterally:
  - **Centered ring:** Neutral pitch (zero net thrust).
  - **Offset ring:** Cyclic blade oscillation producing directional thrust proportional to offset magnitude.
- **Bearings:** Deep groove ball bearings (`KS B 2023 S60 - 6005-D-C` and `KS B 2023 S68 - 6805-D`) support smooth concentric rotation of the rotor and shaft assemblies.

### Key Overall Dimensions *(from Drawing No. 1)*

| Dimension | Value |
| :--- | :--- |
| Outer Casing Flange Diameter | `110.00 mm` |
| Upper Housing Diameters | `63.00 mm` / `57.00 mm` |
| Overall Assembly Height | `138.83 mm` |
| Actuator Housing Height | `29.00 mm` |
| Main Casing / Rotor Height | `56.00 mm` |
| Hydrofoil Blade Span (Drawing No. 3) | `52.00 mm` (exposed: `52.25 mm`) |
| Number of Blades | `5` |

---

## Download & How to Open in SolidWorks

### Option 1: One-Click ZIP Download (Recommended)

1. Download **[Voith-Schneider-Propeller-CAD.zip](./downloads/Voith-Schneider-Propeller-CAD.zip)** *(on GitHub, click the link and then click **Download raw file**, or download from the Releases tab if published)*.
2. Extract the archive to a local folder on your computer.
3. Open **`Voith-Schneider-Propeller-CAD/Assembly.SLDASM`** in SolidWorks.
   - All 44 `.SLDPRT` files and `sketch of assembly.SLDDRW` sit in the same folder so SolidWorks resolves component references automatically.

### Option 2: Clone with Git

```bash
git clone https://github.com/<your-username>/Voith-Schneider-Propeller.git
cd Voith-Schneider-Propeller/cad
```

Open `Assembly.SLDASM` in SolidWorks.

> **Important Note on Filenames:** Individual `.SLDPRT` files inside `cad/` intentionally retain their original filenames (including spacing and original spelling) so that all internal SolidWorks mates and references inside `Assembly.SLDASM` and `sketch of assembly.SLDDRW` remain intact without missing-reference errors.

---

## Animations & Demo Videos

| Video | Description |
| :--- | :--- |
| [full-assembly-animation.mp4](./videos/full-assembly-animation.mp4) | Full assembly view with translucent outer casing showing internal rotation |
| [bottom-pitch-mechanism-demo.mp4](./videos/bottom-pitch-mechanism-demo.mp4) | Bottom view demonstrating cyclic pitch variation across all 5 hydrofoil blades |
| [bevel-gear-drive-animation.mp4](./videos/bevel-gear-drive-animation.mp4) | Open-housing top-isometric view showing the bevel gear and pinion drive mechanism |

*(Tip: Once pushed to GitHub, you can also drag-and-drop these `.mp4` files directly into the README editor on GitHub to embed inline video players.)*

---

## Documentation & Engineering Drawings

- **[Assembly & Part Engineering Drawings (PDF)](./docs/Drawing-of-Assembly.pdf)** — 6-sheet SolidWorks drawing package (all dimensions in mm):
  - **Sheet 1 (Drawing No. 1):** Complete Assembly (Front, Top, Side, Isometric views + full BOM table)
  - **Sheet 2 (Drawing No. 2):** Drive Input Shaft Cover (`2:1`)
  - **Sheet 3 (Drawing No. 3):** Hydrofoil Blade (`2:1`)
  - **Sheet 4 (Drawing No. 4):** Outer Casing (`1:1`)
  - **Sheet 5 (Drawing No. 5):** Tiller Arm (`2:1`)
  - **Sheet 6 (Drawing No. 5):** Eccentric Center Pin (`2:1`)
- **[ME202 CAD Project Report (PDF)](./docs/ME202-CAD-Project-Report.pdf)** — Project objective, description, working principle, mechanics, and references.
- **Native SolidWorks Drawing:** [`cad/sketch of assembly.SLDDRW`](./cad/sketch%20of%20assembly.SLDDRW)

---

## Bill of Materials (BOM)

Transcribed from **Drawing No. 1** (`docs/Drawing-of-Assembly.pdf`, Sheet 1):

| Item No. | Part Number / Name | Qty. |
| :---: | :--- | :---: |
| 1 | base plate | 1 |
| 2 | Outer Casing | 1 |
| 3 | base plate cover | 1 |
| 4 | Housing | 1 |
| 5 | Rubber cover | 10 |
| 6 | Upper Cover | 1 |
| 7 | Blade Trunnions | 5 |
| 8 | Hydrofoil Blades | 5 |
| 9 | Rotat plate 2 | 1 |
| 10 | Rotar plate | 1 |
| 11 | Tiller Arm | 5 |
| 12 | Part with bolt | 2 |
| 13 | Bolt 2 | 4 |
| 14 | Eccentric Center Pin | 1 |
| 15 | Control arm | 2 |
| 16 | Bolt | 2 |
| 17 | Roatation mechanism 5 | 1 |
| 18 | Roatation mechanism 4 | 1 |
| 19 | KS B 2023 S60 - 6005-D-C *(Deep Groove Ball Bearing)* | 1 |
| 20 | Ring | 1 |
| 21 | KS B 2023 S68 - 6805-D *(Deep Groove Ball Bearing)* | 1 |
| 22 | Power transmiton shaft | 1 |
| 23 | Actuator Housing | 1 |
| 24 | Actuator Housing Top | 1 |
| 25 | Drive Input Shaft | 1 |
| 26 | Drive Input Shaft Cover | 1 |
| 27 | DIN - Straight bevel pinion 1M15PT 45GT 20PA 5FW ---15O13H20MD5N | 1 |
| 28 | Shaft | 1 |
| 29 | y axis arm | 2 |
| 30 | Control rod | 1 |
| 31 | Roatation mechanism 1 | 1 |
| 32 | Roatation mechanism 2 | 1 |
| 33 | Roatation mechanism 3 | 1 |
| 34 | bevel gear Din | 1 |
| 35 | B18.6.7M - M2 x 0.4 x 6 Type I Cross Recessed PHMS --6C | 29 |
| 36 | B18.6.7M - M2 x 0.4 x 4 Type I Cross Recessed PHMS --4C | 8 |
| 37 | bolt costum | 5 |

*(The `cad/` folder also includes alternate/supporting part files such as `bevel gear.SLDPRT`, `straight bevel pinion.SLDPRT`, `pan cross head_am.SLDPRT`, and `Part21`/`Part33`/`Part35`/`Part41`/`Part48`/`Part82.SLDPRT`.)*

---

## Repository Structure

```text
Voith-Schneider-Propeller/
├── README.md
├── .gitignore
├── .gitattributes
├── assets/
│   └── images/
│       ├── vsp-isometric-view.png         # 3D isometric CAD render
│       ├── vsp-front-view.png             # Front/side elevation render
│       └── vsp-bottom-view.png            # Bottom view of blades & pitch linkage
├── cad/
│   ├── Assembly.SLDASM                    # Main SolidWorks assembly
│   ├── sketch of assembly.SLDDRW          # SolidWorks engineering drawing
│   └── *.SLDPRT                           # 44 SolidWorks part files (original names kept)
├── docs/
│   ├── Drawing-of-Assembly.pdf            # 6-sheet engineering drawing package
│   └── ME202-CAD-Project-Report.pdf       # Project report
├── videos/
│   ├── full-assembly-animation.mp4        # Full assembly rotation video
│   ├── bottom-pitch-mechanism-demo.mp4    # Bottom cyclic pitch demo video
│   └── bevel-gear-drive-animation.mp4     # Bevel gear drive animation video
└── downloads/
    └── Voith-Schneider-Propeller-CAD.zip  # All CAD files + PDFs packaged for download
```

---

## References

1. Voith Turbo, *"The Voith Schneider Propeller: Construction and Kinematics,"* Marine Propulsion Technical Documentation, Voith Group.

---

*Designed with SOLIDWORKS Educational Product for instructional use (ME202 CAD Project, IIT Ropar).*

# Digital Engineering Analysis of an e-NABLE Prosthetic Hand

## Project Overview

This project presents an independent digital engineering analysis of a publicly available e-NABLE prosthetic hand design. It examines 21 STL models to understand their geometry, identify possible mechanical functions, and investigate how individual components may contribute to the design.

The project focuses on digital inspection, geometric interpretation, and technical documentation. It does not involve physical printing, manufacturing, purchasing components, physical assembly, or physical testing.

## Project Objectives

- Inspect STL models using a 3D mesh viewer.
- Identify geometric features such as holes, slots, grooves, shoulders, and curved surfaces.
- Interpret possible mechanical functions of individual components.
- Examine potential joint, linkage, retention, and actuation features.
- Document observations using screenshots and Markdown reports.
- Organize the work into a technical engineering portfolio.

## Project Scope

The analysis covers 21 STL files from the original design:

**Structural components**
- `palm.stl`
- `palm_mesh.stl`
- `gauntlet.stl`

**Finger and thumb components**
- `finger_phalanx.stl`
- `thumb_phalanx.stl`
- `fingertip_short.stl`
- `fingertip_long.stl`
- `fingertip_thumb.stl`

**Knuckle and linkage components**
- `thumb_knuckle.stl`
- `pin_short_knuckle.stl`
- `pin_long_knuckle.stl`
- `whippletree.stl`

**Actuation and tension-management components**
- `gripper_box.stl`
- `tensioner_thumb.stl`

**Connection and retention components**
- `pin_thumb.stl`
- `pin_fingertip.stl`
- `pin_cap_wrist.stl`
- `pin_wrist.stl`
- `retention_clip.stl`
- `swivel_pin.stl`

**Auxiliary component**
- `mould_for_finger_grips.stl`

The finger-grip mould is treated as a separate auxiliary accessory rather than a confirmed structural part of the assembled hand.

## Methodology

The project follows a digital inspection and documentation workflow:

1. **STL collection:** Download and extract the original STL models.
2. **Model inspection:** Open each model in a 3D mesh viewer.
3. **View capture:** Examine components from useful angles and save screenshots.
4. **Geometric observation:** Identify visible shapes, openings, slots, grooves, and connection features.
5. **Mechanical interpretation:** Consider possible component functions based on their geometry and design context.
6. **Documentation:** Record observations, interpretations, and limitations in Markdown reports.
7. **Portfolio organization:** Arrange the models, screenshots, and reports into a structured project repository.

## Engineering Areas Examined

- Structural geometry and support features
- Finger and thumb articulation
- Knuckle and pivot interfaces
- Pin positioning and retention
- Linkage and force distribution
- Tendon routing and tension management
- Component alignment and connection features
- Auxiliary finger-grip tooling

## Tools Used

- **OBJViewer / STL viewer:** Digital inspection and rotation of STL models.
- **Visual analysis:** Examination of component geometry from multiple views.
- **Visual Studio Code:** Editing and organizing Markdown documentation.
- **Markdown:** Technical reporting.
- **GitHub:** Project presentation and version control.

## Repository Structure

```text
Prosthetic-Hand-Project/
│
├── STL-Files/
│   └── Original STL models
│
├── Documentation/
│   ├── palm-analysis.md
│   ├── gauntlet-analysis.md
│   ├── palm-mesh-analysis.md
│   ├── finger-phalanx-analysis.md
│   ├── thumb-phalanx-analysis.md
│   ├── knuckle-components-analysis.md
│   ├── fingertip-components-analysis.md
│   ├── actuation-components-analysis.md
│   ├── connection-components-analysis.md
│   └── mould-finger-grips-analysis.md
│
├── Images/
│   └── STL inspection screenshots
│
├── Engineering-Analysis/
│   └── overall-engineering-analysis.md
│
└── README.md
```

## Project Limitations

This is a digital geometry and engineering interpretation project. It does not include:

- Physical manufacturing or 3D printing.
- Physical assembly of the prosthetic hand.
- Physical performance or durability testing.
- Verified material properties or dimensional tolerances.
- Confirmed assembly-level motion simulation.

Some proposed mechanical functions and component relationships remain interpretations because the models were primarily examined individually rather than through a verified complete assembly.
## Detailed Engineering Analysis

The complete engineering analysis is available here:

[Read the Overall Engineering Analysis](Engineering-Analysis/engineering-analysis.md)

The individual component reports are available in the `Documentation` folder, and the corresponding visual inspection screenshots are stored in the `Images` folder.
## Project Outcome

The project brings together the digital inspection of 21 STL models, visual evidence, geometric observations, and mechanical interpretations. It provides an organized technical record of the components and explores how their features may contribute to the structure, articulation, and actuation of the prosthetic hand design.
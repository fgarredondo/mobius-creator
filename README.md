# Mobius Creator

[Versión en español](README_ES.md)

**An experimental Delta 3D printer designed around repairability, accessible manufacturing, and thoughtful mechanical engineering.**

> **Current status:** Active development and prototyping. No version has yet been released for fabrication.

![Mobius Creator main structure](https://<scrubbed-url-domain>/user-attachments/assets/8bc3c71f-5907-4190-829e-2219b956a86d)

## The project

Mobius Creator is a large-format Delta 3D printer project developed in Argentina. Its goal is not simply to assemble a machine from a particular set of components, but to explore how performance, maintainability, accessibility, and industrial design can coexist in a reproducible machine.

The project favors replaceable standard components, practical fabrication processes, and mechanical solutions that can be understood, adjusted, and repaired. Availability matters: a theoretically ideal part is not always the best engineering choice if it is difficult to source or replace.

The design is still evolving. Mechanical solutions, dimensions, and component selections are hypotheses to be tested, not final claims of performance. An open release of editable design and fabrication files is planned once a sufficiently stable, documented, and validated configuration is available.

## Why Delta?

Delta kinematics offer a particularly appealing combination of repeated mechanisms and expressive motion. Three similar towers allow design work, fabrication methods, spare parts, and improvements to be shared across the machine instead of multiplied into many unique assemblies.

There is also a personal reason: the fluid, almost hypnotic motion of Delta printers was part of what drew me to them in the first place. Mobius Creator brings that fascination together with a practical engineering challenge.

![Base assembly](https://<scrubbed-url-domain>/user-attachments/assets/abb470a2-2a86-47c7-89b4-1313ba386a0f)

## How it is being designed

The machine combines **3D-printed parts for complex geometries**, **CNC-cut components where their precision or structural role is justified**, and **standard parts where they make assembly and maintenance easier**. Aluminum plates in the base are intended not only to reinforce and enclose the structure, but also to establish common alignment references and limit the accumulation of tolerances across printed components.

Adjustment and fixation are separated where practical, including in the carriage and belt-tensioning concepts. The objective is to make mechanisms easier to set up without disturbing their adjustment when tightened.

Another guiding idea is to prioritize **mechanical stability and repeatability over unattainable geometric perfection**. Klipper's Delta calibration can account for certain consistent geometric deviations; unpredictable play, deformation, and inconsistent motion still need mechanical solutions. The useful limits of this approach must be established through testing.

The project's broader design principles and the reasoning behind individual choices are being documented separately, including alternatives rejected for cost, sourcing, repairability, or manufacturing reasons.

![Belt tensioner](https://<scrubbed-url-domain>/user-attachments/assets/59e2f0c5-1e4c-4e42-9827-b95167aa4b26)

![Carriage](https://<scrubbed-url-domain>/user-attachments/assets/3b429b73-4fd4-45d2-b7f4-8f37e9632786)

## What is being developed

The current concept is a large-format Delta machine targeting approximately **350 mm print diameter** and **at least 350 mm print height**, with **Klipper** as the planned firmware. These are development targets, not validated specifications.

Current work focuses on the tower and base structure, adjustable carriages, belt tensioners, Delta arms, and a compact, serviceable effector. Individual electronics, motion, and extrusion components remain subject to revision as prototypes are built and evaluated.

Rather than publishing unverified speed or accuracy figures, the project will document measured results when repeatable tests are available.

## Development status and next steps

The architecture and preliminary mechanical designs have been developed, and the belt tensioner has undergone initial testing. The first complete machine is **not yet a validated build**.

The immediate priorities are to complete and assemble the mechanical prototype, fabricate and measure the arms, and evaluate carriage motion, belt tension, alignment, and rigidity. Electronics integration and Klipper configuration will follow, leading to first motion and printing tests.

Before a reproducible release, the design needs documented evidence of positioning repeatability, dimensional accuracy, stable motion, thermal behavior, and serviceability. Known limitations and failed approaches are as important to document as successful ones.

A future release is intended to include a bill of materials, editable and versioned fabrication files, assembly guidance, and validation results. Until then, repository content should be treated as development material rather than build-ready instructions.

## Development images

### Upper tower support

![Upper tower support](https://<scrubbed-url-domain>/user-attachments/assets/ba235d99-059a-4ee0-8339-9d9bb1cc3e29)

### Carriage detail

![Carriage detail](https://<scrubbed-url-domain>/user-attachments/assets/0ae5da21-a42a-4deb-bd17-aea6d9d68dd7)

## Participation

Feedback is welcome, particularly on component availability in Argentina, alternative manufacturing approaches, repairability, mechanical risks, and measurement methods. The project is not yet at the public-build stage; formal contribution guidelines are planned for the first reproducible experimental release.

## License and trademark

The licenses for the mechanical designs, electronics, software, and documentation have not yet been defined. Unless expressly stated otherwise, publication in this repository does not grant permission to reproduce, modify, manufacture, distribute, or commercialize the published files or designs. Licenses will be announced before the first open, reproducible release.

**Mobius Creator** is a registered trademark in Argentina. The project name, logo, and other identifying elements will not automatically be included in future open licenses. Permission to use the designs will not imply permission to market products under the Mobius Creator trademark.

## Safety notice

This project involves moving mechanisms, heated components, electrical connections, and unvalidated experimental systems. Files and prototypes must not be treated as finished or production-ready designs. Check file versions, dimensions, materials, compatibility, and known issues before attempting fabrication or modification. Do not leave an experimental prototype operating unattended.

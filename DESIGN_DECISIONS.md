# Mobius Creator | Design Decisions

## Purpose

This document records significant design choices, alternatives considered, and the reasoning behind them. A justified choice is not necessarily a validated one. Decisions may change as prototypes are tested.

## Decision Status

- **Proposed:** A solution chosen on the basis of a technical hypothesis, not yet validated.
- **Under Validation:** A solution being developed or tested against its intended requirements.
- **Validated:** A solution demonstrated to meet defined evaluation criteria. Validation applies only within the conditions tested.

## 1. Mechanical Design and Klipper Delta Calibration

**Selected approach:** Prioritize mechanical repeatability and structural stability while relying on Klipper's Delta calibration capabilities to compensate for suitable geometric deviations.
**Status:** Proposed.

Klipper supports calibration of tower endstop positions, tower angles, Delta radius, and arm lengths.

The design hypothesis is that small, consistent geometric deviations can be compensated through firmware calibration, reducing the need for excessive mechanical precision in areas where it provides limited practical benefit.

Mechanical design efforts should instead focus on stiffness, stable joints, minimal backlash, and repeatable motion.

Calibration cannot reliably compensate for unpredictable deformation, mechanical play, or inconsistent positioning.

The acceptable limits of geometric compensation must be established through testing.

## 2. Linear Motion System

**Selected:** Hardened, ground and polished steel rods with adjustable bearing preload.
**Alternative:** MGN linear guides.
**Status:** Under Validation.

MGN guides were not rejected as technically inferior. The choice reflects uncertain quality among inexpensive generic guides, the cost of branded options such as HIWIN, insufficient lengths in readily available kits, and the cost and lead time of industrial sourcing.

The rod-based solution is intended to improve availability, replaceability, and serviceability. Its alignment, rigidity, preload stability, and motion performance still require validation.

## 3. Adjustable Bearing Preload

**Selected:** An adjustable carriage mechanism using eccentric adjustment.
**Status:** Under Validation.

The design seeks to separate preload adjustment from final fixation, allowing adjustment without unintended changes during tightening.

The mechanism adds parts and may be sensitive to carriage deformation. Its adjustment repeatability and stability must be verified through testing.

## 4. Belt Tensioners and Pulleys

**Selected:** A two-part printed tensioner with separate positioning and fixation, using two opposing standard flanged bearings as the pulley.
**Alternative:** A dedicated toothed idler with miniature bearings.
**Status:** Under Validation.

The tensioner mounts to the 2020 extrusion. An angled sliding interface (approximately 30 degrees in the current design) positions the pulley for belt tension adjustment; the axle and slider are then secured separately. This is intended to make tension adjustment controllable without relying on the fastening operation to set the position.

Two opposing flanged bearings form a pulley from standard replaceable components, avoiding dependence on a dedicated idler assembly. Belt tracking, bearing loads, tension retention, and adjustment repeatability require testing.

## 5. Structural Covers and Exposed Mechanisms

**Selected:** Functional aluminum panels with selected mechanisms exposed.
**Alternative:** Fully exposing the internal structural lattice.
**Status:** Proposed.

Four distinct CNC-cut 2 mm aluminum plates are intended to establish consistent hole spacing and parallel alignment across the base modules, limiting tolerance accumulation from printed parts. They also reinforce the base, protect electronics, and provide a coherent exterior. The upper plates include openings for electronics inspection.

Their openings follow the underlying structural lattice, exposing the motor pulley rather than introducing purely decorative cutouts.

Any structural contribution and practical benefits remain subject to verification.

## 6. Materials and Surface Finishes

**Current direction:** Cobalt-blue textured printed structural parts; smooth carriages and adjustment mechanisms; natural-anodized aluminum extrusions; aluminum sheet without additional decorative treatment.
**Status:** Proposed.

Surface finishes are selected according to function and visual clarity. Textures should not interfere with mating surfaces, adjustment, or inspection. The final choices remain open to manufacturing and usability feedback.

## 7. Delta Arm Materials

**Alternatives under consideration:**
- Aluminum tubes: 10 mm outer diameter, 8 mm inner diameter.
- Carbon-fiber tubes: 8 mm outer diameter, 6 mm inner diameter.

**Status:** Proposed. No material selected conclusively.

The working hypothesis is that aluminum adds moving mass but could simplify and improve the repeatability of rod-end joint attachment through mechanically secured threaded inserts. Carbon fiber may reduce moving mass but could require a more demanding attachment method.

The decision must weigh mass, stiffness, joint reliability, assembly repeatability, cost, and manufacturability. These expected advantages and disadvantages have not yet been demonstrated through comparative testing.

## 8. Standard-Length Extrusions

**Selected:** Retain readily available 1 m extrusions rather than cutting them solely to achieve an idealized overall dimension.
**Alternative:** Custom-cut lengths optimized for exact geometry.
**Status:** Proposed.

The choice favors procurement, replacement, and assembly convenience over a nominally perfect dimension. Its implications for the final envelope, assembly, and material use remain to be assessed.

## Closing Note

The purpose of this record is to explain why solutions are considered, not to claim that they are proven. Each decision should be updated with evaluation criteria and test evidence as development progresses, including reasons for rejecting alternatives.

[Versión en español](DESIGN_DECISIONS_ES.md)

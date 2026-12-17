# Mobius Creator | Design Principles

Mobius Creator is an open-source 3D printer project guided by a simple idea: good engineering balances performance with accessibility, clarity, manufacturability, and long-term maintainability.

These principles guide design decisions rather than prescribe fixed technical solutions.

## Open by Design

Openness is part of the project's foundation. Designs and documentation should make the machine understandable, reproducible, modifiable, and open to improvement.

## Accessible and Repairable

Favor readily available, replaceable components and solutions that can be serviced with common tools. A modest performance trade-off may be justified when it substantially improves availability, repairability, or cost.

## Purposeful Mechanical Simplicity

Avoid unnecessary complexity, but do not equate simplicity with the fewest parts. Prefer mechanisms that are straightforward to understand, assemble, adjust, and maintain.

## Independent Adjustment and Fixation

Where practical, separate adjustment from locking or fastening. An adjustment should remain predictable and should not be unintentionally altered when a component is secured.

## Alignment by Design

Use shared, accurately manufactured reference parts to locate and align assemblies, reducing tolerance accumulation across individually printed components. In the base, aluminum plates are intended to align the modules while also reinforcing the structure and enclosing electronics.

## Function-Driven Design

Let form, material, finish, and visible details follow structural and functional requirements. Exposed mechanisms can express how the machine works; covers and enclosures should serve a clear purpose rather than conceal complexity by default.

## Design for Real-World Manufacturing

Choose processes according to function: 3D printing for complex geometries, CNC manufacturing where precision or structural needs justify it, and standard parts wherever practical. Consider sourcing, cost, replacement, and ease of assembly from the outset.

## Mechanical Repeatability Before Geometric Perfection

Prioritize mechanical rigidity, stability, and repeatability over absolute geometric perfection. Small, systematic geometric deviations may be addressed through firmware calibration, while backlash, unpredictable deformation, and inconsistent motion must be resolved mechanically.

## Iterate and Explain

Treat design decisions as testable and revisable. Document significant trade-offs, including alternatives considered and why they were not selected. Distinguish design intent from demonstrated performance.

---

**In short:** Open by design. Accessible to build and repair. Mechanically clear. Function-led. Practical to manufacture. Honest about trade-offs. Free to evolve.

[Versión en español](DESIGN_PRINCIPLES_ES.md)

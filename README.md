# Modelling Fluid–Structure Interaction for Defence Applications

## Project Overview

This project focuses on the numerical modelling of Fluid–Structure Interaction (FSI) in a Two-Stage Light Gas Gun (2SLGG) using **LS-DYNA**. The primary objective is to investigate the interaction between a compressible gas and a moving piston during the gas compression process.

The initial study focuses on the first stage of the gas gun, involving a constant-area pump tube with a freely moving piston.

## Objectives

- Develop an ALE-based FSI model of the gas gun pump tube.
- Investigate pressure-driven piston motion and gas compression.
- Study pressure evolution in the gas regions during piston movement.
- Evaluate the effect of coupling density on simulation accuracy.
- Validate numerical pressure results against the adiabatic relation.

## Numerical Methodology

- **Solver:** ANSYS LS-DYNA
- **Fluid Modelling:** Arbitrary Lagrangian–Eulerian (ALE) formulation
- **Structural Modelling:** Lagrangian rigid piston
- **FSI Coupling:** `*CONSTRAINED_LAGRANGE_IN_SOLID`
- **Equation of State:** Linear Polynomial EOS representing ideal gas behaviour
- **Analysis:** Explicit time integration
- **Validation:** Adiabatic relation, \(PV^\gamma = \text{constant}\)

## Simulation Parameters

| Parameter | Value |
|---|---:|
| Initial pressure (Air1) | 0.1 MPa |
| Initial pressure (Air2) | 0.8 MPa |
| Piston mass | 100 g |
| Simulation termination time | 7.3 ms |
| Coupling configurations | 3×3, 4×4, 5×5 |
| Specific heat ratio (γ) | 1.4 |

## Key Results

- Piston displacement reached **36.90 mm** within 7.3 ms.
- Air1 pressure increased from 0.10 MPa to 0.474 MPa.
- Air2 pressure decreased from 0.80 MPa to 0.126 MPa.
- The 4×4 coupling configuration achieved the lowest combined average absolute percentage deviation of **11.65%** compared with adiabatic theory.
- The minimum Air1 deviation was **3.71%** for the 4×4 configuration.

## Coupling Density Comparison

| Coupling | Air1 AAPD | Air2 AAPD | Combined AAPD |
|---|---:|---:|---:|
| 3×3 | 4.75% | 21.88% | 13.31% |
| 4×4 | 3.71% | 19.58% | 11.65% |
| 5×5 | 14.69% | 14.67% | 14.68% |

## Future Work

- Refine the computational mesh and investigate the initial pressure transient.
- Increase the initial gas pressure towards actual operating conditions.
- Investigate shock-wave propagation in the compressed gas.
- Incorporate diaphragm rupture and the launch tube.
- Extend the model towards the complete two-stage light gas gun system.

## Software and Technical Skills

- ANSYS LS-DYNA
- LS-PrePost
- Fluid–Structure Interaction (FSI)
- Arbitrary Lagrangian–Eulerian (ALE) Method
- Explicit Finite Element Analysis
- Gas Dynamics and Thermodynamics

## Author

**Prabhat Kumar**  
M.Tech, Thermal and Fluids  
Department of Mechanical Engineering  
Indian Institute of Technology Ropar

**Project Supervisor:** Dr. Navaneeth K Marath

**Collaborators:** Prof. P. K. Agnihotri and Dr. Manish Agrawal

---

*This repository documents the numerical modelling approach, simulation methodology, results and validation carried out as part of the M.Tech project.*

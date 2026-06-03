# Hydrogen Tank Thermal Analysis

## Project Overview

This project investigates the thermal and thermo-mechanical behaviour of a cryogenic hydrogen storage tank using ANSYS.

A steady-state thermal analysis was performed to evaluate temperature distribution and heat transfer through the tank wall. The thermal solution was then transferred to a static structural analysis to assess thermally induced stress and deformation.

The study demonstrates the effects of a large cryogenic temperature gradient on hydrogen storage vessel performance.

## Geometry

The hydrogen tank geometry was created in ANSYS using primitive bodies and Boolean operations.

### Outer Body
- Cylinder height: 450 mm
- Radius: 125 mm
- Dome radius: 125 mm

### Inner Body
- Cylinder height: 445 mm
- Radius: 120 mm
- Dome radius: 120 mm

### Geometry Creation Method
1. Create outer cylinder and dome
2. Create inner cylinder and dome
3. Perform Boolean Subtract
4. Generate a single hollow tank body

The resulting geometry represents a cryogenic hydrogen storage vessel with a nominal wall thickness of approximately 5 mm.

## Material

The tank was assigned the default ANSYS Structural Steel material.

### Material Properties
- Material: Structural Steel
- Linear elastic behaviour
- Thermal expansion enabled

## Thermal Boundary Conditions

The tank was subjected to cryogenic operating conditions.

### Internal Surface Temperature
- -253 °C

### External Surface Temperature
- 25 °C

### Temperature Difference
- 278 °C

These boundary conditions were used to simulate a hydrogen storage vessel containing cryogenic hydrogen while exposed to ambient environmental conditions.

## Analysis Workflow

The project was completed using a coupled thermo-mechanical workflow:

1. Geometry creation
2. Mesh generation
3. Steady-State Thermal Analysis
4. Temperature distribution evaluation
5. Heat flux evaluation
6. Thermal-to-Structural load transfer
7. Static Structural Analysis
8. Thermal stress assessment
9. Deformation assessment

## Results Summary

| Parameter | Value |
|------------|------------|
| Minimum Temperature | -253 °C |
| Maximum Temperature | 25 °C |
| Average Temperature | -116.03 °C |
| Maximum Heat Flux | 3.58 × 10⁶ W/m² |
| Maximum Thermal Stress | 9.58 × 10⁸ Pa |
| Maximum Deformation | 9.30 × 10⁻⁴ m |

## Engineering Discussion

The cryogenic hydrogen temperature produced a significant thermal gradient across the tank wall. Heat transfer occurred from the ambient environment toward the cryogenic interior, generating substantial heat flux through the vessel wall.

The temperature distribution obtained from the steady-state thermal analysis was transferred to a static structural analysis to evaluate thermally induced stresses and deformation.

The maximum thermal deformation was approximately 0.93 mm, indicating measurable contraction of the structure under cryogenic conditions.

The highest thermal stresses were concentrated near constrained regions of the tank. The results demonstrate the importance of considering thermal loading, support conditions, and material behaviour when designing hydrogen storage vessels for cryogenic service.

This study highlights the interaction between thermal and structural performance in hydrogen storage applications and demonstrates a coupled thermo-mechanical simulation workflow using ANSYS.

## Key Results

- Successful steady-state thermal analysis of a cryogenic hydrogen storage tank
- Temperature distribution evaluated between -253 °C and 25 °C
- Heat flux through the vessel wall quantified
- Thermal-to-structural load transfer performed
- Thermally induced stress and deformation evaluated
- Complete ANSYS thermo-mechanical workflow demonstrated

## Software Used

- ANSYS Workbench
- ANSYS Mechanical
- Git
- GitHub

## Repository Contents

- Geometry files
- Mesh files
- ANSYS project files
- Temperature contours and animations
- Heat flux contours and animations
- Thermal stress contours and animations
- Deformation contours and animations
- Project documentation
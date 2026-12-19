# J01 Manufacturing Exports

This directory contains manufacturing-specific J01 geometry. Do not use these
files as nominal design references or assembly source geometry.

## `ONE-MECH-J01-MAIN-HOUSING_PRINT_ABS_COMPENSATED.step`

- **Material:** ABS
- **Purpose:** 3D-printing geometry for the J01 main housing
- **Source part:** `../parts/j01/ONE-MECH-J01-MAIN-HOUSING.SLDPRT`
- **Source assembly:** `../assemblies/j01/ONE-ASM-J01.SLDASM`
- **Format:** STEP AP214, exported by SolidWorks 2025

The native SolidWorks part and assembly retain the nominal, uncompensated
geometry. The ABS-specific printing compensation is present only in this
exported manufacturing file.

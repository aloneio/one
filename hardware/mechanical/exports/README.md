# Mechanical Exports

This directory contains derived interchange and manufacturing geometry exported
from the native SolidWorks design files. The native parts and assemblies under
`../parts/` and `../assemblies/` remain the nominal design references.

Exports are not sources for editing assemblies. A filename identifies the
source joint or assembly; its file format and purpose identify how it is
intended to be used.

## Export types

- `*.STEP` and `*.step` are STEP AP214 interchange exports from SolidWorks.
  They provide geometry for review, exchange, and downstream workflows.
- `*.3mf` files are manufacturing-oriented 3MF build files. They may include
  print orientation or multiple printable objects; use the embedded build
  configuration when preparing a print.

## Current exports

### J01 compensated print geometry

`ONE-MECH-J01-MAIN-HOUSING_PRINT_ABS_COMPENSATED.step` is the ABS-compensated
3D-printing export for the J01 main housing.

- **Source part:** `../parts/j01/ONE-MECH-J01-MAIN-HOUSING.SLDPRT`
- **Source assembly:** `../assemblies/j01/ONE-ASM-J01.SLDASM`
- **Format:** STEP AP214, exported by SolidWorks 2025

The native J01 part and assembly retain nominal, uncompensated geometry. The
ABS-specific compensation exists only in this export.

### J02 and J03 exports

J02 and J03 files use the `ONE-MECH-J02-*` and `ONE-MECH-J03-*` prefixes,
respectively. Their STEP files are interchange geometry, while their 3MF files
are manufacturing-oriented build files.

### Main assembly interchange geometry

`ONE-ASM-MAIN.STEP` is the STEP AP214 interchange export of
`../assemblies/ONE-ASM-MAIN.SLDASM`.

# Raspberry Pi Compatible Compiler for LabVIEW

The first few sections show the tentative progress of how the LabVIEW functionality will be incrementally added to each Beta release. The order of the supported functionality included as well as the inclusion or not is subject to change. This shows the current snapshot of our plans.

The last section shows an updated list of exceptions between regular LabVIEW behavior and how the Raspberry Pi Compatible Compiler for LabVIEW behaves when a VI is compiled down to the RasPi target.

## Beta 2 Release

### Block Diagram Functions

- String to Path Primitives
- File I/O Primitives
- Loop Shift Registers
- Array primitives

### Front Panel Controls

- Array Controls
- Path Controls
- Radio and Checkbox Conrols
- Free Labels

## Beta 3 Release

### Block Diagram Functions

- Flat Clusters
- String to Path Array

### Front Panel Controls

- Flat Cluster Controls
- Progress Bar Controls

## Beta 4 Release

### Block Diagram Functions

- Nested Data Structure: Nested Clusters, Array of Clusters; Cluster of Arrays; etc
- Local Variables
- Parallel Loops
- Queues
- Serial VIs
- Diagram Disable

### Front Panel Controls

- Nested Clusters


## Functions Not Present on Beta Release that Will Make to Version 1.0

This section shows the functionality that will not be included in a Beta release but will be present on version 1.0 of the compiler.

### Block Diagram Functions

- FTP
- UDP
- Raspberry Pi GPIO Connector APIs
- subVIs
- Value Change Event Structure


### Front Panel Controls

- Graphs
- Charts
- Splitters
- Listbox Controls
- Multicolumn Listbox Controls
- System Recessed Frames

## Current List of Exceptions Between Regular LabVIEW and the RasPi Compiler

- Case Structure output terminal marked to "Use Default if not Wired"
- Sliders do not show the scale
- Fonts fixed (font support target Beta 3)
- Currently not supporting non-english versions of LabVIEW
- Loops with input indexing currently not supported
- Time Stamp Front Panel control currently not supported
- Case Statements don't work with Error Cluster wired to the Case Selector
- If deployed Cluster on a VI Front Panel is cuttoff, make sure to turn Autosizing off on the source VI Cluster Control
# Raspberry Pi Compatible Compiler for LabVIEW

The first section below shows how the various Beta releases will progress. It shows functions/controls that are not included in the current Beta release that are planned to be included on the next Beta release.

The second section shows a list of functions/controls that are currently not included in the current Beta release that are planned to be included in the 1.0 version of the product. As the Beta releases progress and functions/controls are added to the current Beta release; that list will obviously shrink. However, the user can have an clear idea of what the difference is from what the current Beta release includes and what is still to come.

The last section shows an updated list of exceptions between regular LabVIEW behavior and how the Raspberry Pi Compatible Compiler for LabVIEW behaves when a VI is compiled down to the RasPi target.

## Functions Not Present on Current Beta Release that Will Make to Next Beta Release

### Block Diagram Functions

- String to Path Primitives
- File I/O Primitives
- Local Variables
- Global Variables
- Loop Shift Registers
- Parallel Loops

### Front Panel Controls

- Array Controls
- Path Controls
- Radio and Checkbox Conrols
- Free Labels

## Functions Not Present on Beta Release that Will Make to Version 1.0

### Block Diagram Functions

- String to Path Primitives
- File I/O Primitives
- Local Variables
- Global Variables
- Loop Shift Registers
- Parallel Loops
- Clusters
- File I/O Functions
- Queues
- FTP
- UDP
- Raspberry Pi GPIO Connector APIs
- subVIs
- Value Change Event Structure
- Diagram Disable
- Serial functions

### Front Panel Controls

- Array Controls
- Path Controls
- Cluster Controls
- Radio and Checkbox Controls
- File I/O Controls
- Graphs
- Charts
- Free Labels
- Splitters
- Listbox Controls
- Multicolumn Listbox Controls
- System Recessed Frames

## Current List of Exceptions Between Regular LabVIEW and the RasPi Compiler

- Case Structure output terminal marked to "Use Default if not Wired"
- Shift Registers on While Loop Generate Run-time error
- Cluster data types not supported in primitives
- Single threaded (multithreading target Beta 2)
- Sliders do not show the scale
- Fonts fixed (font support target Beta 3)

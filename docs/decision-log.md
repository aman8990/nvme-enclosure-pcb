# Design decision log

| ID | Decision | Status | Reason / next check |
|---|---|---|---|
| D-01 | RTL9210B-CG is the controller candidate | Provisional | Official Realtek feature list matches 10 Gbps USB to PCIe/NVMe. Need vendor design package and firmware access. |
| D-02 | 6-layer PCB target | Provisional | LionCircuits lists standard 6-layer fabrication and controlled impedance. Final stack-up must be selected with their impedance data. |
| D-03 | PCB only, no enclosure design | Confirmed | Mechanical housing is outside this project. |
| D-04 | M.2 M-Key with 2230/2242/2260/2280 retention | Confirmed requirement | Need select an actual socket and retention component/holes using manufacturer drawings. |
| D-05 | USB-C at one end, M.2 at opposite end | Layout preference | Final board outline follows socket, connector, retention and assembly clearances. |
| D-06 | LionCircuits for fabrication and assembly | Target supplier | Confirm component sourcing, panelization, impedance and assembly review before release. |

## LionCircuits constraints to design around

Public capability information states:
- Standard 2-, 4- and 6-layer rigid PCB fabrication.
- Controlled-impedance capability.
- Standard minimum board size for machine assembly: 50 × 100 mm; smaller boards need panelization.
- BOM and placement/CPL files are required for assembly.
- Gerbers, board outline and Excellon drill files are required for fabrication.
- QFN and 0402 components may require a framed stencil.

Sources:
- https://www.lioncircuits.com/pcb-manufacturing-capabilities
- https://www.lioncircuits.com/pcb-manufacturing-capabilities/pcb-assembly
- https://www.lioncircuits.com/faq/general/do-you-support-in-designing-a-PCB

## Consequence for this project

The board may be narrower than LionCircuits' stated 50 mm machine-assembly minimum. Do not distort the product layout just to meet that minimum. Design the single-board outline around the M.2 connector and mechanical requirements, then panelize with assembly rails if LionCircuits confirms that is the correct process.

A six-layer count alone does not establish signal integrity. Obtain the actual stack-up and impedance geometry before routing USB SuperSpeed and PCIe pairs.

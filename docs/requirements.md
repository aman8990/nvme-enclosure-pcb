# Product requirements

## Confirmed requirements
- USB Type-C host connection, USB 3.2 Gen 2, 10 Gbps.
- M.2 M-Key socket for NVMe SSDs.
- Support module lengths 2230, 2242, 2260 and 2280.
- Fully assembled SMT PCB. PCB only, no enclosure design.
- Thermal-aware layout.
- Intended manufacturer: LionCircuits.
- Initial 6-layer stack-up target, subject to fabricator and signal-integrity review.
- USB-C connector at one end and M.2 socket toward the opposite end.

## Performance
10 Gbps is the USB link rate, not guaranteed user data throughput. Protocol overhead, host controller, cable, SSD and bridge firmware affect actual speed. The RTL9210B-CG advertises USB up to 10 Gbps and PCIe Gen3 x2 capability; prototype measurements are required.

## Mechanical support
The PCB must retain 2230/2242/2260/2280 modules. The final retention solution and standoff locations must be selected from verified component drawings and checked against SSD keep-outs.

## Power and thermal
Determine input current, transient load, Type-C current advertisement, SSD power switching and component dissipation from the approved reference design. Thermal performance must be measured on prototypes. Do not assume an enclosure or heatsink exists in this PCB-only scope.

## Required manufacturing outputs
Editable KiCad schematic/PCB; reviewed ERC/DRC; Gerbers; Excellon drills; BOM with manufacturer part numbers and approved alternates; CPL/pick-and-place; assembly drawing; fabrication notes/stack-up; 3D PCB model where available; firmware/configuration and programming instructions.
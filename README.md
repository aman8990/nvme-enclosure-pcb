# USB-C 10 Gbps M.2 NVMe Enclosure PCB

Custom assembled PCB only. No enclosure design.

## Locked requirements
- USB Type-C, USB 3.2 Gen 2, 10 Gbps
- M.2 M-Key NVMe socket
- SSD lengths: 2230, 2242, 2260, 2280
- Fully assembled SMT PCB
- Thermal-aware layout
- Target manufacturer: LionCircuits
- Initial 6-layer target, subject to stack-up and signal-integrity review
- USB-C at one end, M.2 socket toward the opposite end

## Controller candidate
Realtek RTL9210B-CG. Realtek's product page describes a USB 10 Gbps to PCIe Gen3 x2/SATA Gen3 bridge with NVMe support, Type-C cable orientation detection, SPI flash support, a 25 MHz crystal and integrated regulators.

Official product page: https://www.realtek.com/Product/Index?cate_id=194&id=4075&menu_id=291

## Engineering status
This is an engineering workspace, not a fabrication-ready release. The controller's controlled pin-level documentation, approved reference circuit, firmware/configuration package, and verified footprints must be obtained before a production schematic and PCB can be released.

See docs/requirements.md, docs/architecture.md, docs/manufacturing-gates.md and bom/preliminary-bom.csv.

**Do not send this repository to a fabricator as manufacturing data.** It currently contains no validated schematic, routed PCB, Gerbers, drill files, pick-and-place data or tested firmware.

## Latest engineering research

- [RTL9210B reference-design review](docs/reference-design-review.md)
- [Design decision log and LionCircuits constraints](docs/decision-log.md)
- [Realtek design-package request](vendor-requests/realtek-design-package-request.md)
- [LionCircuits engineering and assembly questions](vendor-requests/lioncircuits-design-and-assembly-questions.md)

The project is still in the documentation and design-input stage. The next hard dependency is the authorized controller design package and firmware access. No unverified third-party schematic has been copied into this repository.

# RTL9210B-CG reference-design research

## Public controller information
Realtek's official product page identifies RTL9210B-CG as a USB 3.1 Gen 2 to PCIe Gen3 x2/SATA Gen3 bridge. It lists NVMe support, up to 10 Gbps USB bandwidth, Type-C cable-orientation detection, SPI, UART, I2C, GPIO/eFUSE, a 25 MHz crystal, integrated 5 V-to-1 V switching regulator and 5 V-to-3.3 V LDO, and a 68-pin QFN package.

Official source: https://www.realtek.com/Product/Index?cate_id=194&id=4075&menu_id=291

## Public third-party design lead
A public GitHub project, HynixCJR/LZ-1-Backplane, contains a KiCad schematic sheet named pcb_files/RTL9210b_0.kicad_sch, a footprint directory for RTL9210B-CG, and a copy of a document labelled RTL9210B-CG datasheet. Its README describes a larger backplane with two RTL9210B M.2 slots. The README explicitly says the overall PCB remains a work in progress.

Repository: https://github.com/HynixCJR/LZ-1-Backplane

Relevant sheet: https://github.com/HynixCJR/LZ-1-Backplane/blob/main/pcb_files/RTL9210b_0.kicad_sch

## Reuse and safety decision
The repository metadata does not declare an open-source license. Its schematic and footprint files will therefore NOT be copied into this project or redistributed. The design is also part of a larger multi-subsystem board and is not a verified single-drive enclosure reference design. It is useful only as a lead for identifying the component and documentation questions that must be checked against authoritative vendor material.

The datasheet copy is hosted in a third-party project, not on Realtek's official product page. It is not being treated as controlled production documentation. Obtain the current approved document package directly from Realtek or an authorized distributor before committing pin-level design decisions.

## Conclusion
The controller candidate remains technically plausible, but no pin assignment, strap value, clock circuit, SPI flash selection, power implementation, or USB-C connection is approved for our design yet. Do not generate fabrication files from an unverified copy of another project's schematic.

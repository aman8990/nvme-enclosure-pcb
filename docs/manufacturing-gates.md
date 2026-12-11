# Manufacturing gates and validation plan

## Gate 0: documentation and sourcing (not passed)
Obtain current RTL9210B-CG datasheet and package drawing from an authorized source; approved reference schematic/layout guidance; firmware/configuration image, supported programming utility and usage authorization; confirmed traceable controller supply; and verified drawings for USB-C, M.2 socket, protection and SSD retention parts.

The controller is central to the design. Guessing pin connections, strap values, power sequencing or firmware settings risks a nonfunctional board or damaged SSD.

## Gate 1: schematic
Complete schematic from verified pin-level documents. Review ERC, power tree, USB-C current behavior, programming path and component availability with LionCircuits.

## Gate 2: PCB layout
Agree stack-up and impedance capability with LionCircuits. Complete placement, routing, return-path and power-integrity reviews. Check M.2 retention for all four lengths, component clearance and thermal limits. Review all DRC exceptions.

## Gate 3: manufacturing release
Release only when KiCad project, Gerbers, Excellon, BOM, CPL, assembly drawing, fabrication notes and firmware/programming instructions are complete and consistent. Have LionCircuits review the package and confirm substitutions.

## Gate 4: physical prototype validation
Test power-up/current draw; USB-C orientation and cable compatibility; 10 Gbps link negotiation; NVMe enumeration; sustained read/write with multiple SSD models; suspend/resume and reconnect; SMART/health reporting; error recovery; and temperatures under sustained load. CAD and DRC cannot replace physical testing.

## Current status
NOT READY FOR FABRICATION. No physical prototype has been built or tested.
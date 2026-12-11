# Preliminary hardware architecture

## Block diagram

USB-C receptacle and CC/orientation handling -> USB 10 Gbps to PCIe bridge -> PCIe Gen3 x2 -> M.2 M-Key socket -> NVMe SSD.

Supporting circuits to resolve from the approved design package include USB-C CC/orientation handling, ESD protection, VBUS protection/filtering, clock source, SPI flash if required, reset/status/debug interfaces, SSD power handling, decoupling and ground strategy.

## Controller candidate: Realtek RTL9210B-CG
Realtek's public product information describes USB up to 10 Gbps, PCIe Gen3 x2, NVMe support, Type-C cable orientation detection, external SPI flash support, 25 MHz crystal support, integrated 5 V-to-1 V switching regulator and 5 V-to-3.3 V LDO.

Official product page: https://www.realtek.com/Product/Index?cate_id=786&id=4075&menu_id=1011

The NVMe driver is described as embedded in customized RAM/ROM/SPI flash. Firmware/configuration and programming method therefore need vendor confirmation. A public marketing page is not a pin-level design guide.

## Layout approach (provisional)
A 6-layer stack-up is a target only. Confirm actual stack-up with LionCircuits before defining impedance geometry. Review continuous reference planes, controlled USB and PCIe differential impedance, route lengths, layer transitions, ground stitching, switching-regulator hot loops, thermal copper/vias and M.2 connector escape. Do not freeze trace widths, spacing or via dimensions until the fabricator stack-up and controller design guide are available.
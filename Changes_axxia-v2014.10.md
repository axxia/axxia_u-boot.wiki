# Changes in the axxia-dev Branch

## U-Boot 6.8.1.28 Changes

* Only use SSP DMA when the address and length are multiples of 4.
* Attempt to read the U-Boot environment in XLF simulation.

## U-Boot 6.8.1.27 Changes

* Updated secure and redundant boot support.

## U-Boot 6.8.1.26 Changes

* Add SBB support to SPL and U-Boot on X9 and XLF.

## U-Boot 6.8.1.25 Changes

* Support for PCIe 0 DW in XLF emulation.

## U-Boot 6.8.1.24 Changes

* Add DMA support to the SSP driver.

## U-Boot 6.8.1.23 Changes

* Leave L3 enabled by default.

## U-Boot 6.8.1.22 Changes

* Add a compile time option to leave the L3 cache in SFONLY.
* Don't require GCC 5.

## U-Boot 6.8.1.21 Changes

* Update the compile flags for XLF to include Cortex-A53 errata.
* Add support for compiling with GCC 5.
* Enable memory access and test commands.

## U-Boot 6.8.1.20 Changes

* Change the GIC address in XLF simulation to match emulation.

## U-Boot 6.8.1.19 Changes

* Support the xHCI USB controller.
* X9 PCIe now uses correct iATU settings for outbound access.

## U-Boot 6.8.1.18 Changes

* Updated X9/XLF PCIe to us 0x11 for LTSSm.

## U-Boot 6.8.1.17 Changes

* Fix GIC addresses on XLF.

## U-Boot 6.8.1.16 Changes

* Force PHY link to 10M/half in XLF emulation.
* Corrected an incorrect physical access in MMAP-SCP (XLF).

## U-Boot 6.8.1.15 Changes

* Further updates for XLF emulation.

## U-Boot 6.8.1.14 Changes

* Updates for XLF emulation.
* Initialize the OS lock (X9 and XLF).

## U-Boot 6.8.1.13 Changes

* Use the same GIC addresses for simulation and emulation/hardware.

## U-Boot 6.8.1.12 Changes

* PCIe designware driver support for simulation.
* Fix variable sizes in the environment structure.  Note that the
  environment will have to be restored after loading this version!
* Update the default environment for X9 emulation.
* Remove cluster coherency code.  This has to be done in the monitor
  in X9/XLF.

## U-Boot 6.8.1.11 Changes

* Use serial flash to store the U-Boot environment in X9 simulation.
* Make the NEMAC the default in XLF.

## U-Boot 6.8.1.10 Changes

* Added support for the NEMAC.  The NEMAC is the default interface in X9.

## U-Boot 6.8.1.9 Changes

* Leave the NEMAC connected to the PHY after using the FEMAC.

## U-Boot 6.8.1.8 Changes

* Watchdog support for X9.
* Fixed size of fields in the parameter structure.
* Fixed L3 cache flush before starting Linux.

## U-Boot 6.8.1.7 Changes

* Updated addresses for X9 and XLF simulation and emulation.

## U-Boot 6.8.1.6 Changes

* Working FEMAC on X9 emulation.

## U-Boot 6.8.1.5 Changes

* Allow non-secure access to everything in X9.

## U-Boot 6.8.1.4 Changes

* Disable cluster coherency code.  Since U-Boot runs at EL2, the
  Monitor will have to handle coherency.

## U-Boot 6.8.1.4 Changes

* Use pfuse correctly.
* Updated FEMAC driver for X9/XLF.

## U-Boot 6.8.1.3 Changes

* Display the version of the monitor.
* Updated L3 cache functions (for aarch64).
* MDIO access.
* Updated system memory controller to match the RTE.

## U-Boot 6.8.1.2 Changes

* Added Lionfish (XLF) support in simulation.
* Support the X9 memory controller in X9 emulation.
* Link in the secure monitor from ARM Trusted Firmware (bl31).

## U-Boot 6.8.1.1 Changes

* Ported 5500 changes from lsi-v2013.01.01 to the latest.
* Initial support for 5600 simulation.

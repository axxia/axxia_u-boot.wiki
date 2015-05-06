# Changes in the axxia-dev Branch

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

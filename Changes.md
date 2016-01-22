# Changes in the axxia-dev Branch

## u-boot_v2015.10_axxia_1.8

* Use the correct physical address for GPIO on 5600.

## u-boot_v2015.10_axxia_1.7

* Update the SPI driver so that the new DMA functionality doesn't
  break the sspi command.
* Remove the 5500 EIOA driver.
* For PCIe SerDes configuration, disable LTSSM enable before releasing
  the PEI0 from reset.
* Fix axi2ser addressing for 5600 and Lionfish.

## u-boot_v2015.10_axxia_1.6

* Update system memory init code to match the latest from the RTE.
* Run the system memory init code in 5600 simulation.

## u-boot_v2015.10_axxia_1.5

* Updated support for PCIe/SRIO/SATA SerDes configuration, X9 simulation.
* Support for X9/XLF system memory initialization.

## u-boot_v2015.10_axxia_1.4

* Updated the NCR code to handle the X9 and XLF SerDes/PHYs.
* I2C support in simulation.
* USB Support in X9 simulation.
* Add the SBB command.

## u-boot_v2015.10_axxia_1.3

* Support for PCIe in X9 simulation.
* Enable networking in simulation.
* Cleanup and consolidation.

## u-boot_v2015.10_axxia_1.2

* Updated to the final v2015.10.

## u-boot_v2015.10_axxia_1.1

* Initial port of the Axxia U-Boot changes to the latest U-Boot,
  v2015.10-rc4.

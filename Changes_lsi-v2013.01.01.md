# Changes in the lsi-v2013.01.01 Branch

## U-Boot 5.8.1.23 Changes

Added PCIe enumeration support. See comments in U-Boot SPL parameters
file for board specific PCIe/SRIO SerDes lane configuration. Note that
this is an early access engineering drop of this feature. Only minimal
unit testing has been performed at the time of this release.

## U-Boot 5.8.1.22 Changes

* Update U-Boot SPL with simplified and improved DDR coarse write
  leveling algorithm.
* Modify U-Boot SPL to use simple read-only SSP/SPI driver for reading
  the U-Boot SPL parameter data prior to system memory initialization
  and having heap and stack support. Subsequent to system memory
  initialization the full function SSP/SPI driver is enabled and used.
* Resolve issue with U-Boot SPL not detecting certain SPI FLASH devices.

## U-Boot 5.8.1.21 Changes

Note that U-Boot 5.8.1.21 has only been tested with LSI Linux
7.8.1.14, based on Linux 3.4.43.

* Add EIOA driver support (ability to use EIOA ports for tftp and
  bootp services) to U-Boot. See "Using EIOA (55xx)" section of
  Readme\_lsi\ v2010.03 on lsigithub lsi\_axxia\_uboot_public wiki
  page.
* Add I2C support both U-Boot SPL and U-Boot.
* Add initial support for configuring the PCIe SerDes in x4 Gen-1 mode
  (Full PCIe root complex support is ongoing) to U-Boot SPL.
* Add support for "reset" command to U-Boot.
* Add full/standard U-Boot SPI driver support to U-Boot SPL.
* Fix ncr\_read for SYSMEM addresses >= 4 GB.

## U-Boot 5.8.1.20 Changes

* Increased PHY RX FIFO size to address RX FEMAC CRC/Alignment errors

## U-Boot 5.8.1.19 Changes

* Added U-Boot command support for ULPI PHY read/write

## U-Boot 5.8.1.18 Changes

* SMEM DDR configuration updates
  * Fix to course write leveling programming sequence
  * Fix for ECC byte lane read leveling
  * Fix for PHY configuration of WL_RANK value
* FEMAC driver fix
  * Added ARM barrier instruction in transmit path between writing
    packet data and updating the DMA head pointer register.
* Added USB support

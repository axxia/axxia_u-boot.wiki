# U-Boot 5.8.1.20 Changes

* Increased PHY RX FIFO size to address RX FEMAC CRC/Alignment errors

# U-Boot 5.8.1.19 Changes

* Added U-Boot command support for ULPI PHY read/write

# U-Boot 5.8.1.18 Changes

* SMEM DDR configuration updates
  * Fix to course write leveling programming sequence
  * Fix for ECC byte lane read leveling
  * Fix for PHY configuration of WL_RANK value
* FEMAC driver fix
  * Added ARM barrier instruction in transmit path between writing
    packet data and updating the DMA head pointer register.
* Added USB support

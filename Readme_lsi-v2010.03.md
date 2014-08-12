# Overview

LSI Axxia Systems use a 3 stage boot process to initialize the system
and allow an operating system to be loaded.

* The first stage is part of the asic and loads the 2nd stage into the
  asic's local memory.  If the secure boot feature is available, it
  will optionally verify and decrypt the 2nd stage before transferring
  control to it.  As the first stage is not based on U-Boot, and
  cannnot be modified, it is not discussed here.
* After control is transferred to the 2nd stage, system memory is
  initialized and the 3rd stage (also based on U-Boot) is loaded into
  it.

# Building

## Get the Source

Clone the LSI Axxia U-Boot repository as follows.

```text
$ git clone https://github.com/lsigithub/lsi\_axxia\_uboot\_public.git
$ cd lsi_axxia\_uboot\_public
$ git checkout --track -b lsi-v2010.03 origin/lsi-v2010.03
```

## Set Up the Environment

Add the tool binary directory to PATH and set CROSS\_COMPILE to the
tool prefix.  If using a tool chain that depends on libgcc.a, SYSROOT
should be set so that '${CROSS\_COMPILE}gcc --sysroot=${SYSROOT}
-print-libgcc-file-name' returns the full path to libgcc.a.

Set ARCH to either arm or powerpc.

Set the BOARD_TYPE to one of the following.

<dl>
	<dt><strong>ACP344xV2_stage2</strong></dt>
	<dd>2nd stage for 344xV2 targets.</dd>
	<dt><strong>ACP344xV2_stage3</strong></dt>
	<dd>3rd stage for 344xV2 targets.</dd>

	<dt><strong>ACP342xC_stage2</strong></dt>
	<dd>2nd stage for 342xC targets.</dd>
	<dt><strong>ACP342xC_stage3</strong></dt>
	<dd>3rd stage for 342xC targets.</dd>

	<dt><strong>ACP342xD_stage2</strong></dt>
	<dd>2nd stage for 342xD targets.</dd>
	<dt><strong>ACP342xD_stage3</strong></dt>
	<dd>3rd stage for 342xD targets.</dd>

	<dt><strong>AXM35xx_stage2</strong></dt>
	<dd>2nd stage for 35xx targets.</dd>
	<dt><strong>AXM35xx_stage3</strong></dt>
	<dd>3rd stage for 35xx targets.</dd>
</dl>

## Configure and Build

With the environment set up as above, configure and build as follows.

```text
make distclean ${BOARD\_TYPE}\_config
make
```

## Create the Images

### The 2nd Stage

This requires a parameter file, which is part of ther RTE.  Once the
RTE is available, the following will create a binary which includes
the 2nd stage (created above) and the parameters.

ncpBootMem -v 8 -a image -r prom <2nd stage binary> <parameters> <output>

Write <output> (created above) to offset 0 in serial flash.

### the 3rd stage

After "make" (above) u-boot.img is the 3rd stage.

## Update SPI Device 0 or 1

Put <output> (from above) at offset 0 and u-boot.img (from above) at
offset 0x200000 in SPI device 0.  Note that on devices with serial
eeprom instead of serial flash, the 3rd stage must be loaded from the
network, nand, or some larger SPI device.

There are two SPI devices, 0 and 1.  Device 0 will be used by the boot
rom to load the 2nd stage.  It is possible to switch the address of
the devices as follows.

### Galveston

SW1.11 [SPI/NAND FLASH boot selection]
Down = Primary
  Up = Backup

### Mission

Internal jumper (?).

### El Paso, Junction, or Progresso

SW12 [?]
Down = ?
  Up = ?

### Using the external or internal host, after loading the RTE,

```text
$ ncpBootMem -a write -r prom <the 2nd stage image created above>
$ ncpBootMem -a write -r prom -o 0x200000 <the 3rd stage image created above>
```

To write to the backup SPI device, add '-b' to the ncpBootMem options.

### At the U-Boot Prompt

Use tftp to get the 2nd stage image and binary parameters into memory.
Once that has been done, update SPI device 0 using the 'ssp' command.

```text
ACP2=> setenv autoload no ; dhcp
ACP2=> tftp 4000000 <binary parameter file on server>
ACP2=> tftp 4010000 <u-boot.bin, 2nd stage binary on server>
ACP2=> ssp w 0 4010000 0 1fc00
ACP2=> ssp w 0 4000000 1fc00 400
```

Note that this can be done at the 3rd stage prompt as well.

To write to the backup SPI devcie, change the device from 0 to 1, for
example, "ssp w 0 ..." would become "ssp w 1 ...".

If the boot fails after updating the 2nd stage, switch to the backup
SPI device.

## Enable the Internal Cores and L2s

```text
$ ncpWrite 0x18d.0.0x28 0xab
$ ncpWrite 0x18e.0.0x8 0
$ ncpWrite 0x18e.0.0x4 0
```

# The U-Boot Environment

Set up the U-Boot environment as follows.  'printenv' will display the
current environment and 'saveenv' will save the environment after any
changes.  Replace <your board's MAC address> with the MAC address of
your board.

```text
ACP2> setenv loads\_echo
ACP2> setenv bootdelay 5
ACP2> setenv baudrate 9600
ACP2> setenv loadaddr 4000000
ACP2> setenv initrd\_high 8000000
ACP2> setenv osmemory 0x100
ACP2> setenv osgroup0\_bootargs console=ttyS0 ip=dhcp root=/dev/nfs rw
ACP2> setenv mtdparts mtdparts=acp-nand:512K(2ndStage),512K(env-0),512K(env-1),2M(3rdStage),4M(linux),200M(linux_fs),-(unused)
ACP2> setenv fdt\_high 0xffffffff
ACP2> setenv ethaddr <your board's MAC address>
ACP2> setenv plb6\_hpc 0x1000
ACP2> setenv plb6\_paam 1
ACP2> setenv ad\_value 0x61
ACP2> setenv osgroup0 0x30000df1:0:0x100
```

# Boot Sequence

## Cold Start

After turning on the power, or a system/chip reset, this is what
happens.  Note that this assumes the target is in internal boot mode
and the boot target is ROM.

* All cores are enabled and start execution at 0xfffffffe, which is
  the last word in ROM.  Core 0 continues executing ROM code, all
  other cores are set to jump to offset 0 in system memory when an
  interrupt is received, and then put in the WFI state.
* Core 0 sets up the system enough to read SPI device 0 and access
  LCM, then reads 128K from offset 0 in SPI device 0 to offset 0 in
  LCM.  It then jumps to offset 0 in LCM.
* U-Boot (2nd stage) is executed by core 0 in LCM.  System memory is
  initialized and U-Boot (the 3rd stage) gets put in system memory at
  offset 0.  Core 0 jumps to offset 0 in system memory.
* U-Boot (3rd stage) is executed by core 0 in system memory.  After
  setting up spin tables, core 0 sends an IPI to all other cores that
  will be used by the system.  The other cores jump to offset 0 in
  system memory and are placed in a loop waiting for the OS to set the
  entry address in the spin table.  Core 0 loads the OS into system
  memory and jumps to the OS.
* The OS writes an address to the spin tables of the secondary cores.
  Once the secondary cores see the address change, they jump to it and
  enter the control of the OS.

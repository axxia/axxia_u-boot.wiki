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

## Update SPI Device 0

Put <output> (from above) at offset 0 and u-boot.img (from above) at
offset 0x200000.

Using the external host, after loading the RTE,

```text
$ ncpBootMem -a write -r prom <the 2nd stage image created above>
$ ncpBootMem -a write -r prom -o 0x200000 <the 3rd stage image created above>
```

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

# Overview

LSI Axxia Systems use a 3 stage boot process to initialize the system
and allow an operating system to be loaded.

1. The first stage is part of the asic and loads the Secondary Program
   Loader (SPL) into the asic's local memory.  If the secure boot
   feature is available, it will optionally verify and decrypt the SPL
   transferring control to it.  As the first stage is not based on
   U-Boot, and cannnot be modified, it is not discussed here.

2. After control is transferred to the SPL, system memory is
   initialized and U-Boot is loaded into it.

3. Once control is transferred to U-Boot, a prompt is available on uart0.

# Environment

It is assumed that a Linux host is used to build.

## Tools

Linaro, Mentor Graphics, Custom

## Branches

* lsi-v2010.03
* lsi-v2013.01.01

## Environment

In general, the usual U-Boot environment applies.

## Building

In both cases, add the tool binary directory to PATH and set
CROSS_COMPILE to the tool prefix.

Also set ARCH to either arm or powerpc.

### lsi-v2010.03

Set BOARD_TYPE to one of the following.

<dl>
	<dt><strong>ACP344xV2_stage2</strong></dt>
	<dd>2nd stage for 344xV2 targets.</dd>
	<dt><strong>ACP344xV2_stage3</strong></dt>
	<dd>3rd stage for 344xV2 targets.</dd>

	<dt><strong>ACP342xC_stage2</strong></dt>
	<dd>2nd stage for 342xC targets.</dd>
	<dt><strong>ACP342xC_stage3</strong></dt>
	<dd>3rd stage for 342xC targets.</dd>
</dl>

```text
make ${BOARD_TYPE}_config
make
```

u-boot.bin is the bootloader, either 2nd or 3rd stage based on
BOARD_TYPE.

### lsi-v2013.01.01

```text
make <board type>_config
make
```

Where <board type> is either axxia-55xx-emu, axxia-55xx, or axxia-342xC.

u-boot.bin is U-Boot.
spl/u-boot-spl.bin is the SPL.

## Modifying

## Loading Linux

# Glossary

<dl>
	<dt>
		<strong>SPL</strong>
	</dt>
	<dd>
		Secondary Program Loader. In 4.x.x.x version, this was known
        as the 2nd stage.
	</dd>
</dl>

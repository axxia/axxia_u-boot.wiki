# Overview

LSI Axxia Systems use a 3 stage boot process to initialize the system
and allow an operating system to be loaded.

1. The first stage is part of the asic and loads the Secondary Program
   Loader (SPL) into the asic's local memory.  If the secure boot
   feature is available, it will optionally verify and decrypt the SPL
   before transferring control to it.  As the first stage is not based
   on U-Boot, and cannnot be modified, it is not discussed here.

2. After control is transferred to the SPL, system memory is
   initialized and U-Boot is loaded into it.

3. Once control is transferred to U-Boot, a prompt is available on uart0.

# Environment

It is assumed that a Linux host is used to build.

## Tools

Linaro, Mentor Graphics, or Custom tools can be used.

## Environment

```text
setenv ad_value 0x61
setenv baudrate 115200
setenv bootargs root=/dev/nfs rw mem=1024M console=ttyAMA0 ip=dhcp
setenv bootcmd dhcp ; bootm
setenv bootdelay 5
setenv bootm_high 0x20000000
setenv bootm_low 0x10000000
setenv ethact LSI_FEMAC
setenv ethaddr <board's MAC address>
setenv fdt_high 0xffffffff
setenv loadaddr 4000000
```

## Building

Add the tool binary directory to PATH and set CROSS_COMPILE to the tool prefix.

Also set ARCH to either arm or powerpc.

```text
make <board type>_config
make
```

Where <board type> is either axxia-55xx-emu, axxia-55xx, axxia-25xx,
axxia-342xC, axxia-342xD, or axxia-344x.

u-boot.bin is U-Boot.
spl/u-boot-spl.bin is the SPL.

## Modifying

## Booting the System

### 55xx Emulation

#### From U-Boot (no SPL)

1. Load the images, or reset the images with 'ncpBoardInit -r'.
2. Update the tftp server with the desired Linux kernel image.
3. armgo <u-boot.bin>

#### From the bootROM

1. 1. and 2. above.
2. ncpBootMem -a write -r prom -o 0 <u-boot-spl.bin>
3. ncpBootMem -a write -r parameters <ASCII parameter file>
4. ncpBootMem -a write -r prom -o 1048576 <u-boot.bin>
5. armgo -m ROM -b

### 344x, 342xC, 342xD, and 25xx

1. ncpBootMem -c 34xx -r stage2 -a write <u-boot-spl.bin>
2. ncpBootMem -c 34xx -r parameters -a write <ASCII parameter file>
3. flash_eraseall /dev/mtd3
4. nandwrite -p /dev/mtd3 <u-boot.bin>

## New Systems or Systems that Won't Boot

### Using the External Host in External Boot Mode (All)

#### 55xx

#### 344x, 342xC, 342xD, and 25xx

### Using the External Host to Update Serial Flash (55xx Only)

If U-Boot is in serial flash, 55xx, the SPL and U-Boot can be
written to serial flash from the external host.  First load the RTE on
the external host.

1. ncpBootMem -a write -r prom -o 0 <u-boot-spl.bin>
3. ncpBootMem -a write -r parameters <ASCII parameter file>
4. ncpBootMem -a write -r prom -o 1048576 <u-boot.bin>

### Using RISCWatch (344x, 342xC, 342xD, and 25xx)

If it isn't possible to load the RTE, either on an external host or
using the internal cores, it is possible to use RISCWatch to update
the serial EEPROM.  To do this, create a binary version of the
parameter file as follows.

```text
$ ncpBootMem -a image -r parameters <ASCII parameter file> <binary parameter file>
```

To do this, get the latest RISCWatch package, and cd to the
lsi_riscwatch directory.  In that directory, do the following.

```text
$ mkdir bringup
$ cp <u-boot-spl.bin> bringup/bootloader
$ cp <binary parameter file> bringup/parameters
$ ./rw -m jtag -t none -a <344x, 342x, or 25xx> <ip address>[:<port>]
```

Then, from the RISCWatch command prompt, enter "exec
jtag/bringup.cmd".  This should boot the system to the U-Boot prompt.

With the SPL binary in memory at $(loadaddr), update the SPL as follows.

```text
ACP3=> ssp write $(loadaddr) 0 20000
```

With the U-Boot binary in memory at $(loadaddr), update U-Boot as follows.

```text
ACP3=> nand erase 180000 200000
ACP3=> nand write $(loadaddr) 180000 200000
```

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

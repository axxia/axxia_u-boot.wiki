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

# Local Builds and Modifications

## Build Environment

It is assumed that a Linux host is used to build and that tools are
avilable to target either PowerPC 476 or ARM A15.

The cross compilation tools, mentioned above, should be in the PATH
and CROSS_COMPILE should contain the proper prefix.  ARCH should be
either arm or powerpc as appropriate.

## A Clone of the LSI U-Boot Repository

To get a local copy of the LSI U-Boot source tree, do the following.

```text
$ git clone https://github.com/lsigithub/lsi_axxia_uboot_public.git
$ cd lsi_axxia_uboot_public
$ git checkout --track -b lsi-v2013.01.01 origin/lsi-v2013.01.01
```

When updates or available,

```text
$ git checkout lsi-v2013.01.01
$ git pull
```

### Specific Releases [Optional]

If you want a previously released version of LSI U-Boot, based on a
commit or a tag, do the following.

#### Determine the Tag Name or Commit Number

To list the available tags,

```text
$ git tag | grep lsi
```

To list commits.

```text
git log
```

#### Create the Branch

To create a branch based on a tag or commit, do the following.

```text
$ git checkout lsi-v2013.01.01
$ git branch <name of the new branch> <tag name OR commit number>
$ git checkout <name of the new branch>
```

## Build

```text
make <board type>_config
make
```

Where <board type> is either axxia-55xx-emu, axxia-55xx, axxia-25xx,
axxia-342xC, axxia-342xD, or axxia-344x.

u-boot.bin is U-Boot.
spl/u-boot-spl.bin is the SPL.

# Booting the System

## U-Boot Environment

Following is an example U-Boot environment that is used by LSI to
verify U-Boot releases.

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

## 55xx Emulation

### From U-Boot (no SPL)

1. Load the images, or reset the images with 'ncpBoardInit -r'.
2. Update the tftp server with the desired Linux kernel image.
3. armgo <u-boot.bin>

### From the bootROM

1. 1. and 2. above.
2. ncpBootMem -a write -r prom -o 0 <u-boot-spl.bin>
3. ncpBootMem -a write -r parameters <ASCII parameter file>
4. ncpBootMem -a write -r prom -o 1048576 <u-boot.bin>
5. armgo -m ROM -b

## 344x, 342xC, 342xD, and 25xx

1. ncpBootMem -c 34xx -r stage2 -a write <u-boot-spl.bin>
2. ncpBootMem -c 34xx -r parameters -a write <ASCII parameter file>
3. flash_eraseall /dev/mtd3
4. nandwrite -p /dev/mtd3 <u-boot.bin>

# Using EIOA (55xx)

U-Boot can use Ethernet ports in EIOA for network connectivity. Any of
the GMAC and XGMAC ports can be used. Following speeds are supported -
GMAC: 10M/100M Half/Full, 1G. XGMAC: 10G.

## U-boot Environment

U-boot environment to setup gmac18 to 1G.

```text
setenv ethact LSI_EIOA
setenv eioaport gmac18
setenv macspeed 1G
setenv phymedia fiber
```

## Possible Values
### eioaport

```text
gmac[0-4,16-20,32,33,48,49,64,65,80,81,96,97,112,113].
xgmac[0,1,16,17,32,33,48,49,64,65,80,81,96,97,112,113].

rx-gmac, rx-xgmac: All ports are configured with same macspeed and phymedia.
The first port that receives the packet is used for further communication.
```

### macspeed

```text
10MH, 10MF, 100MH, 100MF, 1G, 10G
```

### phymedia

```text
fiber
```

# Updating U-Boot

## Using the RTE (external or internal host)

## Using U-Boot

To update the SPL, parameters, and U-Boot using U-Boot, stop at the
U-Boot prompt and do the following.

```text
=> sf probe 0
=> sf erase 0 40000
<copy the SPL binary into memory at $(loadaddr)>
=> sf write $(loadaddr) 0 40000
=> sf erase 40000 10000
<copy the binary parameter file into memory at $(loadaddr)>
=> sf write $(loadaddr) 40000 10000
=> sf erase 100000 200000
<copy the U-Boot binary into memory at $(loadaddr)>
=> sf write $(loadaddr) 100000 200000
```

# Setting up New Systems or Restoring Systems that Won't Boot

## Using the External Host in External Boot Mode (All)

### 55xx

### 344x, 342xC, 342xD, and 25xx

## Using the External Host to Update Serial Flash (55xx Only)

If U-Boot is in serial flash, 55xx, the SPL and U-Boot can be
written to serial flash from the external host.  First load the RTE on
the external host.

1. ncpBootMem -a write -r prom -o 0 <u-boot-spl.bin>
3. ncpBootMem -a write -r parameters <ASCII parameter file>
4. ncpBootMem -a write -r prom -o 1048576 <u-boot.bin>

## Using RISCWatch (344x, 342xC, 342xD)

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
c`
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

# Switching Between Older and New LSI U-Boot Packages

If a system won't boot, see "Setting up New Systems or Restoring
Systems that Won't Boot" above.  Otherwise, here are some basics.

Note that this only applies to 3448, 3421, and 2500 systems.  As the
v2010.03 version of U-Boot was never ported to 5500.

First some basics.  Note that this is how LSI handles things, and may
be very different if U-boot has been customized.

1. SPI devices (either serial eeprom or serial flash) are only
   available at the 2nd/3rd stage prompt (lsi-v2010.03) or U-Boot
   (lsi-v2013.01.01).
2. nand flash is accessible from the 2nd and 3rd stage (lsi-v2010.03)
   and U-Boot (lsi-v2013.01.01) prompts and Linux (if you have the
   mtd-utils in the Linux root file system).
3. The 2nd stage (lsi-v2010.03) or SPL (lsi-v2013.01.01) binary must
   be in serial eeprom or serial flash from offset 0, 127 Kb (0x1fc00
   bytes).
4. The 3rd stage (lsi-v2010.03) or U-Boot (lsi-v2013.01.01) is in nand
   flash at 0x180000 for 0x200000 bytes.

## From LSI U-Boot Packages based on lsi-v2010.03 to lsi-v2013.01.01

In this case, u-boot-spl.bin is the SPL build and u-boot.bin is U-Boot.

From the 2nd or 3rd stage prompt.

```text
<put u-boot-spl.bin in system memory at $(loadaddr)>
ssp w 0 $(loadaddr) 0 1fc00
<put the binary parameter file in system memory at $(loadaddr)>
ssp w 0 $(loadaddr) 1fc00 400
<put u-boot.bin in system memory at $(loadaddr)>
nand erase 180000 200000
nand write $(loadaddr) 180000 200000
```

The last two commands could be executed at the Linux prompt as well.
After everything except the last three lines above, boot Linux and do
the following.

```text
flash_eraseall /dev/mtd3
nandwrite -p /dev/mtd3 <full path to u-boot.bin>
```

## From LSI U-Boot Packages based on lsi-v2013.01.01 to lsi-v2010.03

In this case, u-boot.bin is the 2nd stage and u-boot.img is the
mkimage image containing the 3rd stage binary.

From the U-Boot prompt.

```text
<put u-boot.bin in system memory at $(loadaddr)>
ssp w 0 $(loadaddr) 0 1fc00
<put the binary parameter file in system memory at $(loadaddr)>
ssp w 0 $(loadaddr) 1fc00 400
<put u-boot.img in system memory at $(loadaddr)>
nand erase 180000 200000
nand write $(loadaddr) 180000 200000
```

The last two commands could be executed at the Linux prompt as well.
After everything except the last three lines above, boot Linux and do
the following.

```text
flash_eraseall /dev/mtd3
nandwrite -p /dev/mtd3 <full path to u-boot.img>
```

# Parameters and the U-Boot Environment

Unless mentioned here, there are no changes to the meaning of U-Boot
environment variables.  U-Boot documentation is avaible at
http://www.denx.de/wiki/U-Boot/Documentation.  Not all compile time
options are enabled, and the list of enabled options varies by target,
board, and instance.

Some input is required by the SPL to, for example, set the voltage,
clocks, initialize system memory, etc.  All such input is stored in a
parameter file.  The parameter file is generated by the ASE.  It is
stored in serial flash.

In some cases, baud rate for example, there are compile time settings,
a parameter, and an environment setting.  When that is the case, the
following sequence and precedence holds.  Until the parameter file is
available, the compile time setting is used.  Once the parameter file
is available, the value in it us used.  Finally, if the environment
contains a setting, that is used.

## Baud Rate

In the header file for each target, CONFIG\_BAUDRATE sets the initial
baud rate used by the SPL.  If there are errors reading the parameter
file, they will be sent to the console at this speed.

If the baud rate parameter value is 0x80000000, indicating that there
should be no change, nothing will change, otherwise, the baud rate
will be changed to the value indicated.

Since it is possible to start the boot process with U-Boot, skipping
the SPL, U-Boot will follow the same sequence.  It will begin with
CONFIG\_BAUDRATE, read the parameter file and switch to it.

Finally, there is the U-Boot environment.  Note that once "baudrate"
is set, it cannot be deleted.  If "baudrate" is set, U-Boot will use
that value once the environment is available.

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

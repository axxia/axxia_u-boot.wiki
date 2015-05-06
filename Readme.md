# Overview

Axxia Systems use a 3 stage boot process to initialize the system and
allow an operating system to be loaded.

1. The first stage is part of the asic and loads the Secondary Program
   Loader (SPL) into the asic's local memory.  If the secure boot
   feature is available, it will optionally verify and decrypt the SPL
   before transferring control to it.  If the redundant boot feature
   is enabled (not available on 5500), the SPL image to load will be
   selected based on the sequence number of the available images and
   the cause of the last reset.  As the first stage is not based on
   U-Boot, and cannnot be modified, it is not discussed here.  In the
   X9 or XLF simulation environment, a binary of the bootrom will be
   provided.

2. After control is transferred to the SPL, system memory is
   initialized and U-Boot is loaded into system memory.

3. Once control is transferred to U-Boot, a prompt is available on uart0.

Note that redundant boot, secure boot, and the U-Boot prompt, are not
available in simulation.

# Local Builds and Modifications

## Build Environment

It is assumed that a Linux host is used to build and that tools are
avilable to target aarch32 (5500) or aarch64 (X9 or XLF).

The cross compilation tools, mentioned above, should be in the PATH
and CROSS_COMPILE should contain the proper prefix.  SYSROOT should
point to the tools sysroot for arm if required by the tools.  ARCH
should be set to arm for 5500 or arm64 for X9 or XLF.

When building for X9 or XLF, the secure moniotor from the Axxia ARM
trusest firmware repository
(https://github.com/lsigithub/arm-trusted-firmware_public.git) is
required.  To build it, see the wiki for that repository.

## A Clone of the Axxia U-Boot Repository

To get a local copy of the Axxia U-Boot source tree, do the following.
Use axxia-dev X9, or XLF, and lsi-v2013.01.01 for 5500.

```text
$ git clone https://github.com/lsigithub/lsi_axxia_uboot_public.git
$ cd lsi_axxia_uboot_public
$ git checkout --track -b lsi-v2013.01.01 origin/lsi-v2013.01.01
$ git checkout --track -b axxia-dev origin/axxia-dev
```

When updates or available,

```text
$ git checkout lsi-v2013.01.01
$ git pull
```

or

```text
$ git checkout axxia-dev
$ git pull
```

### Specific Releases [Optional]

If you want a previously released version of Axxia U-Boot, based on a
commit or a tag, do the following.

#### Determine the Tag Name or Commit Number

To list the available tags,

```text
$ git tag | egrep '(lsi|axxia)'
```

To list commits.

```text
git log
```

#### Create the Branch

To create a branch based on a tag or commit, do the following.

```text
$ git checkout lsi-v2013.01.01
```

for 5500 or

```text
$ git checkout axxia-dev
```

for X9 or XLF.  Then,

```text
$ git checkout -b <name of the new branch> <tag name OR commit number>
```

## Build

```text
make <board type>_config
```

For X9 or XLF, copy bl31.o (created above) to the spl directory.

```text
make
./tools/mkimage -A arm -T firmware -C none -a 0 -e 0 -n XLOADER \
    -d spl/u-boot-spl.bin spl/u-boot-spl.img
```

Where <board type> is either axxia-55xx-sim, axxia-55xx-emu, or
axxia-55xx for the lsi-v2013.01.01 branch.  On the axxia-dev branch,
use axm56xx\_sim\_config. axm56xx\_emu\_config, axmXlf\_sim\_config,
or axmXlf\_emu\_config.

u-boot.bin or u-boot.img is U-Boot. spl/u-boot-spl.img or
spl/u-boot-spl.bin is the SPL.

Note that for X9 and XLF, u-boot-spl.img; for 5500, use u-boot-spl.bin.

# Updating the SPL and U-Boot

## Simulation

The SPL is not used in 5500 simulation, simply copy u-boot.bin to the
simulation directory.  If the topology file specifies a name other
than u-boot.bin, rename it.

For X9 or XLF, copy u-boot-spl.img and u-boot.bin to the simulation
directory.

## Emulation or Hardware

### Using the External Host to Update Serial Flash

The SPL and U-Boot can be written to serial flash from the external
host.  First load the RTE on the external host, then do the following for 5500.

```text
ncpBootMem -a write -r prom -o 0 <u-boot-spl.bin>
ncpBootMem -a write -r prom -o 0x40000 <binary parameter file>
ncpBootMem -a write -r prom -o 0x100000 <u-boot.bin or u-boot.img>
```

For X9 or XLF,

```text
ncpBootMem -a write -r prom -o 0 <u-boot-spl.img>
ncpBootMem -a write -r prom -o 0x80000 <binary parameter file>
ncpBootMem -a write -r prom -o 0x100000 <u-boot.bin or u-boot.img>
```

### Using U-Boot

If you can get to the U-Boot prompt, update the SPL, parameters, and
U-Boot as follows.  Note that getting images into memory could be
accomplished using the network interface (dhcp, tftp), an external
host, or a JTAG debugger.  For 5500.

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

For X9 or XLF.

```text
=> sf probe 0
=> sf erase 0 40000
<copy the SPL image into memory at $(loadaddr)>
=> sf write $(loadaddr) 0 40000
=> sf erase 80000 10000
<copy the binary parameter file into memory at $(loadaddr)>
=> sf write $(loadaddr) 80000 10000
=> sf erase 100000 200000
<copy the U-Boot binary into memory at $(loadaddr)>
=> sf write $(loadaddr) 100000 200000
```

### Using DS-5

For new systems, or systems that will not get to the U-Boot prompt, it
is possible to use the ARM DS-5 debugger.  The steps are as follows.
Note that this is only available for 5500 at present; support for X9
and XLF will be added when hardware is avaialable.

1. Erase at least the first sector of serial flash.
2. Reset the system.
3. Using a suitable target configuration in DS-5, connect and stop the
   core.
4. Copy spl/u-boot-spl, spl/u-boot.spl.bin, and u-boot.bin to the DS-5
   workspace.
5. Import the following script into DS-5 and run it.

```text
restore "u-boot-spl.bin" binary S:0x20000000
set var $pc = 0x20000000
file "u-boot-spl"
restore "parameters" binary S:0x2003f000
hbreak -p spl_spi_load_image
continue
wait
delete 1
set var $pc = reset_cpu_fabric
restore "u-boot.bin" binary S:0x40000000
continue
```

After running the script, stop at the U-Boot prompt on UART0 and
update the SPL and U-Boot as described above.

# Booting a Linux Image

Creating a Linux image for 5500 is described in the
lsi\_axxia\_yocto\_public\_3.10 wiki, "Non-Yocto Build Instructions"
[https://github.com/lsigithub/lsi_axxia_yocto_public_3.10/wiki/NonYoctoBuildInstructions].

For X9 or XLF, use the build instructions at
[https://github.com/lsigithub/linux_public/wiki].

Put linux.fit, from the above, in memory at the load address.  In
simulation, linux.fit should only contain the Linux kernel.  For
emulation or hardware, linux.fit should contain the Linux kernel and
the device tree.  In simulation, copy the device tree binary to the
simulation directory.  This can be accomplished using the network, a
copy from serial flash, etc.  It is possible to use the data path
instead of the FEMAC as a network interface.  This is described below
in "Using EIOA as a Network Interface".

Once linux.fit is in memory, "bootm $(loadaddr)" will start Linux.

# Appendices

## Parameters and the U-Boot Environment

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

### Baud Rate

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

### A Sample U-Boot Environment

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

## Using EIOA as a Network Interface

U-Boot can use Ethernet ports in EIOA for network connectivity. Any of
the GMAC and XGMAC ports can be used. Following speeds are supported -
GMAC: 10M/100M Half/Full, 1G. XGMAC: 10G.

### U-boot Environment

U-boot environment to setup gmac18 to 1G.

```text
setenv ethact LSI_EIOA
setenv eioaport gmac18
setenv macspeed 1G
setenv phymedia fiber
```

### Possible Values
#### eioaport

```text
gmac[0-4,16-20,32,33,48,49,64,65,80,81,96,97,112,113].
xgmac[0,1,16,17,32,33,48,49,64,65,80,81,96,97,112,113].

rx-gmac, rx-xgmac: All ports are configured with same macspeed and phymedia.
The first port that receives the packet is used for further communication.
```

#### macspeed

```text
10MH, 10MF, 100MH, 100MF, 1G, 10G.
When variable is not defined, auto negotiation is used.
```

#### phymedia

```text
fiber, copper
```
#### phy_address

```text
Value of phy address when phymedia is copper.
```
#### ad_value

```text
Bits 5-8 of MII register 4 will be set to this value when phymedia is copper and auto negotiation is used.
```
#### ge_ad_value

```text
Bits 8,9 of MII register 9 will be set to this value when phymedia is copper and auto negotiation is used.
```

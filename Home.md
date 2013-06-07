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

# History


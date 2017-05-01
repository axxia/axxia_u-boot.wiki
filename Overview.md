# Overview

This repository contains the port of U-Boot to Axxia.  Different
versions of U-Boot are used for different targets as follows.

* For 3000, v2010.03 is used.
* For 5500, v2013.01.01 is used.
* For 5600 and 6700, v2015.10 is used.

## Branches

The master branch is a duplicate of the master branch in the U-Boot
repository at http://git.denx.de/u-boot.git.

* For 3000, use the lsi-v2010.03 branch.
* For 5500, use the lsi-v2013.01.01 branch.
* For 5600 and 6700, use the axxia-dev branch.

Occasionally, some of the branches get renamed or recreated to clean
up the commit history.  This makes it impossible to update clones.
When this happens, existing clones can no longer be used.  An attempt
is made to communicate this, but because there is no connection
between clones and the repository, it is not possible to be sure
everyone gets notified.  If 'git pull' fails, try a fresh clone.

For 5600 and 6700 releases through u-boot_v2015.10_axxia_1.56, use

    axxia-dev_u-boot_v2015.10_axxia_1.56

For releases after u-boot_v2015.10_axxia_1.56 through
u-boot_v2015.10_axxia_1.58, use

    axxia-dev_u-boot_v2015.10_axxia_1.58

After that, use

    axxia-dev

## Further Information

For each branch, there are separate readme and changes documents.  See
those for details.

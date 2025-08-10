Documentation:
https://live-team.pages.debian.net/live-manual/html/live-manual/index.en.html


# live-build (lb) general theory
`live-build` is a tool used for creating Live images in Debian.

A Live image is a version of the operating system that loads directly from a
medium (such as a USB flash drive or DVD) without the need for installation on a
hard disk. This allows users to test the system, perform recovery or
diagnostics, and use it as a portable operating system. Live images are useful
for demonstrations and testing because changes to the system are not saved after
rebooting, unless special methods are used to save data.

Most Live images, including those created with `live-build`, provide the option
to install the operating system onto a hard disk.

When you boot from a Live image, you are usually offered an "Install" option,
which launches the installer. This allows you to test the operating system
without making changes to your current system, and then, if it suits you,
install it on your computer. The installation process from a Live image is
usually very similar to the standard installation process for the distribution.


# live-build (lb) configuration
```
#!/bin/sh

set -e

lb config noauto \
	--updates "false" \
	--security "false" \
	--architecture "amd64" \
	--cache-packages "false" \
	--distribution "bookworm" \
	--mirror-binary "http://deb.debian.org/debian/" \
	--mirror-bootstrap "http://deb.debian.org/debian/" \
	--archive-areas "main contrib non-free non-free-firmware" \
	--image-name "rename-it" \
	--iso-application "KoruX" \
	--iso-publisher "KoruX GNU/Linux" \
	--iso-volume "KoruX 0.01 Xfce amd64" \
	--bootloaders "grub-pc grub-efi" \
	--bootappend-live "boot=live components quiet username=user hostname=live-korux" \
	"${@}"
```

This command sets up the environment for creating a Debian live image using the
`live-build` tool. A brief breakdown:

```--updates "false"```: Do not include updates from the updates repository.

```--security "false"```: Do not include security updates.

```--architecture "amd64"```: Specifies the architecture for the live image (amd64 in this case).

```--cache-packages "false"```: Do not cache downloaded packages.

```--distribution "bookworm"```: Specifies the Debian distribution to use (bookworm in this case).

```--mirror-binary "http://deb.debian.org/debian/"```: Specifies the mirror for binary packages.

```--mirror-bootstrap "http://deb.debian.org/debian/"```: Specifies the mirror for bootstrap packages.

```--archive-areas "main contrib non-free non-free-firmware"```: Specifies which package archive sections to include.

```--image-name "rename-it"```: Specifies the name of the output image.

```--iso-application "KoruX"```: Specifies the name of the application for the ISO.

```--iso-publisher "KoruX GNU/Linux"```: Specifies the publisher for the ISO.

```--iso-volume "KoruX 0.01 Xfce amd64"```: Specifies the volume ID for the ISO.

```--bootloaders "grub-pc grub-efi"```: Specifies the bootloaders to include (GRUB for PC and EFI).

```--bootappend-live "boot=live components quiet username=user hostname=live-korux"```: Specifies additional boot parameters for the live system.


# Project structure
After starting the configuration, the project will contain the following files.
Breakdown:

Temporary files and directories (logs, intermediate results, etc.) necessary for
building the image:
- (d) .build

Contains automatically generated configuration files. These files, such as
`auto/config`, can be used to re-execute the `live-build` configuration with the
same parameters without having to enter them manually each time:
- (d) auto

This directory is intended for storing custom scripts that can be executed at
various points in the build process:
- (d) local/bin

Used for storing configuration files and settings that determine how the live
image (Live CD/USB) will be built using `lb`:
- (d) config

Configuration for APT, such as preference files, package sources, APT
priorities, etc.:
- (d) config/apt

Personal repositories, mirrors, or just sets of deb-packages that can be used
without accessing external repositories:
- (d) config/archives

Configurations for bootloaders, such as GRUB:
- (d) config/bootloaders

Configuration of the Debian installer if it is included in the image:
- (d) config/debian-installer

Scripts that are executed at various stages of the build process:
- (d) config/hooks

Hooks in this directory are executed in the live system, that is, after the
system has booted in live mode. This can be useful for configurations that
should only be applied in live mode and are not required in the installed
system.
  - (d) config/hooks/live

Hooks in this directory are executed during the image build, most often in the
chroot environment. This means they affect the system that will be packaged into
the image, and their changes will be present both in the live system and in the
installed system if the image is used for installation.
  - (d) config/hooks/normal

Sequence of hook execution:
You can use numerical prefixes in the filenames of hooks to specify the order in
which they are executed. For example, `0010-setup.hook.chroot`,
`0020-install-packages.hook.chroot`, etc. If multiple hooks have the same
numerical prefix, they will be executed in alphabetical order of their names.

Additional files to be included in the image are placed in the ```config/includes.*``` subdirectories:

Files are copied into the chroot after packages are installed and override files provided by packages:
- (d) config/includes.chroot_after_packages

Files are copied into the chroot before packages are installed and may be overwritten by packages:
- (d) config/includes.chroot_before_packages

Lists of packages to be installed in the image. For example, `live.list.chroot`
contains packages for the live system:
- (d) config/package-lists

Directory for adding local deb packages that need to be installed:
- (d) config/packages

Preseed files for automatic configuration of the Debian installer:
- (d) config/preseed

Settings and files for the root filesystem:
- (d) config/rootfs

Settings related to the final binary image, such as bootloader parameters:
- (f) config/binary

Parameters and scripts used in the initial stage of creating the base system:
- (f) config/bootstrap

Settings and scripts applied in the chroot environment during the build:
- (f) config/chroot

General settings for all stages of the build:
- (f) config/common

Source configuration files for creating the source code of the image:
- (f) config/source


# How images are built in Debian
For example, the `debian-live-12.9.0-amd64-xfce.iso` image from
https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/

It is evident that the author of the build uses the script `rebuild.sh` from
https://salsa.debian.org/live-team/live-build

```
$ git clone https://salsa.debian.org/live-team/live-build
$ cd test
$ ./rebuild.sh --configuration xfce --debian-version bookworm
```
The ISO image build will begin in the current directory.
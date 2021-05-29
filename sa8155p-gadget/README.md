# SA8155P Automotive Development Platform Gadget Snap

This repository contains the Ubuntu Core gadget snap for the SA8155P Automotive Development Platform

## Gadget Snaps

Gadget snaps are a special type of snaps that contain device specific support
code and data. You can read more about them in the snapd wiki
https://github.com/snapcore/snapd/wiki/Gadget-snap

## Building
To build the gadget snap locally please use `snapcraft`.

Build has to be supplied with additional build dependencies. Those are provided
as env variables and can be either absolute path to local directory,
or git repository. Git repo can include `-b <branch name>` and other git parameters.
Compulsory evn variables:
 - SA8155P_GADGET_SNAP_BOOT_ASSETS: prebuilt boot assets
 - SA8155P_GADGET_SNAP_SECTOOLS: sectools

Optional env variables:
 - SA8155P_GADGET_SNAP_EDK2: override edk2 to use
 - SA8155P_GADGET_SNAP_HOOKS: custom hooks to be included

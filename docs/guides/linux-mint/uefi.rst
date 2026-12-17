Linux Mint (UEFI)
=================

.. |distribution| replace:: linuxmint

.. contents:: Contents
  :depth: 2
  :local:
  :backlinks: none

This guide can be used to install Linux Mint onto a single disk with or without ZFS encryption.

The end result will be a minimal Linux Mint installation without a desktop environment. You can install the Cinnamon
desktop with ``apt install mint-meta-cinnamon`` after completing the guide.

It assumes the following:

* Your system uses UEFI to boot
* Your system is x86_64
* You're mildly comfortable with ZFS, EFI and discovering system facts on your own (``lsblk``, ``dmesg``, ``gdisk``, ...)

Download the latest `Linux Mint 22.3 "Zena" ISO <https://linuxmint.com/download.php>`_, write it to a USB drive and
boot the live session in EFI mode. This guide targets Linux Mint 22.3, which is based on Ubuntu 24.04 LTS (Noble
Numbat).

.. include:: _include/live-environment.rst

.. include:: ../_include/define-env.rst

.. include:: ../_include/disk-preparation.rst

.. include:: ../_include/pool-creation.rst

.. include:: ../_include/create-filesystems.rst

.. include:: ../_include/update-devices.rst

.. include:: _include/distro-install-zena.rst

.. include:: _include/zfs-config.rst

.. include:: ../_include/zbm-setup.rst

.. include:: ../_include/setup-esp.rst

.. include:: _include/zbm-install.rst

.. include:: ../ubuntu/_include/efi-boot-method.rst

.. include:: ../_include/cleanup.rst

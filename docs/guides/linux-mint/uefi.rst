Linux Mint 22.3 Cinnamon (UEFI)
===============================

.. |distribution| replace:: linuxmint

.. contents:: Contents
  :depth: 2
  :local:
  :backlinks: none

This guide installs Linux Mint 22.3 Cinnamon onto a ZFS root filesystem using ZFSBootMenu. It builds the installed
system from the Noble package base and Linux Mint's Zena repositories, then installs Mint's Cinnamon meta-packages.
That produces a complete Mint desktop without installing the Live ISO's temporary session or installer.

The procedure targets a single x86_64 UEFI system. It assumes you are comfortable identifying disks and editing the
partitioning and ZFS commands to suit your hardware. It erases the selected disks. Back up any data you need first.

Download the official `Linux Mint 22.3 Cinnamon ISO <https://www.linuxmint.com/edition.php?id=326>`_, verify its
signature/checksum using the linked instructions, write it to USB and boot it in UEFI mode. The official ISO uses
Ubuntu Noble and the HWE kernel; 22.3 shipped with kernel 6.14. The kernel meta-package below follows Mint's supported
HWE stream as it receives updates.

This is a manual installation rather than a transcription of the graphical installer. The partitioning and ZFSBootMenu
steps are shared with the other guides; Mint-specific repositories, kernel, initramfs and desktop packages are set up
below. Secure Boot is an experimental configuration with ZFSBootMenu; read the
:doc:`Secure Boot notes </general/uefi-booting>` before enabling it.

.. include:: ../ubuntu/_include/live-environment.rst

.. include:: ../_include/define-env.rst

.. include:: ../_include/disk-preparation.rst

.. include:: ../_include/pool-creation.rst

.. include:: ../_include/create-filesystems.rst

.. include:: ../_include/update-devices.rst

Install Linux Mint
------------------

Bootstrap Ubuntu Noble, the base used by Linux Mint 22.3, then mount the EFI system partition in the target:

.. code-block:: bash

  debootstrap noble /mnt
  mkdir -p /mnt/boot/efi
  mkfs.vfat -F32 "$BOOT_DEVICE"
  mount "$BOOT_DEVICE" /mnt/boot/efi
  cp /etc/hostid /mnt/etc/hostid
  rm -f /mnt/etc/resolv.conf
  cp --dereference /etc/resolv.conf /mnt/etc/resolv.conf

Set up the official Ubuntu and Linux Mint repositories. Copy the Mint archive key from the Mint Live environment before
refreshing APT. The `linuxmint-keyring` package then keeps that keyring managed by APT.

.. code-block:: bash

  mkdir -p /mnt/usr/share/keyrings
  install -m 0644 /usr/share/keyrings/linuxmint-keyring.gpg /mnt/usr/share/keyrings/
  : > /mnt/etc/apt/sources.list

  cat > /mnt/etc/apt/sources.list.d/official-package-repositories.list <<'EOF'
  deb [signed-by=/usr/share/keyrings/linuxmint-keyring.gpg] https://packages.linuxmint.com zena main upstream import backport
  deb http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
  deb http://archive.ubuntu.com/ubuntu noble-updates main restricted universe multiverse
  deb http://archive.ubuntu.com/ubuntu noble-backports main restricted universe multiverse
  deb http://security.ubuntu.com/ubuntu noble-security main restricted universe multiverse
  EOF

Mount the chroot interfaces and enter the installed system:

.. code-block:: bash

  mount -t proc proc /mnt/proc
  mount -t sysfs sys /mnt/sys
  mount --rbind /dev /mnt/dev
  mount --make-rslave /mnt/dev
  chroot /mnt /bin/bash

Configure the hostname, locale, time zone and account. Replace the example hostname and username:

.. code-block:: bash

  echo 'YOURHOSTNAME' > /etc/hostname
  printf '127.0.1.1\tYOURHOSTNAME\n' >> /etc/hosts
  apt update
  apt full-upgrade
  apt install linuxmint-keyring
  apt install locales tzdata keyboard-configuration console-setup sudo
  dpkg-reconfigure locales tzdata keyboard-configuration console-setup
  adduser YOURUSERNAME
  usermod -aG sudo YOURUSERNAME

Install the supported kernel, ZFS integration and full Cinnamon desktop. ``mint-meta-core`` and ``mint-meta-cinnamon``
are Linux Mint's package groups for its base system and Cinnamon edition. They install the Mint settings, applications,
theme, session, display manager and desktop components as a maintained set. ``zfs-initramfs`` integrates ZFS with the
Mint/Ubuntu default initramfs-tools implementation, so this guide retains Mint's initramfs path rather than switching
to Dracut.

.. code-block:: bash

  apt install \
    linux-generic-hwe-24.04 linux-firmware \
    zfsutils-linux zfs-initramfs dosfstools \
    mint-meta-core mint-meta-cinnamon \
    lightdm slick-greeter \
    network-manager pipewire-audio pipewire-pulse wireplumber

If prompted to choose a display manager, select ``lightdm``. For Intel or AMD systems, the kernel and Mesa drivers
provide the normal accelerated graphics stack. For proprietary hardware drivers, use Mint's Driver Manager after the
first boot. On Intel or AMD CPUs, install the matching optional microcode package (``intel-microcode`` or
``amd64-microcode``) when appropriate.

Set up the ZFS root and initramfs:

.. code-block:: bash

  systemctl enable NetworkManager.service
  systemctl enable zfs.target zfs-import-cache zfs-mount zfs-import.target
  update-initramfs -u -k all

.. note::

  Mint 22.3's Cinnamon Live ISO manifest includes ``initramfs-tools`` and the 6.14 HWE kernel. The matching
  ``zfs-initramfs`` hook adds ZFS support to initramfs-tools images. Rebuild the initramfs after changing ZFS or kernel
  configuration. Kernel updates install new initramfs images automatically.

.. include:: ../_include/zbm-setup.rst

.. include:: ../_include/setup-esp.rst

.. include:: ../ubuntu/_include/zbm-install.rst

.. include:: ../ubuntu/_include/efi-boot-method.rst

.. include:: ../_include/cleanup.rst

After booting Mint, open **Driver Manager** if the system needs a proprietary graphics or wireless driver. Check the
Update Manager for updates, install them, then reboot. Cinnamon should start at the LightDM login screen; Network
Manager handles wired and wireless networking, and PipeWire provides desktop audio.

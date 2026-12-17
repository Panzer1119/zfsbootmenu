Linux Mint 27 Cinnamon (UEFI)
=============================

.. |distribution| replace:: linuxmint

.. contents:: Contents
  :depth: 2
  :local:
  :backlinks: none

This guide installs Linux Mint 27 “Adrien” Cinnamon onto a ZFS root filesystem using ZFSBootMenu. Mint 27 is based on
Ubuntu 26.04 “Resolute” and uses the Mint ``adrien`` repositories. Its `release notes
<https://linuxmint.com/rel_adrien_cinnamon_whatsnew.php>`_ identify the Resolute package base and Linux 7.0 kernel. The
Cinnamon meta-packages provide Mint's maintained desktop package set.

The procedure targets a single x86_64 UEFI system. It assumes you are comfortable identifying disks and editing the
partitioning and ZFS commands to suit your hardware. It erases the selected disks. Back up any data you need first.

Download the `Linux Mint 27 Cinnamon ISO <https://mirrors.edge.kernel.org/linuxmint/stable/27/linuxmint-27-cinnamon-64bit.iso>`_,
verify it using the signed checksums from the same directory and Mint's `image verification instructions
<https://linuxmint-installation-guide.readthedocs.io/en/latest/verify.html>`_, write it to USB and boot in UEFI mode.
Mint announced that the final ISOs were approved, and copies appeared on stable mirrors before the formal release post;
check the `Mint blog <https://blog.linuxmint.com/>`_ and the `Mint ISO tracker <https://community.linuxmint.com/iso/>`_
for the current release status and links. These details were current when this guide was written and may change as mirrors
and release pages are updated.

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

Bootstrap Ubuntu Resolute, the base used by Linux Mint 27, then mount the EFI system partition in the target:

.. code-block:: bash

  debootstrap resolute /mnt
  mkdir -p /mnt/boot/efi
  mkfs.vfat -F32 "$BOOT_DEVICE"
  mount "$BOOT_DEVICE" /mnt/boot/efi
  cp /etc/hostid /mnt/etc/hostid
  rm -f /mnt/etc/resolv.conf
  cp --dereference /etc/resolv.conf /mnt/etc/resolv.conf

Set up the official Ubuntu and Linux Mint repositories. Copy the Mint archive key from the Mint Live environment before
refreshing APT. The ``linuxmint-keyring`` package then keeps that keyring managed by APT.

.. code-block:: bash

  mkdir -p /mnt/usr/share/keyrings
  install -m 0644 /usr/share/keyrings/linuxmint-keyring.gpg /mnt/usr/share/keyrings/
  : > /mnt/etc/apt/sources.list

  cat > /mnt/etc/apt/sources.list.d/official-package-repositories.list <<'EOF'
  deb [signed-by=/usr/share/keyrings/linuxmint-keyring.gpg] https://packages.linuxmint.com adrien main upstream import backport
  deb http://archive.ubuntu.com/ubuntu resolute main restricted universe multiverse
  deb http://archive.ubuntu.com/ubuntu resolute-updates main restricted universe multiverse
  deb http://archive.ubuntu.com/ubuntu resolute-backports main restricted universe multiverse
  deb http://security.ubuntu.com/ubuntu resolute-security main restricted universe multiverse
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

Install the supported generic kernel, ZFS integration and full Cinnamon desktop. ``mint-meta-core`` and
``mint-meta-cinnamon`` are Mint's maintained package groups for its base system and Cinnamon edition. They install the
Mint settings, applications, theme, session, display manager and desktop components; both are present in the `Mint 27
package archive <https://fastly.linuxmint.io/pool/main/m/mint-meta/>`_.

.. code-block:: bash

  apt install \
    linux-generic linux-firmware \
    zfsutils-linux zfs-initramfs initramfs-tools dosfstools \
    mint-meta-core mint-meta-cinnamon \
    lightdm slick-greeter \
    network-manager pipewire-audio pipewire-pulse wireplumber

If prompted to choose a display manager, select ``lightdm``. For Intel or AMD systems, the kernel and Mesa drivers
provide the normal accelerated graphics stack. For proprietary hardware drivers, use Mint's Driver Manager after the
first boot. On Intel or AMD CPUs, install the matching optional microcode package (``intel-microcode`` or
``amd64-microcode``) when appropriate.

Enable networking and ZFS services, and generate initramfs images:

.. code-block:: bash

  systemctl enable NetworkManager.service
  systemctl enable zfs.target zfs-import-cache zfs-mount zfs-import.target
  update-initramfs -u -k all

.. note::

  This guide uses initramfs-tools with ``zfs-initramfs``. Ubuntu 26.04, the base for Mint 27, uses Dracut by default,
  but the `Mint Live Installer <https://github.com/linuxmint/live-installer/blob/master/usr/lib/live-installer/installer.py>`_
  rebuilds target images with ``update-initramfs`` and configures modules through ``/etc/initramfs-tools``. We could not
  find a published package manifest for the final Mint 27 Cinnamon Live ISO, so the exact generator in the Live session
  is uncertain; the package choice here follows Mint's installer behavior. It also supports the optional native ZFS
  encryption in this guide: Ubuntu's `Dracut transition notes
  <https://discourse.ubuntu.com/t/dracut-will-be-supported-in-ubuntu-25-04/56556>`_ list encrypted ZFS as unsupported
  by Dracut. The Ubuntu guide uses Dracut for its own target, but that is not a reason to use it for Mint.

  Mint 27 is a new release, and its repository and package set may continue to change. If a package is not found, first
  confirm that the ``adrien`` repository is enabled and current. The Mint meta-package names above are present in the
  Mint 27 package archive; their exact dependencies can evolve as Mint updates the desktop.

Rebuild initramfs images after changing ZFS or kernel configuration. Kernel updates should generate updated images
automatically.

.. include:: ../_include/zbm-setup.rst

.. include:: ../_include/setup-esp.rst

.. include:: ../ubuntu/_include/zbm-install.rst

.. include:: ../ubuntu/_include/efi-boot-method.rst

.. include:: ../_include/cleanup.rst

After booting Mint, open **Driver Manager** if the system needs a proprietary graphics or wireless driver. Check the
Update Manager for updates, install them, then reboot. Cinnamon should start at the LightDM login screen; Network
Manager handles wired and wireless networking, and PipeWire provides desktop audio.

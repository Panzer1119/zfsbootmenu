Install Linux Mint
------------------

Bootstrap the Ubuntu 24.04 base system used by Linux Mint 22.3:

.. code-block:: bash

  debootstrap noble /mnt

Copy files and the Linux Mint repository keyring into the new install:

.. code-block:: bash

  cp /etc/hostid /mnt/etc
  cp /etc/resolv.conf /mnt/etc
  install -D -m 0644 /etc/apt/trusted.gpg.d/linuxmint-keyring.gpg \
    /mnt/etc/apt/trusted.gpg.d/linuxmint-keyring.gpg

Chroot into the new OS
~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

  mount -t proc proc /mnt/proc
  mount -t sysfs sys /mnt/sys
  mount -B /dev /mnt/dev
  mount -t devpts pts /mnt/dev/pts
  chroot /mnt /bin/bash

Configure APT repositories
~~~~~~~~~~~~~~~~~~~~~~~~~~

Add the Linux Mint 22.3 and Ubuntu 24.04 repositories:

.. code-block:: bash

  cat <<EOF > /etc/apt/sources.list
  deb http://packages.linuxmint.com zena main upstream import backport
  deb http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
  deb http://archive.ubuntu.com/ubuntu noble-updates main restricted universe multiverse
  deb http://archive.ubuntu.com/ubuntu noble-backports main restricted universe multiverse
  deb http://security.ubuntu.com/ubuntu noble-security main restricted universe multiverse
  EOF

Basic Linux Mint Configuration
------------------------------

Set a hostname
~~~~~~~~~~~~~~

.. code-block:: bash

  echo 'YOURHOSTNAME' > /etc/hostname
  echo -e '127.0.1.1\tYOURHOSTNAME' >> /etc/hosts

Set a root password
~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

  passwd

Update the repository cache and system
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

  apt update
  apt install linuxmint-keyring
  apt upgrade

Install additional base packages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

  apt install --no-install-recommends linux-generic-hwe-24.04 locales keyboard-configuration console-setup

Configure packages to customize local and console properties
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

  dpkg-reconfigure locales tzdata keyboard-configuration console-setup

.. note::

  You should always enable the ``en_US.UTF-8`` locale because some programs require it.

.. seealso::

  A minimal debootstrap installation does not include the graphical desktop. To install the Cinnamon desktop after
  completing the rest of this guide, run ``apt install mint-meta-cinnamon``.

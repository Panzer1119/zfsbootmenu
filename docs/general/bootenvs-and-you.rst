Boot Environments and You: A Primer
===================================

ZFSBootMenu adapts to a wide range of system configurations by making as few assumptions about filesystem layout as
possible. When looking for Linux kernels to boot, the *only* requirements are that:

1. At least one ZFS pool be importable,
2. At least one ZFS filesystem on any importable pool have *either* the properties

   * ``mountpoint=/`` and **not** ``org.zfsbootmenu:active=off``, or
   * ``mountpoint=legacy`` and ``org.zfsbootmenu:active=on``

   For filesystems with ``mountpoint=/``, the property ``org.zfsbootmenu:active`` provides a means to opt **out** of
   scanning this filesystem for kernels. For filesystems with ``mountpoint=legacy``, ``org.zfsbootmenu:active`` provides
   a means to opt **in** to scanning this filesystem for kernels. Filesystems that do not satisfy these conditions are
   *never* touched by ZFSBootMenu.

3. At least one of the scanned ZFS filesystems contains a ``/boot`` subdirectory that contains at least one paired
   kernel and initramfs.

ZFSBootMenu will present a list of all ZFS filesystems that satisfy these constraints. Additionally, if any filesystem
provides more than one paired kernel and initramfs, it is possible to choose which kernel will be loaded should that
filesystem be selected for booting. (It is, of course, possible to automate the selection of a filesystem and kernel so
that ZFSBootMenu can boot a system without user intervention.)

Finding Kernels
---------------

Although it may be possible to compile a kernel with built-in ZFS support that would be capable of booting from a ZFS
root without an initramfs, this is not standard practice and would require considerable expertise. Consequently,
ZFSBootMenu requires that a kernel be matched with an initramfs image before it will attempt to boot the kernel.
ZFSBootMenu tries hard to identify matched pairs of kernels and initramfs images as installed by a wide range of Linux
distributions. As noted above, kernel and initramfs pairs are required to reside in a ``/boot`` subdirectory of ZFS
filesystem scanned by ZFSBootMenu. The kernel must begin with one of the following prefixes:

* vmlinuz
* vmlinux
* linux
* linuz
* kernel

After the prefix, the name of a kernel may be optionally followed by a hyphen (``-``) and an arbitrary string, which
ZFSBootMenu considers a *version* identifier.

ZFSBootMenu attempts to match one of several possible initramfs names for each kernel it identifies. Broadly, an
initramfs is paired with a kernel when its name matches one of four forms:

* ``initramfs-${label}${extension}``
* ``initramfs${extension}-${label}``
* ``initrd-${label}${extension}``
* ``initrd${extension}-${label}``

The value of ``${extension}`` may be empty or the text ``.img`` and may additionally be followed by one of several
common compression suffixes: ``gz``, ``bz2``, ``xz``, ``lzma``, ``lz4``, ``lzo``, or ``zstd``. The value of
``${label}`` is either:

* The full name of the kernel file with path components removed, *e.g.*, ``vmlinuz-5.15.9_1`` or ``linux-lts``; or
* The version part of a kernel file (if the kernel contains a version part):

  * For ``vmlinuz-5.15.9_1``, this is ``5.15.9_1``;
  * For ``linux-lts``, this is ``lts``.

ZFSBootMenu prefers the more specific label (the full kernel name) when it exists.

Boot Environments
-----------------

Internally, ZFSBootMenu does not understand the concept of a boot environment. When it finds a suitable kernel and
initramfs pair, it will load them and invoke ``kexec`` to jump into the chosen kernel. In fact, ZFSBootMenu doesn't even
require that a "root" filesystem be the real root that a kernel and initramfs will mount. It would be possible, for
example, to mount a ZFS filesystem at ``/kernels`` and install kernels and matching initramfs images to the
``/kernels/boot`` subdirectory. As long as the ``/kernels`` filesystem has a ``mountpoint`` property (along with
``org.zfsbootmenu:active`` if needed), ZFSBootMenu will identify the kernels even if the filesystem at ``/kernels``
contains nothing besides the ``boot`` subdirectory.

Although ZFSBootMenu ensures maximum flexibility by imposing minimal assumptions on filesystem layout, not all layouts
are equally sensible. For straightforward maintenance and administration, it is recommended that each Linux operating
system that you wish to boot be stored as a self-contained boot environment. Conceptually, the ZFSBootMenu team
recommends that a *boot environment* consist of a **single** ZFS filesystem that contains all of the *coupled* system
state for that environment. Coupled system state embodies the executables, configuration and other files that are
critical to proper system operation and must generally be kept consistent at all times. In most systems, coupled system
state tends to be maintained by a package manager. The package manager might install programs in ``/usr/bin``,
configuration in ``/etc`` and other files throughout the filesystem. The package manager itself probably maintains a
database of installed packages somewhere in ``/var``.

ZFSBootMenu is certainly capable of booting an environment that mounts separate filesystems at ``/`` and other paths
like ``/etc``, ``/usr`` or ``/var``. ZFSBootMenu never needs to understand these details because either the initramfs or
root filesystem will assume responsibility for mounting all filesystems it needs. However, a key benefit of boot
environments is *atomicity*. In general, it is bad to allow the contents of ``/usr`` to become inconsistent with the
package manager database on ``/var``. Configuration files in ``/etc`` can often be tied to specific versions of
software, so they should be kept consistent as well. When these directories live on different filesystems, ensuring
consistency becomes much more challenging.

For example, suppose that a software update has gone wrong and a program has been overwritten by a corrupt or buggy
version. With ZFS snapshots, ``zfs rollback`` is sufficient to restore functionality. However, when ``/usr`` and
``/var`` reside on different filesystems, both must be rolled back to the same point in time. When the filesystems are
on different snapshot schedules (or there is some delay between snapshotting one after the other), deciding which
snapshots represent consistent state may not be a trivial task.

To some extent, this could be remedied with a recursive snapshot scheme that provides uniform nomenclature for
consistent snapshots across multiple filesystems. However, ZFSBootMenu strives to provide simple management and recovery
interfaces for all boot environments on a disk, and

1. Providing a convenient interface for rollback of a boot environment becomes substantially harder if ZFSBootMenu has
   to identify snapshots across multiple filesystems that might compose an environment,

2. Even identifying which filesystems should be considered part of an environment is not always a trivial task, and

3. The problem gets significantly more complex when a system holds multiple boot environments that might each have
   multiple sub-mounts.

Keeping the entire operating system contents on a single filesystem avoids these issues entirely. For the purposes of
rolling back snapshots or cloning one boot environment to another, ZFSBootMenu expects that the environment consists of
exactly one filesystem, so that a snapshot of the filesystem always presents a consistent view of system state, and
rollbacks or clones behave as expected without the need for manual correlation. If you wish to maintain more complicated
setups, you can always manually manage snapshot rollbacks or clone operations from the recovery shell that ZFSBootMenu
provides.

Note that "coupled system state" does not include "user data" that should generally survive things like snapshot
rollbacks. Recovering from a bad system update is generally not expected to discard user email or recent database
transactions. For this reason, directories like ``/home``, ``/var/mail`` and others that hold important data *not*
managed by the system **should** reside on separate filesystems.

Naming Boot Environments and Snapshots
--------------------------------------

ZFSBootMenu does not require a particular dataset or snapshot naming scheme. A consistent scheme makes it easier to
identify the operating system, release and purpose of each environment in the menu. For example, put root datasets
under a common parent such as ``zroot/ROOT`` and name them with the distribution and release:

.. code-block:: text

  zroot/ROOT/mint-27
  zroot/ROOT/mint-27-update-20261218
  zroot/ROOT/debian-13

Use snapshot names for checkpoints on a particular environment. Include why and when the snapshot was made:

.. code-block:: text

  zroot/ROOT/mint-27@20261218-pre-upgrade
  zroot/ROOT/mint-27@20261218-post-upgrade
  zroot/ROOT/mint-27@20261218-pre-kernel-change

Use the same snapshot suffix on each dataset only when you are deliberately taking a coordinated snapshot set. The
ZFSBootMenu snapshot browser manages snapshots for one boot environment filesystem; it does not coordinate rollback of
separate ``/usr``, ``/var`` or other filesystems. If multiple checkpoints are made on the same day, add a time or
sequence suffix so their names remain distinct. Put the date first: the snapshot menu sorts by name by default,
so ``YYYYMMDD-reason`` keeps checkpoints in chronological order. Use *[MOD+O]* in the menu to sort by creation time
when you want actual creation order instead.

Updating a Boot Environment
---------------------------

The system being changed should be shut down cleanly before you snapshot or clone it. Enter ZFSBootMenu and select the
boot environment to preserve. If its pool is read-only, use *[MOD+W]* to re-import the pool read-write; successfully
re-imported environments are highlighted in red. Open its snapshots with *[MOD+S]*. Snapshot and clone operations
need a read-write pool.

For routine package and kernel updates within the same release, a snapshot is usually enough. For a major version change,
clone the old environment so the previous release remains available as a separate boot environment.

**Routine update with a rollback point.** In the snapshot menu, press *[MOD+N]* and create a
``YYYYMMDD-pre-upgrade`` snapshot. Then boot that same environment and run the update normally. If the update causes
problems, the snapshot preserves the state from before the package changes. To try that old state while keeping the
updated filesystem intact, select the snapshot and use *[MOD+C]* to clone it into a new boot environment, then boot the
clone. The *[MOD+R]* rollback action is destructive: it reverts the selected filesystem and removes snapshots newer than
the one selected. After validating the update, shut down cleanly and create a ``YYYYMMDD-post-upgrade`` snapshot as a
known-good checkpoint for later changes.

**Major upgrade with a new boot environment and retained history.** Create a ``YYYYMMDD-pre-vX-to-vX+1`` snapshot of
the old environment. Select it and press *[MOD+C]* to make a named clone for the new release, for example
``zroot/ROOT/distro-vX+1``. Boot the clone and perform the upgrade there. The original environment stays at vX and is
not modified. If the upgrade fails, keep booting vX while you repair or discard the candidate. Once vX+1 works, shut it
down cleanly, return to ZFSBootMenu, create a ``YYYYMMDD-post-upgrade`` snapshot on vX+1, and make vX+1 the default with
*[MOD+D]*.

If you want the new vX+1 environment to own the old environment's snapshot history, promote the tested clone after the
upgrade succeeds. The menu's *[MOD+X] Clone and promote* shortcut promotes immediately as it creates a clone. For the
safer test-first order above, create the clone with *[MOD+C]*, verify the upgrade, then use the ZFSBootMenu recovery
shell (*[MOD+R]*) while the pool is read-write and promote that existing clone:

.. code-block:: bash

  zfs promote zroot/ROOT/distro-vX+1

You can use *[MOD+X]* before the upgrade if you already intend to transfer the snapshot lineage. It does not change
filesystem contents, but it changes the dependency direction before the upgrade has been tested. Clone first and promote
afterward when you want the old vX dataset and lineage untouched until vX+1 has passed validation.

After promotion, the new environment owns the clone's origin snapshot and earlier snapshots, while the old vX
filesystem becomes a clone of vX+1. The old filesystem remains bootable, but its snapshot ancestry now depends on the
promoted environment. Keep vX+1 if you keep the old vX filesystem. If you prefer not to change this relationship,
leave the new environment as an ordinary clone; it will still boot and update normally, but the origin snapshot cannot
be destroyed while the clone exists.

For a package-manager upgrade, boot the cloned environment and run the package manager there. ZFSBootMenu's chroot is
useful for repair, but normal upgrades can run package scripts that expect services and a fully booted system. Keeping
the original environment unmodified gives you a clean fallback without depending on an in-place rollback.

Clone, Clone and Promote, or Duplicate
-------------------------------------

The snapshot menu offers three different ways to make an environment from a snapshot:

* *[MOD+C] Clone* creates a writable copy that initially shares data with the origin snapshot. It is a good choice for
  a test or update environment when you are keeping the original boot environment. The clone depends on the origin
  snapshot, so ZFS will not let you destroy that snapshot while the clone exists. The clone can be removed later without
  changing the source.

* *[MOD+X] Clone and promote* creates a clone and immediately reverses the clone/origin dependency. The promoted clone
  takes ownership of the chosen snapshot and earlier snapshots; the original filesystem becomes a clone of the
  promoted filesystem. Use this when you want to retire or remove the original filesystem but retain its snapshot
  history with the promoted environment. Promotion changes snapshot ownership and space accounting; it does not make a
  second full copy of the data. Check for snapshot name conflicts and review the resulting dependencies before
  destroying either filesystem. See the `OpenZFS promote documentation
  <https://openzfs.github.io/openzfs-docs/man/v2.4/8/zfs-promote.8.html>`_ for the dependency and snapshot details.

* *[ENTER] Duplicate* makes a separate copy using ``zfs send`` and ``zfs recv``. It does not depend on the source
  snapshot, but it consumes space immediately. Choose this when you need an independent copy and want to leave the
  source's snapshot lineage unchanged.

For the usual versioned update where you want both the old system and a new test system available, use *Clone*. Choose
*Clone and promote* when you specifically want to change the dependency direction so the original filesystem can later
be removed without losing the snapshots it owned. Promotion is not required just to update a clone or to make a clone
bootable. When you need to verify an upgrade before promoting, clone first and then run ``zfs promote`` on the tested
clone from the recovery shell; *[MOD+X]* is a one-step create-and-promote action, not a way to promote an existing clone
later.

Snapshots and clones initially share blocks, but both can consume more space as the running environment changes. Keep
enough free pool space for package upgrades and initramfs generation, and remove old environments only after checking
which clones and snapshots depend on them.

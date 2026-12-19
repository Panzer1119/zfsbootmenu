Create a ``vfat`` filesystem
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

  mkfs.vfat -F32 "$BOOT_DEVICE"

Create an fstab entry and mount
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

  if BOOT_UUID="$(blkid -s UUID -o value "$BOOT_DEVICE")" && [ -n "$BOOT_UUID" ]; then
    printf 'UUID=%s /boot/efi vfat defaults 0 0\n' "$BOOT_UUID" >> /etc/fstab &&
      mkdir -p /boot/efi &&
      mount /boot/efi
  else
    echo "Unable to determine the boot filesystem UUID; do not continue." >&2
  fi

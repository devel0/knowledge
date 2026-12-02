# chroot env

identify the boot partition too

```sh
fdisk -l /dev/HDX

Device              Start        End    Sectors  Size Type
/dev/nvme0n1p1       4096     618495     614400  300M EFI System
/dev/nvme0n1p2     618496    9007103    8388608    4G Linux filesystem
/dev/nvme0n1p3    9007104 3695833087 3686825984  1.7T Linux filesystem
```

the 4G partition (say HDB) is the /boot while the 300M (say HDU) is to mount after in the /boot/efi

given a root filesystem /ROOT

```sh
mount /dev/HDB /ROOT/boot
mount /dev/HDU /ROOT/boot/efi
# mount -t proc proc /ROOT/proc
# mount -t sysfs /sys /ROOT/sys
# mount --bind /sys/firmware/efi/efivars /ROOT/sys/firmware/efi/efivars
# mount --bind /dev /ROOT/dev
# mount --bind /dev/pts /ROOT/dev/pts
# mount --bind /run /ROOT/run
for i in /dev /dev/pts /proc /sys /sys/firmware/efi/efivars /run; do mount -B $i /ROOT$i; done
chroot /ROOT /bin/bash
```

when finished

```sh
umount -l /ROOT
```

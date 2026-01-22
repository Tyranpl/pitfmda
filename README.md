# pitfmda
amd-ucode.img  EFI  initramfs-linux-fallback.img  initramfs-linux.img  loader  vmlinuz-linux

❯ pwd
/boot

❯ ls EFI

BOOT  Linux  systemd

❯ ls loader

entries  entries.srel  loader.conf  random-seed

❯ ls entries

arch.conf

❯ cat entries/arch.conf

title Arch Linux
linux /vmlinuz-linux
initrd /initramfs-linux.img
options cryptdevice=UUID=<disk-uuid>:cryptlvm root=/dev/mapper/vg-root splash quiet rw

❯ cat loader.conf

default arch
timeout 3
editor 0

https://wiki.archlinux.org/title/Unified_kernel_image

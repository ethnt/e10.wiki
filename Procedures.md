## Creating a new Proxmox VM

## Burning an SD image to a card for a Raspberry Pi

1. Ensure that the target host is importing the `nixos-raspberrypi.nixosModules.sd-image` module. This adds the correct build attributes and disk layout.
1. Insert the SD card and unmount it (`diskutil list` to find the mountpoint, and then `diskutil unmountDisk <disk>`).
1. Run `just sd-image <host>` to generate the SD image.
1. Run `just burn-sd-image <result> <disk> <raw-disk>`. An example would be `just burn-sd-image ./result/sd-image/nixos-image-rpi4-uboot.img.zst /dev/disk6 /dev/rdisk6`.
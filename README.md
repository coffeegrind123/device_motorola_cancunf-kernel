# device_motorola_cancunf-kernel

Kernel prebuilts for the **moto g54 5G** (`cancunf`), shipped by [cancunf-lineage24-hardened](https://github.com/coffeegrind123/cancunf-lineage24-hardened). Branch `cancunf-lineage24` is the one the ROM uses.

- `Image.gz`, `dtb`: the kernel and device tree
- `modules/`: the `vendor_dlkm` and `vendor_boot` modules, every one signed with the ROM's module key (the kernel refuses any other)
- `kernel-headers/`: headers for the ROM build

## Source

Built from [kernel_motorola_cancunf](https://github.com/coffeegrind123/kernel_motorola_cancunf), branch `android12-5.10`, by the ROM repo's [`build/kernel.sh`](https://github.com/coffeegrind123/cancunf-lineage24-hardened/blob/main/build/kernel.sh). Each commit here names the kernel commit it was built from. That kernel is based on [DragonHeart](https://github.com/cyberknight777/dragonheart_kernel_motorola_cancunf), whose prebuilts this branch started from.

## License

The kernel is GPL-2.0; its source is linked above.

### Disclaimer

Because all version above Debian 10 needs more space in flash memory to holds linux kernel, there are two ways to achieve it:  
1. Arnaud Mouiche [created a script](https://github.com/amouiche/qnap_mtd_resize_for_bullseye), which resizes partitions to accommodate newer kernels. But the rollback to original firmware needs manual work for writing the backed up flash partitions.
2. Upgrade the Debian OS with keeping old linux kernel.  

We decided to follow the second option.

## Pinning the kernel image

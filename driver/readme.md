# XDMA driver setup

These notes describe the driver revision and kernels used in the original 2023 bring-up. Check your running kernel with `uname -r`. In March 2023 the author reported problems on Ubuntu 22.04 and used a 5.15 kernel. In August, a change from 5.15.0-78 to 5.15.0-79 also prevented the installed module from loading; returning to -78 restored it.

## Build and load

From the repository’s `driver/` directory, initialize the Xilinx driver source and build against your kernel.

```sh
git submodule update --init --recursive
(cd dma_ip_drivers/XDMA/linux-kernel/xdma && make && sudo make install)
(cd dma_ip_drivers/XDMA/linux-kernel/tests && sudo ./load_driver.sh)
ls /dev/xdma*
```

The loader reports that the kernel module installed correctly and the devices were recognized. Look for host-to-card and card-to-host channels, the control node, events, the user BAR and the XVC node.

## Load at boot

Check that `xdma.ko` is installed under the running kernel’s modules directory. Add a line containing `xdma` to `/etc/modules-load.d/xdma.conf` and run `sudo depmod`. After a reboot, check the device nodes again.

To give the intended users access to the card, configure the owner or group in a local udev rule for `KERNEL=="xdma*"` under `/etc/udev/rules.d/`. Use a group that exists on your host, then reload the rules with `sudo udevadm control --reload-rules`.

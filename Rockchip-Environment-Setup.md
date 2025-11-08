## Operating System

[Armbian](https://www.armbian.com/) is without a doubt the best OS for Orange Pi single-board computers.

## GPU Drivers

Install Mali GPU drivers from [tsukumijima/libmali-rockchip](https://github.com/tsukumijima/libmali-rockchip).

For the Orange Pi 5 Plus with an Arm Mali-G610 GPU, download and install `libmali-valhall-g610-g24p0-gbm_1.9-1_arm64.deb`.

## RKNN Runtime
Install `RKNN Runtime` using [Pelochus's](https://github.com/Pelochus) [rknn-toolkit2 install script](https://github.com/Pelochus/ezrknn-toolkit2/blob/3780dd7e3f1b96f9f76533ac0bbcde1dd268c5ad/install.sh#L15)

## RKLLM Runtime
Install `RKLLM Runtime` using [Pelochus's](https://github.com/Pelochus) [rknn-llm install script](https://github.com/Pelochus/ezrknn-llm/blob/3b1bb27d8aa8326bdc5409cae51cb86492263fa4/install.sh#L28)

## NPU/RGA Drivers

The RKNPU/RKRGA drivers require a compatible kernel. According to [Frigate's Rockchip documentation](https://docs.frigate.video/frigate/installation/#rockchip-platform), Linux kernel 5.10 or 6.1 is required.

To install the appropriate kernel on Armbian (Ubuntu Server):

1. Open `armbian-config`
2. Install the alternative kernel: `linux-image-vendor-rk35xx=25.11.0` (v6.1.115)
3. Reboot the system

The RKNPU driver should be available after reboot.

## Additional Resources
- [Pelochus/ezrknpu repo](https://github.com/Pelochus/ezrknpu)
- [Frigate Rockchip Installation Guide](https://docs.frigate.video/frigate/installation/#rockchip-platform)
- [DeGirum RKNN Runtime Documentation](https://docs.degirum.com/pysdk/runtimes-and-drivers/rknn)
- [Jellyfin Hardware Acceleration Setup for Orange Pi 5](https://akashrajpurohit.com/blog/setup-jellyfin-with-hardware-acceleration-on-orange-pi-5-rockchip-rk3558)
- [Armbian Forum: RK3588 Mali Hardware Acceleration](https://forum.armbian.com/topic/51939-rk3588-setting-up-mali-hardware-acceleration/)
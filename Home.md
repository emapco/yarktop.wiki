## Operating System

[Armbian](https://www.armbian.com/) is without a doubt the best OS for Orange Pi single-board computers.

## GPU Drivers

Install Mali GPU drivers from [tsukumijima/libmali-rockchip](https://github.com/tsukumijima/libmali-rockchip).

For the Orange Pi 5 Plus with an Arm Mali-G610 GPU, download and install `libmali-valhall-g610-g24p0-gbm_1.9-1_arm64.deb`.

## RKNN Library

Download the RKNN Runtime (`librknnrt`) from [airockchip/rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2/blob/master/rknpu2/runtime/Linux/librknn_api/aarch64/librknnrt.so). Then copy the downloaded `librknnrt.so` file to the `/usr/lib/` directory.

## NPU/RGA Drivers

The RKNPU/RKRGA drivers require a compatible kernel. According to [Frigate's Rockchip documentation](https://docs.frigate.video/frigate/installation/#rockchip-platform), Linux kernel 5.10 or 6.1 is required.

To install the appropriate kernel on Armbian (Ubuntu Server):

1. Open `armbian-config`
2. Install the alternative kernel: `linux-image-vendor-rk35xx=25.11.0` (v6.1.115)
3. Reboot the system

The RKNPU driver should be available after reboot.

## Additional Resources

- [Frigate Rockchip Installation Guide](https://docs.frigate.video/frigate/installation/#rockchip-platform)
- [DeGirum RKNN Runtime Documentation](https://docs.degirum.com/pysdk/runtimes-and-drivers/rknn)
- [Jellyfin Hardware Acceleration Setup for Orange Pi 5](https://akashrajpurohit.com/blog/setup-jellyfin-with-hardware-acceleration-on-orange-pi-5-rockchip-rk3558)
- [Armbian Forum: RK3588 Mali Hardware Acceleration](https://forum.armbian.com/topic/51939-rk3588-setting-up-mali-hardware-acceleration/)
## L2 Homework 

### Build Environment and Target
	1. Target board: Raspberry PI 4B 64bit
	2. U-Boot version: v2024.10
	3. Defconfig: rpi_arm64_defconfig
	4. Cross-compiler: aarch64-linux-gnu-gcc 15.2.0
	5. Test environment: QEMU emulator version 10.2.1 (Debian 1:10.2.1+ds-1ubuntu3.4)

### Build Commands
	1. Build u-boot
		- git clone --depth=1 --branch v2024.10 https://source.denx.de/u-boot/u-boot.git && cd u-boot
		- make O=build/ rpi_arm64_defconfig && cd build
		- EXPORT CROSS_COMPILE=aarch64-linux-gnu-
		- EXPORT ARCH=arm64
		- make
	2. Test built u-boot
		- qemu-system-aarch64 -M raspi4b -kernel u-boot.bin -dtb bcm2711-rpi-4-b.dtb -display none -serial null -serial mon:stdio > boot.log



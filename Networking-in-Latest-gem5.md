For some reasons the first network device that maps to address range [0x40000000-0x4001ffff] cannot be successfully initialized. So a trick that I used is to add a specific ethernet device and disable that type of device in the Linux kernel. So this device serves as a dummy devices and just occupied the hazardous address range.  

Steps: 1- Download linux kernel  

`git clone https://gem5.googlesource.com/arm/linux`  

2- Make config file  

`make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- gem5_defconfig`  

3- Manually disable igb devices  

4- Build kernel  

`make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j 4`  

5- add a dummy ethernet device first and then add whatever "real" device you need in FSConfig.py  

`self.realview.ethernet = IGbE_igb()`  
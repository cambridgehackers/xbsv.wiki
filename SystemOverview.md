### Tools for Compiling on the Dev Server
* Xilinx Tools
* Android Build Scripts
* Java
* GNU Tools

### zynq_boot (boot loader)
* written in: C
* dip switches must be set correctly (read from SDCard)
* set some HW registers (MMU disabled, caches disabled, DRAM enabled) 
* configure Zynq ROM, start Linux Kernel (supply Platform #)
* [SDCARD -> FAT] /boot.bin


### device_xilinx_kernel (linux kernel)
* written in: 1990's-style C
* make ENV menuconfig / make ENV defconfig (.config,  /configs/,  /arch/arm/boot/)
* init/,  arch/arm/kernel/, drivers/ (99% of code) 
* gzipped image & gzip binary => zimage

### xbsv (specialized hardware, generated drivers)
* written in: C++/BSV

### zynq_android4 (middleware)
* written in: C/C++
* Android without the Runtime and Java Application Framework
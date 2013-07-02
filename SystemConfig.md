1. Older notes moved to:
   * https://github.com/cambridgehackers/xbsv/wiki/SystemConfigOld
1. toolchain  
    https://sourcery.mentor.com/GNUToolchain/release858  
```
    wget https://sourcery.mentor.com/GNUToolchain/package4571/public/arm-none-linux-gnueabi/arm-2009q1-203-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2  
    tar xjf arm-2009q1-203-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2  
```
1. kernel and boot.bin image repos   
```
    git clone git@github.com:cambridgehackers/zynq-boot.git
    git clone git@github.com:cambridgehackers/device_xilinx_kernel.git  
    cd device_xilinx_kernel/  
    git checkout remotes/origin/december -b december  
```
1. compile  
```
    cd device_xilinx_kernel/  
    make ARCH=arm CROSS_COMPILE=arm-none-linux-gnueabi- xilinx_zynq_portal_defconfig  
    make ARCH=arm CROSS_COMPILE=arm-none-linux-gnueabi-   
    ./scripts/dtc/dtc -I dts -O dtb -o devicetree.dtb arch/arm/boot/dts/zynq-zc702-bridge.dts  
    cp arch/arm/boot/zImage devicetree.dtb ../zynq-boot/imagefiles
    cd ../zynq-boot
    make 
```
1. Making new ramdisk8M.image.gz (kernel requires that it be zero-padded to exactly 256kb) (now in zynq-boot Makefile)    
```
    find . | cpio -H newc -o | gzip -9 -n | dd of=../imagefile.image.gz bs=256k iflag=fullblock conv=sync   
```
1. To examine ramdisk8M.image.gz  
``` 
    gzip -cd ../imagefile.image.gz | cpio -imd   
```
1. To create split bitfile for loading from linux
```
    bootgen -image hdmidisplay.bif -split bin -o i boot.bin
    gzip hdmidisplay.bit.bin
```
Or      
```
    promgen -w -b -p bin -o hdmidisplay.bit.bin -u 0 implementation/hdmidisplay.bit -data_width 32
    gzip hdmidisplay.bit.bin
```
1. To load bitfile for FPGA from linux
```
    mknod /dev/xdevcfg c 259 0
    cat /sys/devices/amba.0/f8007000.devcfg/prog_done
    gzip -cd hdmidisplay.bit.bin.gz >/dev/xdevcfg
    cat /sys/devices/amba.0/f8007000.devcfg/prog_done
```

1. Debugging clocks  
    mount -t debugfs none /sys/kernel/debug/  
    ls -l /sys/kernel/debug/clk/PS_CLK/IOPLL/FPGA1_CLK  

1. u-boot build (no longer used)  
```
   git clone git://git.xilinx.com/u-boot-xlnx.git
   cd u-boot-xlnx
   make CROSS_COMPILE=arm-none-linux-gnueabi- zynq_zc70x_config
   make -j CROSS_COMPILE=arm-none-linux-gnueabi- 
```

1. To install device driver for digilent USB JTAG, follow the instructions at: http://www.george-smart.co.uk/wiki/Xilinx_JTAG_Linux  

1. On the HW-Z7-ZC702 eval board, the "ON" label on SW10 is backwards.  To use the digilent USB JTAG interface, switch 1 of SW10 should be positioned down (toward ethernet) and switch 1 should be up (toward SD slot).  

1. To use chipscope, follow the directions in section 4.2, http://www.xilinx.com/support/documentation/sw_manuals/xilinx14_3/ug873-zynq-ctt.pdf .  

1. For linux console output on Mac:
   * I used zterm.
   * for ZC702 board, use SLAB_USBtoUART driver: http://www.silabs.com/Support%20Documents/Software/Mac_OSX_VCP_Driver.zip  
   * 115k 8n1 
1. Sample adb commands:
```
    adb disconnect             (needed if you had a previous 'adb connect' line w/different IP address)
    adb connect 172.17.1.167   (get the IP address from the 'Got DHCP answer' line in the boot console)
    adb ls /mnt/sdcard
    adb push bootnew.bin /mnt/sdcard
    adb shell 
    adb reboot                 (seems to be a safe way of shutdown/reboot)
    adb logcat       
```
1. Building android:
   * https://github.com/cambridgehackers/zynq-android4/wiki/ZynqAndroid4.1
   * https://gitorious.org/cambridge/pages/SysrootBuild
1. Getting familiar with Android source tree:
   * http://www.netmite.com/android/mydroid/development/pdk/docs/intro_source_code.html
   * http://stackoverflow.com/questions/9046572/how-to-understand-the-directory-structure-of-android-root-tree
1. Compiling xbsv/gralloc library:
```
    cd /scratch/jca/an/
    source ./build/envsetup.sh; lunch zedboard-userdebug
    cd /scratch/jca/git/xbsv/gralloc/
    (I commented out the line "gralloc_dev->hdmiDisplay->hdmiLinesPixels(...)" )
    TOP=/scratch/jca/an mm  
```
   * NOTE: the xilinx GLIBCXX libraries conflict with the gcc system libraries used by the GCC cross compiler (xilinx versions are bad).  Because of this, the xilinx 'source xxxx' lines cannot be executed prior to compiling android.  
1. Verifying hdmi block
```
    Attach hdmi display to board and power on.  (initialization of display done once-only, when fpga loaded)
    (at this point, you should see the test pattern on the display)
    Poweron/boot board
    Follow the sequence above "To load bitfile"
    stop surfaceflinger
    chmod a+rw /dev/fpga0
    start surfaceflinger
    (at this point, the upper left corner of the display should have the android UI   
```
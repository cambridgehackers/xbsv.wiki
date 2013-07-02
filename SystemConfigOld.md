These are old notes migrated from: https://github.com/cambridgehackers/xbsv/wiki/SystemConfig    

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


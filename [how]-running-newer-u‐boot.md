It is assumed that you have an Amlogic box.

Old Android boxes, e.g. 905, might ship with a very outdated u-boot version that can't run newer kernels and simply hangs on kernel load (logo might still show). Thus even if using a working DTB file the boot will still fail. It is recommended (but not ultimately necessary) to use a TTL232 USB serial console adapter for this process, so you can see the console output of your box.

This tutorial will tell you how you can run a newer u-boot version in order to be able to run a recent LibreELEC image.

First, please have a look at [this repository](https://github.com/MatJeheyy/amlogic-s9xxx-openwrt-old/tree/main/amlogic-s9xxx/amlogic-u-boot). It will tell you which u-boot version you need. You can then use the [Armbian images](https://github.com/ophub/amlogic-s9xxx-armbian) to test if running a newer u-boot fixes the issue of not being able to run v5+ kernels. 

Short summary of the Armbian image test:

* burn [the image](https://github.com/ophub/amlogic-s9xxx-armbian) to USB stick or SDcard
* edit the uEnv.txt file to point to the correct DTB file
* copy the u-boot binary from the main partition to u-boot.ext ([online link to recent u-boot binaries here](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/overload))

Unfortunately you then still need to compile u-boot from source, because the Armbian u-boot binaries don't support kernel image compression used by the LibreELEC kernel image.

##  Compile u-boot from source

Follow the official instructions https://docs.u-boot.org/en/latest/build/index.html .

❌ Unfinished tutorial ❌

For me it ultimately pointed me to this site: https://docs.u-boot.org/en/latest/board/amlogic/p212.html , which instructs me to build an image that was last updated 2017, with no apparent alternatives and the mainline u-boot not supporting Amlogic at all. The u-boot files from Amlogic Armbian however use recent u-boot images, so they seem to be using some "secret" build script with the mainline u-boot.

Also the build was so quirky and difficult, that I ultimately gave up on it. It failed at various places with mysterious linker errors. 

❌ Unfinished tutorial ❌

##  Adapt aml_autoscripts to load your u-boot file

Have a look at the Armbian files. For 905d, you first have aml_autoscript that writes to emmc how to load s905d_autoscript, which loads the newer u-boot.ext file (something along those lines). The newer u-boot then loads boot.scr, which loads the kernel. you can recompile the autoscript files with this command from uboot-tools.

```
mkimage -C none -A arm -T script -d boot.cmd /boot/boot
```
❌ Unfinished tutorial ❌

If there were no .cmd files, you could simply copy the text portion and compile that.

This is a simplified aml_autoscript, for loading just from the first USB drive, without writing to emmc and without falling back to classic u-boot:

```
fatload usb 0 0x1000000 u-boot.ext
go 0x1000000
```

And this is equally a simplified boot.scr (for a compressed kernel), that doesn't try to fix network adapter addresses:

```
load usb 0 0x44000000 uEnv.txt
env import -t 0x44000000 ${filesize}
setenv bootargs ${APPEND}
load usb 0 ${kernel_addr_r} ${LINUX}
load usb 0 ${fdt_addr_r} ${FDT}
bootm ${kernel_addr_r} - ${fdt_addr_r}
```

❌ Unfinished tutorial ❌
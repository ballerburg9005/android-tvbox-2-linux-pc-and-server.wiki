Note that running a newer u-boot might only be necessary on very old Amlogic boxes, like s905d for example.

### the bad news

If your box is Amlogic, the U-boot files seem to be closed-source. So you can't compile a newer u-boot and have to rely on binary blobs. However even if those blobs were compiled pretty recently, chances are that they don't support the LibreELEC kernel compression type. Ultimately though, you can only test whether or not this is true with trial and error, for which a USB TTL serial console is recommended. So if you want to run a LibreELEC kernel and not Armbian, the only way to fix this is to compile LibreELEC yourself (feasible, but takes a long time). I tried to write a tool to uncompress the kernel, but its not that easy.

### the good news

You can try to run [amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian), which ships with recent u-boot binary blobs.

Short summary:

* burn [the image](https://github.com/ophub/amlogic-s9xxx-armbian) to USB stick or SDcard
* edit the uEnv.txt file to point to the correct DTB file
* copy the u-boot binary from the main partition to u-boot.ext u-boot.sd and u-boot.usb ([online link to recent u-boot binaries here](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/overload))

If your box is not listed, check out the [device tree files](https://github.com/LibreELEC/device-trees-amlogic/tree/master).

If you are confused by the aml_autoscripts: basically it just loads u-boot.ext and then the new u-boot parses boot.scr instead. 
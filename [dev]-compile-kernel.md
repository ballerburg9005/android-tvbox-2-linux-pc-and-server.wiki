_This tutorial is only useful if you are developing or debugging on the kernel itself._

Here we use Libreelec to compile the kernel. Stick to the manual on their website. 

```
git clone https://github.com/chewitt/LibreELEC.tv/
cd LibreELEC.tv
env -i sh -c 'CONCURRENCY_MAKE_LEVEL=12 ARCH=aarch64 PROJECT=Amlogic DEVICE=AMLGX bash -x ./scripts/build linux 2>&1| tee log-linux.txt'
env -i sh -c 'CONCURRENCY_MAKE_LEVEL=12 ARCH=aarch64 PROJECT=Amlogic DEVICE=AMLGX bash -x ./scripts/build linux-firmware 2>&1| tee log-linux-firmware.txt'
```

Copy the files
--------------

/media/LIBREELEC is the first and /media/STORAGE the second partition of your ARM installation.

```
cp build.LibreELEC-*/install_pkg/linux-*/.image/uImage.lzo /media/LIBREELEC/KERNEL
cp build.LibreELEC-*/install_pkg/linux-*/usr/lib/kernel-overlays/base/lib/modules/* /media/STORAGE/usr/lib/modules/ -r
rsync -lr build.LibreELEC-*/install_pkg/kernel-firmware-*/usr/lib/kernel-overlays/base/lib/firmware/ /media/STORAGE/lib/firmware/
rsync -lr build.LibreELEC-*/install_pkg/dvb-firmware-*/usr/lib/kernel-overlays/base/lib/firmware/ /media/STORAGE/lib/firmware/
rsync -lr build.LibreELEC-*/build/linux-*/dest/include/ /media/STORAGE/usr/include/
```

<details>
  <summary>For Amlogic, you might also want to include the firmware from Coreelec</summary>


  https://relkai.coreelec.org/
  ```
  tar xvf CoreELEC-Amlogic-ng.arm-*.tar
  unsquashfs -d COREELEC-NG-SYSTEM  CoreELEC-Amlogic-ng.*/target/SYSTEM
  rsync -lr COREELEC-NG-SYSTEM/usr/lib/kernel-overlays/base/lib/firmware/ /media/STORAGE/lib/firmware/
  ```
</details>


If you want to put a new kernel into the SYSTEM file of Libreelec instead of your Linux distribution, you have to use squashfstools to unpack and repack the kernel.


Force to always recompile
-------------------------

The Libreelec build system doesn't work for source code changes. Edit scripts/build to excempt the linux package on line 47:

``` 
   if [ "${PKG_DEEPHASH}" = "${STAMP_PKG_DEEPHASH}" -a "${BUILD_WITH_DEBUG}" = "${STAMP_BUILD_WITH_DEBUG}" -a "${PKG_NAME}" != "linux" ]; then
     # stamp matched: already built, do nothing
     pkg_lock_status "UNLOCK" "${PKG_NAME}:${TARGET}" "build" "already built"
     exit 0
   fi
```

Tweak kernel
-----------
The config is here: ./projects/Amlogic/linux/linux.aarch64.conf

```
CONFIG_CONSOLE_LOGLEVEL_DEFAULT=7
CONFIG_CONSOLE_LOGLEVEL_QUIET=7
CONFIG_MESSAGE_LOGLEVEL_DEFAULT=7
```

Edit ./packages/sysutils/busybox/scripts/init:
* remove the line "echo '1 4 1 7' > /proc/sys/kernel/printk"

Edit cfgload, add "earlyprintk=dbgp,keep nofsck" (see how to recompile the file in folder bootscipts-amlogic)

TODO
----

* Find out more details about Libreelec's method to make the kernel image:

- initramfs might contain SOC specific initialization steps? -> haven't found anything
- has optimized and working kernel config?
- busybox and what not inside initramfs?

/TODO


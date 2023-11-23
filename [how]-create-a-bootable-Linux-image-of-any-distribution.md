Alternatives to this tutorial
=============================
It is worth checking out the [Amlogic repository for Armbian](https://github.com/ophub/amlogic-s9xxx-armbian). This is a new repo for Armbian that was not available at the time of writing, and will offer you advantages over this method (such as newer u-boot). 

Short summary of installing Armbian instead:

* burn [the image](https://github.com/ophub/amlogic-s9xxx-armbian) to USB stick or SDcard
* edit the uEnv.txt file to point to the correct DTB file
* copy the u-boot binary from the main partition to u-boot.ext u-boot.sd and u-boot.usb ([online link to recent u-boot binaries here](https://github.com/ophub/u-boot/tree/main/u-boot/amlogic/overload))

If your box is not listed, check out the [device tree files](https://github.com/LibreELEC/device-trees-amlogic/tree/master) to get an idea of which u-boot to pick.

However if Armbian doesn't work for you, you might want to follow this tutorial. You can also use much of the methodology described to swap the Armbian distribution with a different one. 


Using Libreelec scaffolding and kernel
======================================

We will simply use an Libreelec image and switch out the root file system and its location, thanks to a hook in the initramfs of the Libreelec kernel that calls "post-sysroot.sh" on the first partition.

You should know that LibreELEC 9 was the last version to use the 3.1 kernel and this can create pitfalls:

1. you can't swap v3 dtb files with v5+ and vice versa
2. If your box is of the v3 era (<2019?), it might run a very old u-boot version that can't boot newer v5+ kernels (see the note "[running newer u-boot versions](https://github.com/ballerburg9005/android-tvbox-2-linux-pc-and-server/wiki/%5Bhow%5D-running-newer-u%E2%80%90boot)")

Beware that you need at least kernel 5.2 to use [video acceleration for Mali](https://www.phoronix.com/scan.php?page=news_item&px=Panfrost-DRM-For-Linux-5.2), which is important if you are using Xorg.

Testing Libreelec
-----------------

If your box is not Amlogic, follow the official LibreELEC instructions in place of this section.

1. Download the latest image LibreELEC-AMLGX .. box.img.gz from https://test.libreelec.tv/ and burn it onto your USB drive.
2. Copy the files from the folder [bootscipts-amlogic](https://github.com/ballerburg9005/android-tvbox-2-linux-pc-and-server/tree/main/bootscipts-amlogic) into the root folder of the first partition (LIBREELEC). See README-bootscripts.md for more info.
3. Put the correct dtb file from into the root folder and name it "dtb.img" .

Lastly, use the "toothpick method" to boot your box into Libreelec. To put simply, this means holding down some hidden switch for 15 seconds, which is usually behind the AV jack, while plugging the power jack into the box. Try to use "the first" usb port, sometimes not all are bootable. This switch could also be the power button itself. After the first successful boot, you no longer need to do this.

Test if everything works properly (sound, wifi, DVB tuner, etc). 

Sources of error for blank screen:

* not pressing the right button or using wrong USB port
* DTB file doesn't match the box or DTB file is outdated (try other files matching the SoC's type)
* [u-boot is outdated](https://github.com/ballerburg9005/android-tvbox-2-linux-pc-and-server/wiki/%5Bhow%5D-running-newer-u%E2%80%90boot)

Sources of error for logo stuck:

* [u-boot is outdated](https://github.com/ballerburg9005/android-tvbox-2-linux-pc-and-server/wiki/%5Bhow%5D-running-newer-u%E2%80%90boot)
* if booting from USB stick, you might need to add modprobe.blacklist=onboard_usb_hub to the kernel command line (add it e.g. to "setenv consoleopt" in cfgload)

Installing the distribution
---------------------------

After testing Libreelec, we simply wipe the second partition and put the root partition files from another image onto it (e.g. Ubuntu MATE aarch64 for Rasperry Pi). Any image of the same architecture should work without issues. But beware of Rasperry Pi specific packages, like flash-kernel, that might crash the first-run installer.


Copy the files from your distribution's image:
```
mkdir /tmp/sdX2_from_ubuntu_image/
I=ubuntu-mate-20.10-desktop-arm64+raspi.img ; mount -o offset=$((512*$(fdisk -o start -l $I | tail -n 1))) $I /tmp/sdX2_from_ubuntu_image/
cp -ar /tmp/sdX2_from_ubuntu_image/* /media/STORAGE/
```


In order to get the firmware and module files from Libreelec, do something like this:

```
unsquashfs -d ~/squashfs-root /media/LIBREELEC/SYSTEM 
cd /media/STORAGE
cp ~/squashfs-root/usr/lib/kernel-overlays/base/lib/modules/* usr/lib/modules/ -r
rsync -lr ~/squashfs-root/usr/lib/kernel-overlays/base/lib/firmware/ usr/lib/firmware/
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


This is just so that the initramfs from Libreelec feels less confused:

```
for i in `/bin/ls -w 1 ~/squashfs-root/usr/lib/kernel-overlays/base/lib/modules/`; do mkdir -p usr/lib/kernel-overlays/base/lib/modules/$i; done
mkdir flash
mkdir storage
```

Finally you should also change /etc/fstab , so that it reflects the new uuids or labels:

```
LABEL=STORAGE     /               ext4    defaults,noatime,x-systemd.growfs   0   0
LABEL=LIBREELEC   /boot/firmware  vfat    defaults                            0   1
```

On the first partition, create the file "post-sysroot.sh", with the following content:

```
#!/bin/sh

umount /sysroot
mount /dev/mmcblk1p2 /sysroot # if installed on SD card
#mount /dev/sda2 /sysroot # if installed on USB stick
```

**Now you can boot the image and should see the graphical installer.**

But before you do that it's smart to enable sshd first, set the root password and also remove flash-kernel. You can do it by simply chrooting into the image on your PC:

```
# install qemu-arm-static first
cp $(which qemu-aarch64-static) /media/STORAGE/usr/bin
for i in sys proc dev; do mount -o bind /$i /media/STORAGE/$i; done
chroot /media/STORAGE qemu-aarch64-static /bin/bash

export HOSTNAME=ubuntu
apt install openssh-server
systemctl enable ssh
echo -en '#!/bin/sh\nsystemctl start ssh\n' > /etc/rc.local # make sure it is on
chmod 755 /etc/rc.local
echo "PermitRootLogin yes" >> /etc/ssh/sshd_config
passwd
apt remove flash-kernel 
apt-mark hold flash-kernel
systemctl enable serial-getty@ttyAML0 # use ttyS0 if not Amlogic


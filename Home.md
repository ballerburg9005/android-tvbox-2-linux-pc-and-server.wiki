The goal of this project is to create a working Linux image for a particular and $30 cheap Amlogic Android TV Box and to fully document and describe the process of it as well as to somehow facilitate that everyone can install and use this image no matter their technical expertise. The box I am currently working with is the X86 Max Plus. This image will turn the box into all of the following:

1. A **mediacenter** / TVbox with real Linux Desktop Environment
2. A **small PC** to run Libreoffice, read PDFs, browse the web, email and so forth
3. A **server** to host your website, email, data, fediverse and other services via Yunohost

Yunohost is a sort of fully fledged web-GUI appstore for server applications. It makes it very easy for endusers to set up and manage what they need. Pair this with your modern 100Mbit or 1000Mbit line at home and such a $30 box can easily outperform a mid-range server.


installing the image
--------------------
* ❌ download the image
* ❌ community infrastructure to have image flashed
* ❌ crash course on tv boxes for computer clubs / tech savvy friends
* ❌ instructions to flash image without help

how to make the image from scratch
----------------------------------
* ✅ [Create a bootable Linux image of any distribution](https://github.com/ballerburg9005/android-tvbox-2-linux-pc-and-server/wiki/Create-a-bootable-Linux-image-of-any-distribution)
* ❌ configuring distribution: speedups, etc.
* ❌ autoscripts for Yunohost

for developers
--------------
* ✅ [Compile-Kernel](https://github.com/ballerburg9005/android-tvbox-2-linux-pc-and-server/wiki/Compile-Kernel-(only-for-dev))

X96 Max Plus
------------
* ✅ Video acceleration in browser
* ❌ Bug: colors distorted, looks like a green/pink negative image
* ❌ Wifi not working in Linux 5 (firmware?), but it works in Coreelec (Linux 4)
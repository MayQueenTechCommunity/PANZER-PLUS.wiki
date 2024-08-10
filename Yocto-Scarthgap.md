# Yocto Scarthgap Instruction for the PAZNER-PLUS

![](https://img.shields.io/badge/Release-v4.0-green.svg)
![](https://img.shields.io/badge/License-GPL3.0-orange.svg)

****
## Software Specifications
|Feature||
|---|---|
|System|Scarthgap 5.0 LTS|
|Display|Weston Desktop 12.0.4 <br> Wayland fraemwork 22.0 <br> GPU acceleration 6.4.11.p2.745085 <br> VPU Gstreamer 1.24.0 <br> QT 6.7.0|
|Browser|Chromium-ozone-wayland 117.0.5938.132|
|Wireless|WiFi6 STA/AP mode<br> WiFi Concurrent mode<br> Bluetooth BR/EDR<br> Bluetooth LE|
|Nerual Network|CPU: OpenCV-Caffe, Pytorch<br> NPU with NN-Streamer:Tensorflow-Lite <br> NXP Go-Point demos|
|Featured functions|Normal/QT6 toolchain <br> libgpiod 2.1.1 <br> PulseAudio 17.0 <br> ModemManager 1.22.0 (support 5GNR) <br> |
|Video support format|MP4, AVI, MKV, WEBM, 3gp|
|Audio support format|WAV, MP3, AAC|
|U-boot|2024.04|
|Kernel|6.6.23|

****
## Flashing images

Press the download link of demo image from Yocto zone, or compiled our source code from github to generate image file.

If you want to flashing image using uuu tool, preparing UUU tool which can download from NXP official [github](https://github.com/NXPmicro/mfgtools/releases), recommended version is up to V1.4.193

### Step 1
Extract the zip file of the archive.

### Step 2
Preparing a USB type-C cable, connect to the target board from host PC.
  
### Step 3
Reboot into "Serial Download Mode": press `SW3` download key and click `SW2` reset key on WAFER-IMX8MP (or plug-in the power adapter), then board will go to Serial Download Mode.

### Step 4
Host PC side should be got board information for download mode, then you can issue commands to flash images in image folder which extract zip file one

UUU way

    Ubuntu host:
    $ cd <image folder>
    $ checking imx-image-full-wafer-imx8mp-<date>.rootfs.wic image file is exist
    $ sudo uuu -b emmc_all imx-boot-wafer-imx8mp-sd.bin-flash_evk imx-image-full-wafer-imx8mp-<date>.rootfs.wic

UMS way (recommended)

    Target board side, please boot into u-boot prompt:
    $ ums 0 2 (it means usb0 port mounting to mmc2 as a mass storage)
    
    Ubuntu host:
    $ cd <image folder>
    $ checking imx-image-full-wafer-imx8mp-<date>.rootfs.wic image file is exist
    $ sudo bmaptool copy imx-image-full-wafer-imx8mp-<date>.rootfs.wic /dev/sdx (sdx is the device node which you want to flashing)

### Step 5
Waiting flashing progress until 100% and exit UUU tool, then reboot the board directly.

### Step 6
Login default username = root, no passwod, press enter directly.

****
## Download the source code

    repo init -u https://github.com/QNAP-android-internal/iei-imx-yocto-manifest.git -b imx-linux-scarthgap -m imx-6.6.23-2.0.0.xml
    repo sync

    If you have no repo command, please install it first:
    $ sudo apt install repo
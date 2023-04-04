# Getting started ...

First things first, make sure you have the following:

## Prerequisites

### Environment

- [x] Working linux machine (**`Ubuntu 20.04.6 LTS`** is a good start, but any linux in general (physical, virtual or docker container) should do the job).
- [x] Installed libs & toolchain (`make`,`gcc-aarch64-linux-gnu`,`libssl-dev`,`bison`,`flex`). Ubuntu is debian based distro so `sudo apt-get install <libs>` should be used.
- [x] Available serial terminal (the app you using should be capable of sending files through the `tty` `Tera Term` is a good one & will do the job).

### Sources

- [x] Download the build script [make_vk_uboot](https://vekatech.com/VK-RZ_V2L_docs/Demo/make_vk_uboot.sh)
- [x] Make it executable (`sudo chmod a+x make_vk_uboot.sh`).
- [x] Download the sources (`./make_vk_uboot.sh -g`). This will clone [vkrzv2l-u-boot](https://github.com/Vekatech/vkrzv2l-u-boot) & [trusted-firmware-a](https://github.com/Vekatech/trusted-firmware-a) repositories to your disk.

## Build

### Compile

- [x] Compile the sources (`./make_vk_uboot.sh -vk` ). This should produce `bl2_bp_vkrzv2l.srec` **`secure boot`** & `fip_vkrzv2l.srec` **`u-boot`** images.

## Flash

### Upload the Flash writer

- [x] Download a helper program called [flashwriter_vkrzv2l](https://vekatech.com/VK-RZ_V2L_docs/Demo/flashwriter_vkrzv2l.mot).
- [X] Connect to the VK-RZ/V2L board through the terminal (let say `Tera Term`) & open a session with settings **`115200,8,N,1`**.
- [x] Make sure the board is set to **SCIF0** boot mode (i.e. boot from the terminal) & reset it. You should see a message telling a **FILE** have been waited for.
```
 SCIF Download mode
 (C) Renesas Electronics Corp.
-- Load Program to System RAM ---------------
please send !
```
- [x] Send the helper program (File -> Send file... -> browse to the `flashwriter_vkrzv2l.mot`-> Open).
- [x] When the uplod is finished, flashwriter is executed automatically. You should see the following:
```
Flash writer for RZ/V2 Series V1.06 Aug.10,2022
 Product Code : RZ/V2L
>
```
### Upload the secure boot

- [x] Increase the terminal speed of the board (typing `sup` in the terminal) you should see:
```
Scif speed UP
Please change to 921.6Kbps baud rate setting of the terminal.
```
- [x] Increase the terminal speed of the host (Setup -> Serial Port... -> Speed: `921600`-> New setting)
- [x] Flash the secure boot in the SPI Flash (type `xls2` in the terminal) You will get:
```
===== Qspi writing of RZ/G2 Board Command =============
Load Program to Spiflash
Writes to any of SPI address.
 Macronix : MX25U25645G
Program Top Address & Qspi Save Address
===== Please Input Program Top Address ============
  Please Input : H'
```
- [x] Tell where to start from (type `11E00`) & you will get:
```
===== Please Input Qspi Save Address ===
  Please Input : H'
```
- [x] Tell where to write from (type `0`) & you will get:
```
Work RAM(H'50000000-H'53FFFFFF) Clear....
please send ! ('.' & CR stop load)
```
- [x] Send the secure boot image (File -> Send file... -> browse to the `bl2_bp_vkrzv2l.srec`-> Open).
- [ ] If SPI's `write from` area is not blank, you will see `SPI Data Clear(H'FF) Check :H'00000000-0000FFFF,Clear OK?(y/n)` so type `y` to erase it
- [x] Confirm that secure boot is written. You have to see:
```
SPI Data Clear(H'FF) Check :H'00000000-0000FFFF Erasing..Erase Completed
SAVE SPI-FLASH.......
======= Qspi  Save Information  =================
 SpiFlashMemory Stat Address : H'00000000
 SpiFlashMemory End Address  : H'00009A80
===========================================================

>
```

### Upload the u-boot

The steps are the same only the addresses are different

- [x] Flash the u-boot in the SPI Flash (type `xls2` in the terminal).
```
===== Qspi writing of RZ/G2 Board Command =============
Load Program to Spiflash
Writes to any of SPI address.
 Macronix : MX25U25645G
Program Top Address & Qspi Save Address
===== Please Input Program Top Address ============
  Please Input : H'
```
- [x] Tell where to start from (type `0`)
```
===== Please Input Qspi Save Address ===
  Please Input : H'
```
- [x] Tell where to write from (type `1D200`)
```
Work RAM(H'50000000-H'53FFFFFF) Clear....
please send ! ('.' & CR stop load)
```
- [x] Send the u-boot image (File -> Send file... -> browse to the `fip_vkrzv2l.srec`-> Open).
- [ ] If SPI's `write from` area is not blank, you will see `SPI Data Clear(H'FF) Check :H'00010000-000DFFFF,Clear OK?(y/n)`, type `y` to erase it
- [x] Confirm that u-boot is written. You have to see:
```
SPI Data Clear(H'FF) Check :H'00010000-000DFFFF Erasing.................Erase Completed
SAVE SPI-FLASH.......
======= Qspi  Save Information  =================
 SpiFlashMemory Stat Address : H'0001D200
 SpiFlashMemory End Address  : H'000D04BF
===========================================================

>
```




- [x] Decrease the terminal speed of the board (type `sud` in the terminal):
```
Scif speed DOWN
Please change to 115.2Kbps baud rate setting of the terminal.
```
- [x] Decrease the terminal speed of the host (Setup -> Serial Port... -> Speed: `115200`-> New setting)


- [x] Make sure the board is set to **SPIBSC** boot mode (i.e. boot from SPI) & reset it.
- [x] Finally you should see the u-boot log.
```
>NOTICE:  BL2: v2.6(release):8b28f28e2
NOTICE:  BL2: Built : 10:56:30, Apr  4 2023
NOTICE:  BL2: Booting BL31
NOTICE:  BL31: v2.6(release):8b28f28e2
NOTICE:  BL31: Built : 10:56:33, Apr  4 2023


U-Boot 2021.10-gb708054ef3 (Apr 04 2023 - 10:56:12 +0300)

CPU:   Renesas Electronics K rev 16.15
Model: Vekatech vkrzv2l
DRAM:  1.9 GiB
MMC:   sd@11c00000: 0
Loading Environment from MMC... OK
In:    serial@1004b800
Out:   serial@1004b800
Err:   serial@1004b800
Net:
Warning: ethernet@11c20000 (eth0) using random MAC address - 46:6d:4c:2c:e8:01
eth0: ethernet@11c20000
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0(part 0) is current device
SD/MMC found on device mmc0
=>
```
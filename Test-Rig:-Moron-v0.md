# Synopsis
The moron v0 is a test rig for KQF, intended to represent the various types of devices that it supports, and exercise various methods of flashing.
 
![moron2-cropped](https://github.com/Laikulo/klipper-quickflash/assets/2963965/fdbb332f-814f-4528-93b7-5f2cb1ac59dc)

# Components
* Raspberry pi 4 (used to be a zero w 2)
* 7 port usb 2.0 hub
* 5x rp2040-zero
* v0display (stm32042 version)
* SKR e3 2.0
* Fystek UCAN
* EBB36
* sb2040
* Klipper-CYD

# Things this tests
* Basic function (entrypoint, basic smoke tests, UI interactions)
* Parsing klipper config for system info w/o includes
* 'Flashing' host MCU
* Flashing rp2040 via katapult (can, usb, and serial)
* Flashing rp2040 via rom bootloader
* ~~Flashing stm32 via dfu-util (via make)~~
* Flashing stm32 via katapult (can and usb)
* Flashing stm32 via sdcard
* Requesting bootloader entry via CAN (real and canbus; w/ and w/o katapult )
* Requesting bootloader entry via USB (w/ and w/o katapult)
* Requesting bootloader entry via Serial (w/ katapult)

# Block Diagram

```mermaid
graph LR;
  pi[Raspberry Pi 4]
  hub[USB Hub]
  stamp[stamp\nrp2040-zero]
  canstamp[canstamp\nrp2040-zero]
  katastamp[katastamp\nrp2040-zero]
  katacanstamp[katacanstamp\nrp2040-zero]
  cyd[CYD-Klipper]
 

  pi ---|USB| hub;
  pi ---|TTL UART+Power| serialstamp;
  pi ---|Power| ebb36;
  pi ---|Power| sb2040;

  hub -----|USB ACM| stamp;
  hub -----|USB ACM| katastamp;
  hub -----|USB CAN| canstamp;
  hub -----|USB CAN| katacanstamp;
  hub -----|USB ACM| skre3;
  hub -----|USB ACM| v0display;
  hub -----|USB CAN| ucan;

  ucan ---|CAN| ebb36 ---|CAN| sb2040;

  ebb36 ---|Power| cyd;
```

# MCUs
|Name|Board|Connectivity|Bootloader|
|:---|:----|:-----------|:---------|
|(mcu)|linux|psuedo tty|N/A|
|stamp|rp2040-zero|USB Serial|none|
|canstamp|rp2040-zero|USB CanBridge|none|
|katastamp|rp2040-zero|USB Serial|katapult|
|katacanstamp|rp2040-zero|USB CanBridge|katapult|
|serialstamp|rp2040-zero|TTY Serial|katapult|
|v0display|v0display (stm32f042)|USB Serial|katapult|
|ekre3|SKR E3 v2.0|USB Serial|Factory SD loader|
|ebb36|BTT EBB36|CAN|katapult|
|sb2040|Mellow sb2040|CAN|katapult|

## MCU Notes:
### *stamp
All the stamp boards have an onboard neopixel, which is animated to allow a casual glance to indicate running/nonrunning state.

### v0Display
This board does not support the user program entering the bootloader.  
This was intended to both cover the usb->stm32 w/o catapult space, and give more details about system status, but since it can't enter DFU automatically, it's not good for that.

### Skre3
Doesn't support USB DFU, tests flash_sdcard.

### ebb36 and sb2040
Connected via a Fysetc UCAN

# Cases still uncovered

Intended:
* stm32 over usb via DFU
* stm32 with serialflash

Maybe someday:
* Things that use bossac

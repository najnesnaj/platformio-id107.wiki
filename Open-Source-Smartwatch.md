# 1 Welcome to the Open Source Smartwatch Wiki!

Quite a few chinese Manufacterers use the Nordic 51822 chip for their smartwatches.

In this wiki we use the ID107HR watch created by [idoosmart](http://www.idoosmart.com/index.html) as an example.
It exchanges data with the "veryfit" app.

The Nordic 51822 chip is an Arm microcontroller, which communicates with the [BLE](https://en.wikipedia.org/wiki/Bluetooth_Low_Energy) protocol.

The software on the watch contains 
* a bootloader
* a softdevice
* the application

In order to upload an arduino application:
1. we need a way to put the watch in DFU (Device Firmware Update)-mode
2. we need an environment to compile an application

Once the device is in "update" mode, we can send the application wirelessly to the watch. FOTA (Firmware Over The Air)
Hence you do not need to open up the watch, nor do you need a special device to upload (a bluetooth 4.0 compatible connection will do, for instance a smartphone)

To create applications, an arduino GUI, or a [PlatformIO](https://platformio.org/) will do.













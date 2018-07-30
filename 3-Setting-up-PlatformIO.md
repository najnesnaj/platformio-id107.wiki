Why do I use [PlatformIO](https://platformio.org/) ?

* I like a CLI (command line interface)
* I like working remotely (ssh over the internet)
* I dig Raspberry Pi and Orange Pi
* it is fast
* easy to automate uploading

HOWTO?

## howto configure platformio for the id107 smartwatch 
* a standard installation
* customisation


install platformio for working with a Nordic nrf51 [have a look on the platformio website]
(https://github.com/platformio/platform-nordicnrf51)

platformio platform install platform-nordicnrf51

As in an Arduino IDE, it uses a Core to create code for the nordic nrf51.


-> Customisation 

* replace original platformio core with [Sandeep Mistry](https://github.com/sandeepmistry/arduino-nRF5/tree/master/cores/nRF5)'s core

https://github.com/sandeepmistry/arduino-nRF5/tree/master/cores/nRF5

(In your home directory)

~/.platformio/packages/framework-arduinonordicnrf5/cores/nRF5

* replace the files itoa.c and itoa.h by the ones in this repository

create a directory "boards" and place  id107.json under this directory

~/.platformio/boards

id107.json contains compilerflags which refer to softdevice S130 : -DS130 -DNRF51_S130

edit this file and replace compilerflags with "-DARDUINO_GENERIC -DS110 -DNRF51_S110", this will allow the application to work with the software device present on the watch.



cp  directory id107 from this repository to ~/.platformio/packages/framework-arduinonordicnrf5/variants/id107   (this contains the variant definitions for id107 smartwatch (pinout etc))


under directory platformio-id107 is an example ini-file

## HOWTO use?

to compile : platformio run
this generates a "firmware.hex file" under .pioenvs/id107
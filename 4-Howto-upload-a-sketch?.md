There are three upload methods :

* Open watch and connect fysically to USB
* Bluetooth legacy
* Bluetooth secure

If you open the watch, you can connect SWDIO SWCLK GND and VCC to a black magic probe, stlink, segger Jlink ...
You have to specify this in plaformio json or arduino IDE.

The bluetooth legacy method, uses an init packet and a hexfile
* application.dat
* application.hex
This is the method, that is used by the standard firmware.
Unfortunately you cannot replace the bootloader with this method (yet ....)
The application.dat contains : 
Device Type 0x0011
Device Revision 0xffff
Application Version 0xffff
Softdevice Array Length 0x0001
Softdevice 1 0xfffe
CRC-16-CCITT 0x2506
Info can be found [here](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/How-to-generate-the-INIT-file-for-DFU.pdf) https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/How-to-generate-the-INIT-file-for-DFU.pdf

It can be generated with a python script 

import crc16
appfile = open('application.bin', 'rb')
byte_seq = appfile.read()
crc = crc16.crc16xmodem(byte_seq, 0xffff)
print '{:04X}'.format(crc & 0xffff)
print 'Remember endianness -> Byte swapping...'
print 'Add CRC at last two bytes of .dat'


The bluetooth secure methode is not possible with the standard bootloader.
So here you have to open up the watch and upload a bootloader first.
The bootloader can be created using a [ nordic SDK](https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v12.x.x/) : https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v12.x.x/

The bootloader is compiled with a public key.
You need a private_key in order to upload.


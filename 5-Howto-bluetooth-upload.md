The original firmware uses a non secure bootloader.

It can be activated by send 0x01 0x01 to 00000af6-0000-1000-8000-00805f9b34fb
(nrf connect app or with bluez-put values between quotes)

Now you can upload your application (2 files)
application.hex
application.dat

there is a script "gen_dat" that generates the application.dat for you

Zip yourapplication.zip application.hex application.dat

You can use the nordic nrf connect app to upload your application
(click dfu - icon)

Or you can use a raspberry pi, with bluez and a bluetoothstick
have a look at the uploadblue script which uses a modified python script

It does everything : 
* generate dat
* zip
* put watch in dfu
* upload

You might have to execute the script several times (or rewrite the script ;))





In order to keep on using the "original" bootloader: 

please include a method in your sketch to return to the bootloader
* reset button
* a bluetooth service

In order to switch to bootloader mode you need to :

* sd_power_gpregret_set(0xBB); //set register to value 
* NVIC_SystemReset(); //softreset




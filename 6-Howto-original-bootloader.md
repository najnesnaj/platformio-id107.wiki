The Id107 contains a bootloader. (this make installing new firmware possible)

If you send "01 01" to 00000af6-0000-1000-8000-00805f9b34fb, it switches to the bootloader.

Once in bootloader mode, you can see an upward arrow.

It will remain in bootloader mode for some time, before switching back to the application


I used a full dump of the watch :
https://github.com/goran-mahovlic/openwatch/blob/master/ID107HR/originalFirmware/fullDump/ID107HR_tekka.hex


python merge_hex.py ID107HR_tekka.hex s110_nrf51_8.0.0_softdevice.hex output.hex

python merge_hex.py output.hex application.hex output2.hex oldbootloader+sd110+app.hex


the image :  oldbootloader+sd110+app.hex contains the old bootloader, the softdevice S110 and your application  


in order to be really usuable, you have to set UICR (user information configuration registers) -- see approriate howto 

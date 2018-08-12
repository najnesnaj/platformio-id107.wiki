openocd -s /usr/share/openocd/scripts -f interface/stlink-v2.cfg -f target/nrf51_stlink.tcl  -c init -c "reset init" -c halt -c "nrf51 mass_erase" -c "program nieuwapp.hex verify" -c reset -c exit





start the debugger :

openocd -s /usr/share/openocd/scripts -f interface/stlink-v2.cfg -f target/nrf51_stlink.tcl

connect to the watch :

telnet 127.0.0.1 4444

dump image :
dump_image flash.bin 0 0x40000 

display memory content :
mdw 0x10001014 0x40


fill the non-writable memory with bootloader address :
flash fillw 0x10001014 0x0003a000 0x01

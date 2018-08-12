For stock fw, to restore UICR settings you just need to do these commands in jlink:

r h //Reset, halt

w4 4001e504 2  // Enable erase

w4 4001e50c 1  // ERASEALL

r h //Reset, halt


w4 0x10001014 0x0003a000 //Restore boot address setting in UICR



in stlink :
start the debugger:
openocd -s /usr/share/openocd/scripts -f interface/stlink-v2.cfg -f target/nrf51_stlink.tcl

open another shell :
telnet 127.0.0.1 4444

reset halt

nrf51 mass_erase

reset halt

flash fillw 0x10001004 0xFFFF00FF 0x01


example command to include in script:

openocd -s /usr/share/openocd/scripts -f interface/stlink-v2.cfg -f target/nrf51_stlink.tcl -c init -c "reset init" -c halt -c "nrf51 mass_erase" -c "program output.hex verify" -c "reset halt" -c "flash fillw 0x10001014 0x0003a000 0x01" -c "reset halt" -c init -c reset -c exit

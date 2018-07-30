get the nordic SDK 

the nrf51822 has a register "GPREGRET" that retains its value after a reset

In your sketch you have to include a service (see eg the ledswitch service of sandeep mistry) which 
-sets a value in the GPREGRET register (0xBB)
-resets the nrf51

sd_power_gpregret_set(0xBB); //in honour of Brigitte Bardot -- initiales BB

NVIC_SystemReset();




The bootloader can be modified as follows : 
components/libraries/bootloader/dfu nrf_dfu.c

__WEAK bool nrf_dfu_enter_check(void) { if (NRF_POWER->GPREGRET==0xBB){ NRF_POWER->GPREGRET = 0; //set a different value to avoid loop return true; }

(if the bootloader contains the value which was set in the sketch (0xBB), it jumps to DFU-mode)


  

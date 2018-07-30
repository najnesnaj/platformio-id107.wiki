Read [this](https://devzone.nordicsemi.com/b/blog/posts/getting-started-with-nordics-secure-dfu-bootloader)
https://devzone.nordicsemi.com/b/blog/posts/getting-started-with-nordics-secure-dfu-bootloader

In order to build a bootloader you have to download a SDK from Nordic.
There you will find under examples - dfu - bootloader_secure

download the SDK 12.3 from nordic

https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v12.x.x/

->modify secure_dfu_gcc_nrf51.ld (in this repository)

nRF5_SDK_12.3.0_d7731ad/examples/dfu/bootloader_secure/pca10028/armgcc
 secure_dfu_gcc_nrf51.ld

->modify components/boards/pca10028.h:#define BUTTON_4 4 //side button watch
PCA10028 is a demo board which has a DFU button
Pushing this button will put the device in DFU mode
The sidebutton of the smartwatch has number 4, so just put that in place.

generate private/public key

nrfutil keys display --key pk --format code priv_key.pem > dfu_public_key.c

-> copy public key to nRF5_SDK_12.3.0_d7731ad/examples/dfu/bootloader_secure 

-> modify makefile in order to point to dfu_public_key.c


-> merge the compiled program :   nrf51422_xxac_s130.hex with a softdevice

python merge_hex.py nrf51422_xxac_s130.hex s130_nrf51_2.0.1_softdevice.hex booter.hex 

-> upload booter.hex 



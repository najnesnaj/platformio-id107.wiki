An standard arduino programming environment :  Arduino ide 1.8.5, which needs some extras ....

Under File/Preferences

in field : Additional Boards Manager URLs 
-> https://sandeepmistry.github.io/arduino-nRF5/package_nRF5_boards_index.json 
-> https://micooke.github.io/package_nRF5_smartwatches_index.json

Open the Boards Manager from the Tools 
-> Board menu and install "Nordic Semiconductor nRF5 Smartwatches" 
Select your nRF5 smartwatch from the Tools Menu
-> Board menu (ID107HR)

In order to be able to use bluetooth, you need to flash a softdevice to the nrf51822. The procedure is explained on https://github.com/sandeepmistry/arduino-nRF5 (Flashing a SoftDevice)

Using the Arduino IDE Library Manager:
 Choose Sketch 
-> Include Library 
-> Manage Libraries... 
Type BLEPeripheral into the search box. 
Click the row to select the library.
Click the Install button to install the library.
RNode support for products:

https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html

https://www.seeedstudio.com/Wio-Tracker-1110-Dev-Board-for-Meshtastic-p-5914.html

### RNode Branch for iOS Sideband

iOS BLE branch, compatible with current iOS SidebandOS: [ble_nrf52_t1000e_cleanup](https://github.com/cobraPA/RNode_Firmware_iOS/tree/ble_nrf52_t1000e_cleanup)

I can provide a binary build for this, as others may not be able to build it yet.  Seeed does not seem to have released a boot loader for Arduino IDE and you will need a custom setup for now.  I will try to add more detail, or possibly one will be released.

This branch has the define for the T1000-E hardware enabled in Boards.h, search for "BOARD_SENSECAP_TRACKER_T1000E", you can also switch to the "BOARD_WIO_TRACK_1110_DEV" for the Wii Tracker Dev board (and possibly the dev kit.)

Changes:
* RX/TX transfers moved out of interrupt handler for now.  There was some complication, possibly with INT/SPI interaction, so I moved this testing version to a INT notify (RX/TXDone) and a foreground data handler.
* LED flash is modified to make it easy to distinguish from MeshTastic firmware, it will flash a led pattern every 4 sec:
* * 'R' . - . 
* * 'RB' . - .  - . . .  (bluetooth connected)
* Button press of 2 sec puts unit to sleep.  Press again to restart.
* Bluetooth (BLE) pairing to iPhone uses fixed password for now '123456'.  Phone Bluetooth should be enabled, SidebandOS will initiate pairing when started and device is unconnected to another BLE host.

Know Issues:
* SidebandOS: Short messages and announces are working.  Longer message sentences sometimes fail.  Tested with 915MHz, 250KHz, TX Pow 0, sf9 cr7.

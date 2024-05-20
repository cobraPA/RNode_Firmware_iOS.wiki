Notes on installing RNode BLE firmware

The device comes flashed with Meshtastic and attached to the iOS Meshtastic app out of the box.  It does not have a serial port (cost reduced hardware with no pins exposed and no serial line-level converter.  It comes with a new boatload manager over wifi.

To install the RNode firmware:
1. Press the front facing button for 8+ seconds so that the button turns white and blue.
1. The node will now be joinable with a computer over wifi.  Password is 'Heltec_org'.
1. Using a web browser, got to http://192.168.4.1
1. You should see 'Heltec WirelessBoot Server'.  No changes are needed here to install.
1. Using the RNode firmware, perform:
1. make firmware-heltec_capsule_v3
1. make upload-heltec-capsule_v3  (if prompted, use password '123456')

The unit should restart and be detectable with the iOS Beta SidebandOS.

Power down the unit by holding the front button for ~2-3 seconds.  Currently shipping units have a physical button that is a little hard to press.  Using your fingernail in the middle of the button or other not super sharp object will make pressing easier.  The unit is claimed waterproof, so try not to tear the button cover.

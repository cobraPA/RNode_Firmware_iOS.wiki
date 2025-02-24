RNode support for this hardware was started recently and local branches against Mark's master branch (non-iOS branches) are here and in a PR.

Hardware supported is:
* https://www.seeedstudio.com/Wio-SX1262-with-XIAO-ESP32S3-p-5982.html
* https://www.seeedstudio.com/Seeeduino-XIAO-Expansion-board-p-4746.html (Optional - has OLED display)

With dependencies for the main RNode_Firmware repo installed in Arduino IDE, you should be able to build with the target
> esp32 : XIAO_ESP32S3

Firmware checks are turned off in my local branch (xiao_esp32s3_upstream), so if you get a copy of rnodeconf from the Reticulum branch (ReticulumiOS:xiao_esp32s3_upstream), then you can provision with something like:

1. python rnodeconf.py --platform ESP32 --product eb --model dd --hwrev 1 --rom --eeprom-wipe COM4
1. python rnodeconf.py --platform ESP32 --product eb --model dd --hwrev 1 --rom COM4

(Swapping out COM4 for the port used on your local device/OS.)

I've tested local serial and it's working.  Bluetooth should be also, as it is unchanged from Mark's upstream.  For bluetooth, you will need to enable with rnodeconf or the user button.  Sample commands:

1. python rnodeconf.py --bluetooth-on --bluetooth-pair COM4
1. python rnodeconf.py --bluetooth-off COM4

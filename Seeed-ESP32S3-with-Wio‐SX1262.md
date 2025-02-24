RNode support for this hardware was started recently and local branches against Mark's master branch (non-iOS branches) are here and in a PR.

Hardware supported is:
* https://www.seeedstudio.com/Wio-SX1262-with-XIAO-ESP32S3-p-5982.html
* https://www.seeedstudio.com/Seeeduino-XIAO-Expansion-board-p-4746.html (Optional - has OLED display)

With dependencies for the main RNode_Firmware repo installed in Arduino IDE, you should be able to build with the target
> esp32 : XIAO_ESP32S3

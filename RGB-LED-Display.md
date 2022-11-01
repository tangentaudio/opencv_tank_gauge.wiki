## Purpose

The 3D printed enclosure entirely covers the float gauge, making it impossible to read the level of the tank directly.  To replace this function, a series of RGB NeoPixel style LEDs are used on the front of the gauge to provide level indication.  Additionally, the LEDs display basic status, and also will flash to call attention to low tank levels.

## LED States

![image](https://user-images.githubusercontent.com/3910098/199251338-24fdebec-a644-4bb1-b294-3116fcafa781.png)

* Initialization: a brief flash with all LEDs blue indicates the system has started up
* Level 70%-100%: green bar graph
* Level 30%-<70%: yellow bar graph
* Level 0%-<30%: flashing red bar graph


## Purpose

The 3D printed enclosure entirely covers the float gauge, making it impossible to read the level of the tank directly.  To replace this function, a series of RGB NeoPixel style LEDs are used on the front of the gauge to provide level indication.  Additionally, the LEDs display basic status, and also will flash to call attention to low tank levels.

## LED States

![image](https://user-images.githubusercontent.com/3910098/199251338-24fdebec-a644-4bb1-b294-3116fcafa781.png)

* Initialization: a brief flash with all LEDs blue indicates the system has started up
* Level 70%-100%: green bar graph
* Level 30%-<70%: yellow bar graph
* Level 0%-<30%: flashing red bar graph

### New Level Reading

When a new level reading has been produced by the computer vision process, the topmost LED will flash blue briefly, with the new level reading still displayed below.

![image](https://user-images.githubusercontent.com/3910098/199252769-902d9d31-a6aa-4a35-b674-9378f86a8f95.png)

### System Shutdown/Reboot

When you invoke a system shutdown or reboot through the tuning web page or via the REST API, the display will indicate shutdown with the lowest LED lit white.

![image](https://user-images.githubusercontent.com/3910098/199301158-632bc770-45e4-499b-b648-2d5f0539ddfe.png)



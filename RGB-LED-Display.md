## Purpose

The 3D printed enclosure entirely covers the float gauge, making it impossible to read the level of the tank directly.  To replace this function, a series of RGB NeoPixel style LEDs are used on the front of the gauge to provide level indication.  Additionally, the LEDs display basic status, and also will flash to call attention to low tank levels.

## LED States

### Initialization

When the system starts up, the LEDs briefly flash blue.

![image](https://user-images.githubusercontent.com/3910098/199248014-3f0e9065-d06c-4bb1-87ac-193c1313759f.png)

### Level Readings

#### 70% to 100%

![image](https://user-images.githubusercontent.com/3910098/199249386-b8ae42bd-4492-429f-aaa4-db42ae8289a1.png)

#### 30% to <70%

![image](https://user-images.githubusercontent.com/3910098/199250017-90b1f1de-81f8-4308-80c1-c42e852468e6.png)

## Requirements

* Micro SD Card, at least 8GB.  Use a high quality card such as SanDisk Industrial.
* USB Micro SD Card reader
* [Mini HDMI Cable](https://www.adafruit.com/product/2775) for video out of the Pi Zero W
* [USB OTG cable](https://www.adafruit.com/product/1099) to plug keyboard into Pi Zero W
* USB keyboard
* Raspberry Pi 3 or 4 (optional)
* [Full-Sized HDMI Cable](https://www.adafruit.com/product/608) (Pi 3) or [Micro HDMI Cable](https://www.adafruit.com/product/1322) (Pi 4).
* [Pi 4 power supply](https://www.adafruit.com/product/4298) (optional if using Pi 4 for installation).

The installation process is much faster if you can use a spare Pi 3 or Pi 4 with more memory and more cores.  The Pi Zero W is single-core, limited to 512MB RAM, and quite sluggish for basic operations.  However, if all you have is the Pi Zero W, you can still install everything as long as you're patient.

## Install Raspberry Pi Lite OS

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to install Raspberry Pi OS **Lite 32-bit** on a micro SD card.  It's important to install the 32-bit version, as there are some incompatibilities with the 64-bit version of the OS and the dependencies used in this project.  You also want to be sure to use the _Lite_ version, which removes the X desktop.

One of the major benefits of using the Pi Imager software is that it offers configuration of several key settings before flashing the card.  This can allow the Pi to boot up and join a network without having a keyboard and monitor connected.  To access these configuration settings, click the ⚙️ icon in the lower right.

Configure the image similar to below, but make sure to set your correct wifi SSID/password.

![image](https://user-images.githubusercontent.com/3910098/198881107-346e6ba0-0c77-42c3-993d-15807b3a2e01.png)

Once you've got things configured, write the image.  The writing process should be fairly quick, as the Lite OS is quite small.  Once completed, safely eject the card from your PC and install it into the Pi that you will use for installation.

## Configure Basic System Settings

With the keyboard and monitor plugged into the Pi, power it up and wait for it to boot.

The installer will prompt to select the keyboard type, and then ask to create a user account.  Set up an account called `gauge` with a password that you will remember.

The installer will finish and provide a login prompt.  Log in with the `gauge` account you just created.

Run `sudo raspi-config`.  For full documentation of this program, see [the official `raspi-config` documentation](https://www.raspberrypi.com/documentation/computers/configuration.html)

Configure the following options:
* Wireless LAN - System Options->Wireless LAN
* Hostname - change to `gauge-reader` or something similar
* Enable network at boot option
* Enable SSH - Interface Options->SSH
* Enable Legacy Camera support - Interface Options->Legacy Camera
* Expand filesystem




## Install Prerequisites

## Clone Repository

## Create Database

## Install Services





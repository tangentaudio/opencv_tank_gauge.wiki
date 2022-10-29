# OpenCV Tank Gauge Reader

## Introduction
Welcome to the OpenCV Tank Gauge Reader project.  This project aims to provide the necessary elements to build a non-intrusive fuel oil tank gauge reader using standard off-the-shelf parts and some easy 3D prints.  It's not necessarily a beginner-friendly project, but most hobbyists with experience in 3D printing, electronics, and Linux/Pi should be fine.

## Electronics

You will need the following items.  Note that many of the items may be substituted for similar items, though it may imply changing the mechanical design.

* [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)
* [Official Raspberry Pi Camera v2](https://www.raspberrypi.com/products/camera-module-v2/)
* [Quality micro USB Power Supply](https://www.raspberrypi.com/products/micro-usb-power-supply/)
* [DC-DC adjustable boost converter (5V to 12V)](https://www.amazon.com/dp/B07RNBJK5F)
* [(Qty 2) 40x20mm white 12V COB LED panel](https://www.amazon.com/Grandview-48-SMD-Adapter-Festoon-40mmX20mm-10PCS/dp/B0716B81LK/)
* [(Qty 2) NeoPixel style 8-LED sticks](https://www.amazon.com/dp/B09YTZ12BX)
* Misc wire, solder, etc.

Jump to the [Electronics Assembly](Electronics Assembly) page for more details.

## Software 
The software is primarily written in Python, and is split into distinct processes that each handle a specific function.  Configuration parameters are stored in a SQLite3 database, and the software modules communicate with each other using Redis.

### Modules
* CV module (`gauge.py`) - Responsible for image capture and computer vision processing.  It produces a preview image (encoded jpeg) and an averaged tank level reading.
* Display module (`display.py`) - Responsible for driving NeoPixel RGB LEDs to show status and tank level.
* Home Assistant module (`hass.py`) - Responsible for updating Home Assistant with tank level readings.
* Web app (`webapp/`) - A very basic Flask/HTML5/Javascript web front end that allows real-time tuning of CV parameters, showing a live camera image, and providing a basic REST API.

### Installation

Jump to the [software installation page](Software-Installation) to read about how to set up the software on your Pi.


# OpenCV Tank Gauge Reader

## Introduction
Welcome to the OpenCV Tank Gauge Reader project.  This project aims to provide the necessary elements to build a non-intrusive fuel oil tank gauge reader using standard off-the-shelf parts and some easy 3D prints.  It's not necessarily a beginner-friendly project, but most hobbyists with experience in 3D printing, electronics, and Linux/Pi should be fine.

## Electronics

Jump to the [Electronics Assembly](Electronics-Assembly) page for more details.

## Mechanical

You will need access to a 3D printer and specific filament to build this project.  I used a Prusa Mk3 for the prototypes with great success.

Jump to the [Mechanical Assembly](Mechanical-Assembly) page for more details.

## Software 
The software is primarily written in Python, and is split into distinct processes that each handle a specific function.  Configuration parameters are stored in a SQLite3 database, and the software modules communicate with each other using Redis.

### Modules
* CV module (`gauge.py`) - Responsible for image capture and computer vision processing.  It produces a preview image (encoded jpeg) and an averaged tank level reading.
* Display module (`display.py`) - Responsible for driving NeoPixel RGB LEDs to show status and tank level.
* Home Assistant module (`hass.py`) - Responsible for updating Home Assistant with tank level readings.
* Web app (`webapp/`) - A very basic Flask/HTML5/Javascript web front end that allows real-time tuning of CV parameters, showing a live camera image, and providing a basic REST API.

### Installation

Jump to the [software installation page](Software-Installation) to read about how to set up the software on your Pi.


## Structure

The software is primarily written in Python, and is split into distinct processes that each handle a specific function.  Configuration parameters are stored in a SQLite3 database, and the software modules communicate with each other using Redis.

### Computer Vision (CV) module - [`gauge.py`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/cv/gauge.py)

This module is responsible for image capture and computer vision processing, producing a preview image and averaged gauge levels as output.  The module is configured by a set of parameters which are pulled from Redis.  These values are injected into Redis from the web app, discussed below.

This module runs in a continuous loop:

* Captures a frame from the Pi camera in 800x608 resolution
* Performs a sequence of computer vision (CV) processing steps to find the pixel locations of the indicator and the percentage scale markings
* Interpolates the pixel locations of the indicator and scale markings, producing a percentage reading
* Averages many readings together to produce a final level output
* Injects a JPEG-encoded tuning preview image into Redis every frame showing detected regions and other helpful data
* Publishes messages on Redis using its pub-sub mechanism to alert other modules that a new frame and/or level data are available

The primary interface of this 

* Display module (`display.py`) - Responsible for driving NeoPixel RGB LEDs to show status and tank level.
* Home Assistant module (`hass.py`) - Responsible for updating Home Assistant with tank level readings.
* Web app (`webapp/`) - A very basic Flask/HTML5/Javascript web front end that allows real-time tuning of CV parameters, showing a live camera image, and providing a basic REST API.


## Web Interface

### Real-Time Tuner

![Tuner Web Page](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/doc/tuner.png)
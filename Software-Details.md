## Structure

The software is primarily written in Python, and is split into distinct processes that each handle a specific function.  Configuration parameters are stored in a [SQLite3](https://www.sqlite.org/index.html) database, and the software modules communicate with each other using [Redis](https://redis.com/).

### Computer Vision (CV) module - [`gauge.py`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/cv/gauge.py)

This module is responsible for image capture and computer vision processing, producing a preview image and averaged gauge levels as output.  The module is configured by a set of parameters which are pulled from Redis.  These values are injected into Redis from the web app, discussed below.

This module runs in a continuous loop:

* Pulls fresh configuration values from Redis
* Captures a frame from the Pi camera in 800x608 resolution
* Performs a sequence of computer vision (CV) processing steps to find the pixel locations of the indicator and the percentage scale markings
* Interpolates the pixel locations of the indicator and scale markings, producing a percentage reading
* Averages many readings together to produce a final level output, and injects it into Redis
* Injects a JPEG-encoded tuning preview image into Redis every frame showing detected regions and other helpful data
* Publishes messages on Redis using the pub-sub mechanism to alert other modules that a new preview frame and/or level data are available


### Display module - [`display.py`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/clients/display.py)

This simple module is responsible for driving NeoPixel-style WS2812 RGB LEDs to show simple animated LED patterns indicating status and tank level.  The WS2812 LEDs are driven directly from a GPIO pin on the Pi, which is made possible by the [Adafruit NeoPixel Pi Library](https://learn.adafruit.com/neopixels-on-raspberry-pi).  This library does some clever tricks to use hardware on the processor to produce stable timing output for the NeoPixel LEDs.  In order to access the low-level hardware to accomplish this, this process must run as root - one of the main reasons it's split out from other components in this system.

This module runs in a continuous loop:

* Spin off a thread that generates simple LED animations based on system state and level data
* Main task listens on Redis for published messages that indicate new level data available
* When new data is available, update the LED thread with the new state and level information



* Home Assistant module (`hass.py`) - Responsible for updating Home Assistant with tank level readings.
* Web app (`webapp/`) - A very basic Flask/HTML5/Javascript web front end that allows real-time tuning of CV parameters, showing a live camera image, and providing a basic REST API.


## Web Interface

### Real-Time Tuner

![Tuner Web Page](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/doc/tuner.png)
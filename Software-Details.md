## Structure

The software is primarily written in Python, and is split into distinct processes that each handle a specific function.  Configuration parameters are stored in a SQLite3 database, and the software modules communicate with each other using Redis.

* CV module (`gauge.py`) - Responsible for image capture and computer vision processing.  It produces a preview image (encoded jpeg) and an averaged tank level reading.
* Display module (`display.py`) - Responsible for driving NeoPixel RGB LEDs to show status and tank level.
* Home Assistant module (`hass.py`) - Responsible for updating Home Assistant with tank level readings.
* Web app (`webapp/`) - A very basic Flask/HTML5/Javascript web front end that allows real-time tuning of CV parameters, showing a live camera image, and providing a basic REST API.


## Web Interface

### Real-Time Tuner

![Tuner Web Page](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/doc/tuner.png)
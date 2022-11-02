## Access Token

This `hass.py` module needs a Home Assistant "Long-Lived Access Token" in order to access the API.  The token is stored in a file, `clients/token.hass`.  The [Installation](https://github.com/tangentaudio/opencv_tank_gauge/wiki/Software-Installation#set-up-home-assistant-token) guides you through installing the token during setup.

## Tank Level Entity

The `hass.py` module creates the tank level entity in Home Assistant when it connects successfully via the API.  Presently the name of the entity is hard coded as `sensor.oil_tank_level`.  It should show up in the **Developer Tools->States** if you search for it, once the gauge reader software is up and running.

![image](https://user-images.githubusercontent.com/3910098/198900840-4759a04b-feb2-4e4c-8521-56f93d332fb6.png)

## Creating Notifications

### Threshold Sensors

The [Threshold](https://www.home-assistant.io/integrations/threshold/) integration is a helpful component for creating a binary sensor based on the value of an analog sensor.  A Threshold Sensor can be set up to be TRUE if another sensor's value is above or below a value, or within a certain range.  Additionally, Threshold Sensors have a configurable Hysteresis value, which will help prevent the output from changing rapidly when readings are noisy and near the threshold values configured.  In my Home Assistant installation, I have threshold sensors configured for below 50% and below 25%.

To create a Threshold Helper, go to **Settings->Devices & Services->Helpers** and click **CREATE HELPER**.  Choose _Threshold_ from the list and set it up similar to the following:

![image](https://user-images.githubusercontent.com/3910098/199286608-ad68455c-5141-44fa-99b0-8bfe844acd2c.png)

### Automation for Notification

Once you have configured a Threshold Sensor, it's easy to build an automation based on the Threshold Sensor entering a certain state.  For example, I choose to send a notification when my tank level dips below 50%. 

Navigate to **Settings->Automations & Scenes** and click **CREATE AUTOMATION**.  Start with an empty automation.

Add a **State Trigger** and choose one of your threshold sensors as the Entity.  Configure it to trigger when the state changes from `off` to `on`.

![image](https://user-images.githubusercontent.com/3910098/199288756-4081a17a-5956-47d4-a870-70a4587dc031.png)

Next, add **Call Service** action, and configure it for `Notifications: Send a persistent notification`.  Enter a message that you'd like to send along with the notification.

![image](https://user-images.githubusercontent.com/3910098/199289130-cd3e9ae9-2925-4bd5-97fa-5f249070dc56.png)

Click **SAVE**, and that's it.  Your automation should be in place!

Obviously, you can get a lot more complex and fancy with threshold sensors and automations.  You might consider trying the following:

* Send yourself a notification when your tank gets filled
* Instead of sending a single notification when the tank level drops below a level, notify yourself every day at a certain time if the tank is below a level to remind yourself to call for a delivery.
* Use a voice assistant to play an announcement in the house at a certain time of day when the tank is low
* Email or send an SMS message directly to your oil provider when the tank is below a certain level

## Dashboard

It's easy to set up a dashboard element to show the current oil tank level, a graph of recent history, and provide a means to view the preview image.

![image](https://user-images.githubusercontent.com/3910098/199280850-7d91fcb9-cc53-4148-89a6-8d69d434e208.png)

I like to use a few custom Lovelace cards, but you can adapt the example to use built-in ones if you choose.  These should all be available via HACS.

* [vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card)
* [mushroom cards](https://github.com/piitaya/lovelace-mushroom)
* [mini-graph-card](https://github.com/kalkih/mini-graph-card)
* [collapsable cards](https://github.com/RossMcMillan92/lovelace-collapsable-cards)

Example dashboard yaml code below.  Note that you may need to adjust the preview and tuning URLs for your Raspberry Pi address.

```
type: custom:vertical-stack-in-card
cards:
  - type: gauge
    entity: sensor.oil_tank_level
    unit: '%'
    min: 0
    max: 100
    severity:
      green: 60
      yellow: 40
      red: 1
    needle: false
    name: Fuel Oil Tank
  - type: custom:mushroom-entity-card
    entity: sensor.oil_tank_level
    primary_info: last-updated
    icon: mdi:gauge
    secondary_info: none
    icon_type: none
    layout: vertical
  - type: custom:mini-graph-card
    entities:
      - entity: sensor.oil_tank_level
    hours_to_show: 672
    points_per_hour: 1
    aggregate_func: max
    name: Oil Tank Level (28 Day)
    show:
      graph: line
      fill: false
      y_axis: primary
      legend: false
      state: false
    icon: mdi:gauge
    smoothing: true
    line_width: 3
    color_thresholds:
      - value: 0
        color: '#aa0000'
      - value: 30
        color: '#aaaa00'
      - value: 60
        color: '#00aa00'
  - type: custom:collapsable-cards
    title: Gauge OpenCV Processing
    cards:
      - type: iframe
        url: http://user:password@gauge-reader.local:8080/
        aspect_ratio: 75%
      - type: button
        icon: mdi:open-in-new
        icon_height: 16px
        name: Open tuning web page
        tap_action:
          action: url
          url_path: http://gauge-reader.local:8080/tune
```
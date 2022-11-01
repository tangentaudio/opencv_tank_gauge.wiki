## Focus the Camera

The Raspberry Pi Camera v2 is a fixed-focus camera, and it comes from the factory focused at infinity, which is no good for close-up objects like our gauge.  The Pi camera can, however, be refocused with a little care and a pair of tweezers or other small tool.  

![image](https://user-images.githubusercontent.com/3910098/198893555-ab27396c-f5d3-43e0-9acf-6b835b7661da.png)

The inner element of the lens can be turned, which in turn moves the lens closer or further away from the sensor, changing the focus of the optical system.  Most of the Pi cameras come set and lightly glued, so turning the lens initially will take a bit of force to break the glue bond.

It's easiest to work with the camera assembly slid to the top of the adjustment slot on the rear of the enclosure body.  This way, the focus ring is easily accessible with tweezers.

![image](https://user-images.githubusercontent.com/3910098/198856444-998ea8e2-da69-422a-b508-491eb7c0c576.png)

If you want to focus the camera on your bench instead of near your oil tank, you'll need an item to focus on that's similar size and shape to the gauge vial.  I used a tube of lip balm.  With the camera and electronics connected, you can run the system with the lid off so that the camera can be focused.

Assuming you have successfully completed the [software installation](Software-Installation) process, you can pull up a preview image from the camera by opening `http://gauge-reader.local:8080/` in your browser.  You may need to use the IP instead of the local name.  If everything is working right, you should get a camera image in your browser that updates about once per second.  You will also see red and green boxes on the image, which you can ignore for now.  Use the image to adjust the focus ring.  Take your time and work slowly!  The lens is delicate, and it takes fine movements to get the focus dialed just right.

![image](https://user-images.githubusercontent.com/3910098/198893751-07dba7f1-5271-4508-9a73-63751fcdc39d.png)

Once you are satisfied that you have achieved clear focus on the bench, slide the camera down to approximately the 1/3 height position.  You will set the final height once the unit is installed on your gauge.

Shut down the Pi by navigating to the URL `http://gauge-reader.local:8080/api/shutdown`, wait a moment, and then you are free move it to your oil tank location.

## Set the Camera Height

Boot the system back up and open the preview page again.  Observe the vertical positioning of the image in the preview.  Adjust the camera height so it looks similar to the photo below.  Ideally, you want to see the entire gauge, and not much of the "floor" of the enclosure.  Once it's set to the proper position, tighten the two camera slider screws to lock it in place.

![image](https://user-images.githubusercontent.com/3910098/198895108-0fe4c5df-4a8f-4bd2-aa8e-34ecdffd52bf.png)

## Tuning

The final step is calibrating the image processing parameters so the algorithm can properly detect the legend lines and the indicator position.  To get started, open a browser window to the tuning page at `http://gauge-reader.local:8080/tune` and you should be greeted with a page that looks similar to this:

![image](https://user-images.githubusercontent.com/3910098/198895320-71335780-1edb-4004-8a3b-cb1202456674.png)

### Tuning Parameters

There are about a dozen parameters that you can adjust to configure the computer vision processing.  They are arranged in three groups under the preview image.  From left to right, the groups are:

* Global Settings - White items
  * **Rotate Angle**: allows minor corrections to the tilt of the gauge in the overall image by rotating the entire image before processing.
  * **Average Window Size**: controls how many level readings are averaged together to make a new value report.
  * **Level Max Deviation**: controls how far a single reading may deviate from the others in an averaging window before it is discarded.
* Indicator Processing - Red items and boxes
  * **Indicator Crop X1, Y1**: together these control the upper left corner of the red box, which bounds where the algorithm will try to find the red indicator.
  * **Indicator Crop X2, Y2**: together these control the lower right corner of the red box.
  * **Indicator Blur**: controls how much blur factor to apply to the masked image, which can aid contour detection for the indicator.
  * **Indicator Threshold Level**: sets a threshold that is used to detect the presence of the indicator, shown in white inside the red box.
* Scale Processing - Green items and boxes
  * **Scale Crop X1, X2**: together these control the left and right sides of the green box, which bounds where the algorithm will try to find the scale (tick marks).  The Y values for these bounds are taken from the Indicator Crop Y values above.
  * **Scale Blur**: controls the blur factor for the masked image during scale detection.
  * **Scale Threshold Level**: sets a threshold used to detect the presence of the indicator, shown in white inside the green box.

### Tuning Process

1. _Start by setting the crop locations for the indicator._ It's best if your indicator box includes some of the clear part of the window next to the gauge marking text, so the gauge will never be entirely hidden by the scale markings.
2. _Set the crop location for the scale._  It's preferable for it to be a narrow sliver of the overall gauge width.  I use the far right side of the gauge window.
3. _Tweak the rotation angle if necessary._  With the bounding boxes over the gauge, it should be more obvious if the camera view is slightly tilted. If you make drastic angle adjustments, you might need to go back to steps 1 and 2.
4. _Set the threshold for the indicator._  Low numbers make it more sensitive. If a relatively stable white overlay is shown directly over the physical indicator within the red bounding box, the calibration is correct.
5. _Set the threshold for the scale._  Low numbers make it less sensitive (opposite to above).  You want the five indicator lines to be cleanly detected and shown in white within the green bounding box.  
6. _Tweak the blur factors for both the indicator and the scale._  Experiment with these values to see if they help produce more solid-looking white detection areas within the red and green bounding boxes.
7. Generally you can leave the average window size and the max deviation values alone.

If the algorithm is detecting the required contours properly, the preview display should show five green indicators for 0% through 100%, as well as a red indicator with a calculated percentage for the indicator position.  These items will not display if the necessary contours are not detected by the algorithm.

The preview also shows some other helpful information, as long as all contours are detected.  The column of numbers of the left fills in a new reading every frame, and represents the raw values in the averaging window.  The column directly to the right represents the last averaging window _with the outliers removed_, so it may be shorter than the configured averaging window.  The numbers on the right of the image represent the last mean, standard deviation, and averaged value (with outliers removed).

This informational display can be used to see how stable your readings are, and give you some indication of whether you need to do more tuning or make lighting adjustments.  Below shows my system, tuned to produce stable level readings.

![image](https://user-images.githubusercontent.com/3910098/198896642-6c4641ba-7882-49be-9993-07870aa4a215.png)

## Next Steps

Now you might want to move on to setting up [Home Assistant](Home-Assistant) for cool dashboards and tank level notifications.  You might also want to read about the [RGB LED Display](RGB-LED-Display), so you understand what the various displays mean.
## Wiring Diagram

![image](https://user-images.githubusercontent.com/3910098/198899416-05c136d3-f2fa-4a3b-9313-5023e88eaccf.png)

## Raspberry Pi Zero W Pinout

![image](https://user-images.githubusercontent.com/3910098/198899490-5ad49d3b-08f3-412a-854f-ad8e438c7ed1.png)


## Bill of Material

You will need the following items.  Note that many of the items are generic and available from many sources like eBay, AliExpress, Amazon, etc.

* [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) - preferably without the header soldered on.
* [Official Raspberry Pi Camera v2](https://www.raspberrypi.com/products/camera-module-v2/)
* [Pi Zero camera cable, 150mm length](https://www.adafruit.com/product/3157)
* [Quality micro USB Power Supply](https://www.raspberrypi.com/products/micro-usb-power-supply/)
* [DC-DC adjustable boost converter (5V to 12V)](https://www.amazon.com/dp/B07RNBJK5F)
* (Qty 2) [40x20mm white 12V COB LED panel](https://www.amazon.com/Grandview-48-SMD-Adapter-Festoon-40mmX20mm-10PCS/dp/B0716B81LK/)
* (Qty 2) [NeoPixel sticks 8-RGB](https://www.adafruit.com/product/1426)
* [0.1" Prototyping Perfboard](https://www.amazon.com/DEYUE-Double-sided-Prototyping-Solder-able-Protoboards/dp/B07FFDFLZ3/) - optional
* 3-pin header and plug - optional
* (Qty 2) Surface mount 0603 150 ohm resistors
* Misc small gauge wire in multiple colors, solder, heat shrink tubing, etc.

## Modify and wire the COB LEDs

The COB LED modules have surface-mount current limiting resistors on them.  As shipped, mine were 15 ohm, making the panels blindingly bright and very power hungry.  Remove the stock resistors and replace with 150 ohm to significantly reduce brightness and current draw.

Desolder the existing power leads from the COB modules.  Cut four lengths of red and black wire - approx 1 inch and 6 inches. Strip all ends about 1/4 inch.  Twist the long and short red leads together and solder.  Repeat the same for the black.  Tin the remaining ends of the wires.   Solder the short leads to one COB module, and the twisted junction to the other.  Ensure you connect the red wires to the POSITIVE(+) and the black to the NEGATIVE(-).  Apply a short length of heat shrink tubing to the long wires and shrink it close to the COB modules.

![image](https://user-images.githubusercontent.com/3910098/198897520-f01f635f-be05-4928-ba9c-7488e91d3916.png)

Use a bench power supply or other means to test the pair of COB modules by applying 12V to the new wiring and ensure both light up as expected.

## Mount the DC-DC converter module

This is an optional step, but it helps tidy up the electronics.  If you choose not to mount the converter, consider sleeving it with a piece of large heat shrink tubing instead.

Cut a small piece of prototyping perfboard and solder the input and output pins of the DC-DC converter module through the board using stripped wire or cut component legs.  They won't line up with the 0.1" holes in the perfboard, but you can get pretty close by bending the wires.  The end result needs to fit on the standoffs of the 3D printed lid component.  The standoffs are located on 0.1" spacings, making it easy to drill out a couple of the holes of the perfboard for mounting.  You should end up with something similar to below.

![image](https://user-images.githubusercontent.com/3910098/198897505-c4786dc4-47b7-404b-85eb-5235ad156c5d.png)


## Wire the DC-DC converter

Using short lengths of red and black wire, connect the DC-DC input to the Raspberry Pi 5V and GND lines respectively, as shown in the wiring diagram.  With a voltmeter attached to the output of the DC-DC converter, apply power to the Pi and adjust the potentiometer until the DC-DC output is 12V.

After mechanical assembly, you can solder the COB LED wires to the DC-DC outputs, observing polarity of course.

## Wire the RGB NeoPixel Sticks

Carefully align the rear of two neopixel sticks so that DIN is adjacent to DOUT.  Using four small lengths of jumper wire, solder the boards together.  Prepare a 3-conductor wire harness (red, black and yellow suggested) to carry 5V, GND and DATA to the NeoPixel sticks.  You may choose to also include a mating 3 pin connector and plug to make it easier to remove the top lid containing the NeoPixels.  The wire harness must be long enough to reach from the bottom part of the upper lid, to the Pi board, but not have so much extra wire that it's difficult to assemble the lid.

Observe the wiring diagram for correct pin connections from the NeoPixels to the Raspberry Pi, and see the [NeoPixel Mechanical Installation](https://github.com/tangentaudio/opencv_tank_gauge/wiki/Mechanical-Assembly#neopixel-installation) section for better detail on wire routing and order of assembly.

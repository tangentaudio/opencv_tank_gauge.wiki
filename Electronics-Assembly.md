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

Desolder the existing power leads from the COB modules.  Cut four lengths of red and black wire - 2 inches and 6 inches. Strip all ends about 1/4 inch.  Twist the long and short red leads together and solder.  Repeat the same for the black.  Tin the remaining ends of the wires.   Solder the short leads to one COB module, and the twisted junction to the other.  Ensure you connect the red wires to the POSITIVE(+) and the black to the NEGATIVE(-).

Use a bench power supply or other means to test the pair of COB modules by applying 12V to the new wiring and ensure both light up as expected.



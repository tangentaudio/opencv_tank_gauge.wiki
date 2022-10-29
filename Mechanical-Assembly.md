## Bill of Materials

* (Qty 6) [12mm x 2mm rare earth magnets](https://www.amazon.com/gp/product/B07BK7SZD3/)
* [Matte White PLA filament](https://www.amazon.com/dp/B09G8HDL1Q)
* PETG filament (any color)
* M2.5 screws (TBD)
* M2.5 brass insert nuts (TBD)
* (Qty 3) 10-24 x 1/2" socket head cap screws
* Thin EVA foam or similar
* Cyanoacrylate adhesive (aka super glue)

## Tools

* 3D Printer
* X-Acto style knife for cutting foam and parts cleanup
* Sandpaper or emery board for parts fitting and cleanup 
* Screwdrivers and hex drivers
* Needle nose pliers
* Heat gun (for hot-insert brass nuts)

## 3D Printed Parts

The custom enclosure requires many hours of 3D printing, but all parts have been designed to be fairly easy to print with minimal or no supports.  A single color PLA filament should work fine for the entire design, though I chose to print a couple of parts in PETG for durability, and an alternate color PLA for aesthetics.

Detail is not particularly critical for any of these parts, so I chose to print them all in 0.30mm DRAFT mode on my Prusa Mk3.  The only part that needs supports is the camera mount.  Other parts will print fine without supports if oriented as shown in the images.

The STL files are located in the Git repository under the `mechanical` directory.

### Base Mount (`BaseMount.stl`)

This part is printed in PETG for flexibility and durability, since it is bolted to the oil tank gauge and may see flexing.  You can probably get away with printing it in PLA if you're careful.

![image](https://user-images.githubusercontent.com/3910098/198837163-16d03325-284a-40ff-a18a-93486eb6f243.png)

### Base Cover (`BaseCover.stl`)

This is a simple part printed in matte white PLA, which slides over the gauge to cover up the base once the base mount has been installed.

![image](https://user-images.githubusercontent.com/3910098/198837135-cb9e585a-3bcf-4bff-9d3a-ded7489839d0.png)

### Wall Structure (`WallStructure.stl`)

This is the largest print for the project, but it's a fairly easy one.  This part must be printed in white filament, or you must paint the inside of it white if you use another color of PLA.  Don't print it in PETG if you need to paint it.  The interior color is critical because it's a factor for the computer vision and lighting.

![image](https://user-images.githubusercontent.com/3910098/198837115-26ccb5c1-c979-47c0-849f-a866b61f8f4c.png)

### Lower Lid (`LidLower.stl`) and Mid Lid (`LidMid.stl`)

These parts should be printed in the same white PLA as the wall structure above.  The inside of the lower lid should be painted white if you use a different color.  These two parts get glued together with cyanoacrylate adhesive once printed, with the two flat sides shown against the build plate mating together.

![image](https://user-images.githubusercontent.com/3910098/198836969-7d8e00b4-6805-4029-91a9-0261766704a2.png)

### Top Lid (`LidTop.stl`)

This is another large part, but it's also an easy print.  I chose to print this in a dark color PLA, but almost anything will work.

![image](https://user-images.githubusercontent.com/3910098/198837315-aac2aa96-2562-45f5-8e7b-caa140d65bc8.png)

### Camera Mount (`CameraMount.stl`)

This part is the only one that needs supports, as there are protruding features on the two large sides of the part.  I chose to print this in PETG, but PLA would probably work fine.

![image](https://user-images.githubusercontent.com/3910098/198837392-1ce3d846-29aa-456c-9d8a-6408a7fa320b.png)


### Enclosure Rendering

![Enclosure Rendering](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/enclosure.png)
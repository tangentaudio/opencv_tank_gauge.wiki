## Requirements

The mechanical design of this project is only suitable (without modification) for a [Scully Twis-Lok](https://scully.com/product/twis-lok-gauge/) oil tank gauge.

![image](https://user-images.githubusercontent.com/3910098/198849236-c68ebfc0-9dc6-403d-8e05-75f4fb2397c8.png)

There are many types of gauges and vials in the wild.  The concepts and software of this project could easily be applied to other models, but it's beyond the scope of this project to support every type.

![image](https://user-images.githubusercontent.com/3910098/198849002-b13c4828-b9b0-420b-87ae-323062d04406.png)

Start by inspecting your gauge vial.  If it's short and stubby like the middle image, this design definitely won't work without major changes.  It's designed to work with the style on the left, and it _may_ work with the style on the right, but might require a modified base plate design.  If in doubt, 3D print the [Base Mount](https://github.com/tangentaudio/opencv_tank_gauge/wiki/Mechanical-Assembly#base-mount-basemountstl) part first - a quick and easy print.  Test this for fitment before proceeding.

![image](https://user-images.githubusercontent.com/3910098/198849143-405a357d-3fa3-4b7f-83a0-dd3badf77235.png)

## Vial Modification

Slight modification of the clear plastic vial helps improve the computer vision process dramatically. By removing half of the painted markings with isopropyl alcohol and a rag, it removes markings that might "confuse" the computer vision algorithm.  If you're uncomfortable modifying your current vial, you can get a [replacement gauge vial](https://www.amazon.com/Equipment-6495-Tank-Gauge-Vial/dp/B0057HNH1U) online or from your oil supplier.  My old vial was cracked from prior over-tightening, so it was worth replacing as part of this project.

It's best to fully assemble the project before you modify your vial, as the exact positioning of the vial and 3D printed parts will vary from installation to installation.  By assembling everything first, you can easily tape off the side of the vial that faces the camera, and remove the markings on the opposite side.  I removed markings on two vials fairly easily with some 90% isopropyl, a paper towel, and a little bit of patience.  The black paint used is not very tenacious and came off easily, especially on the newer replacement vial I bought online.

## Bill of Materials

* [Matte White PLA filament](https://www.amazon.com/dp/B09G8HDL1Q)
* Alternate color PLA filament (optional, any color - I used dark gray)
* PETG filament (optional, any color - I used green)
* M2.5 screws (TBD)
* M2.5 brass insert nuts (TBD)
* (Qty 3) 10-24 x 1/2" socket head cap screws
* (Qty 6) [12mm x 2mm rare earth magnets](https://www.amazon.com/gp/product/B07BK7SZD3/)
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

The custom enclosure requires many hours of 3D printing, but all parts have been designed to be easy to print with minimal or no supports.  A single color PLA filament should work fine for printing the entire design, but I chose to print a couple of parts in PETG for durability, and an alternate color PLA for the cover part, for aesthetic reasons.

Detail is not particularly critical for any of these parts, so I chose to print them all in 0.30mm DRAFT mode on my Prusa Mk3.  The only part that needs supports is the camera mount.  Other parts should print fine without supports if oriented as shown in the images.

The STL files are located in the Git repository under the [`mechanical/`](https://github.com/tangentaudio/opencv_tank_gauge/tree/main/mechanical) directory.

### Base Mount - [`BaseMount.stl`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/BaseMount.stl)

This part is printed in PETG for flexibility, since it is bolted to the oil tank gauge and may see some minor flexing.  You can probably get away with printing it in PLA if you're careful when you attach it to the tank gauge.

![image](https://user-images.githubusercontent.com/3910098/198837163-16d03325-284a-40ff-a18a-93486eb6f243.png)

### Base Cover - [`BaseCover.stl`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/BaseCover.stl)

This is a simple part printed in matte white PLA, which slides over the gauge vial to cover up the vial base, once the base mount has been installed.

![image](https://user-images.githubusercontent.com/3910098/198837135-cb9e585a-3bcf-4bff-9d3a-ded7489839d0.png)

### Wall Structure - [`WallStructure.stl`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/WallStructure.stl)

This is the largest print for the project, but it's a fairly forgiving one.  This part should be printed in matte white PLA.  If you can't source matte white PLA, print it in another color of PLA and paint the inside with flat white paint suitable for plastics.  Don't print it in PETG if you need to paint it, as the paint will not stick.  The interior color of this part is critical because it helps reflect and diffuse the camera lighting.

![image](https://user-images.githubusercontent.com/3910098/198837115-26ccb5c1-c979-47c0-849f-a866b61f8f4c.png)

### Lower Lid ([`LidLower.stl`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/LidLower.stl)) and Mid Lid ([`LidMid.stl`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/LidMid.stl))

These two parts should be printed in the same white PLA as the wall structure above.  The inside of the lower lid should be painted flat white if you must use a different color.  

![image](https://user-images.githubusercontent.com/3910098/198836969-7d8e00b4-6805-4029-91a9-0261766704a2.png)

### Top Lid - [`LidTop.stl`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/LidTop.stl)

This is another large part, but it's also an easy print.  I chose to print this in a dark gray PLA for my prototype because it looks cool, but almost anything will work.

![image](https://user-images.githubusercontent.com/3910098/198837315-aac2aa96-2562-45f5-8e7b-caa140d65bc8.png)

### Camera Mount - [`CameraMount.stl`](https://github.com/tangentaudio/opencv_tank_gauge/blob/main/mechanical/CameraMount.stl)

This part is the only one that needs supports, as there are protruding features on the two broad sides of the part.  I chose to print this part in PETG, but PLA should work fine if you're careful with assembly.

![image](https://user-images.githubusercontent.com/3910098/198837392-1ce3d846-29aa-456c-9d8a-6408a7fa320b.png)

## Assembly

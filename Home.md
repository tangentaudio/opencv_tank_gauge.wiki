# OpenCV Tank Gauge Reader

## Introduction
Welcome to the OpenCV Tank Gauge Reader project.  This project aims to provide the necessary elements to build a non-intrusive fuel oil tank gauge reader using standard off-the-shelf parts and some easy 3D prints.  It's not necessarily a beginner-friendly project, but most hobbyists with experience in 3D printing, electronics, and Linux/Pi should be fine.

## Requirements

The mechanical design for this project is only suitable as-is for a [Scully Twis-Lok](https://scully.com/product/twis-lok-gauge/) oil tank gauge.  The concepts and software could easily be applied to other models, but it's beyond the scope of this project to work with every type of gauge available.

![image](https://user-images.githubusercontent.com/3910098/198849002-b13c4828-b9b0-420b-87ae-323062d04406.png)

Start by inspecting your gauge vial.  If it's short and stubby like the middle image, this project definitely won't work without major changes.  It's designed to work with the style on the left, and it _may_ work with the style on the right, but might require a modified base plate design.  If in doubt, 3D print the [Base Mount](https://github.com/tangentaudio/opencv_tank_gauge/wiki/Mechanical-Assembly#base-mount-basemountstl) part first - a quick and easy print.  Test this for fitment before proceeding.

![image](https://user-images.githubusercontent.com/3910098/198849143-405a357d-3fa3-4b7f-83a0-dd3badf77235.png)

Slight modification of the clear plastic vial cover by removing half of the painted markings with isopropyl alcohol helps improve reading accuracy dramatically.  If you're uncomfortable modifying your current vial, you can get a [replacement gauge vial](https://www.amazon.com/Equipment-6495-Tank-Gauge-Vial/dp/B0057HNH1U) online or from your oil supplier.

## Electronics

Jump to the [Electronics Assembly](Electronics-Assembly) page for more details.

## Mechanical

You will need access to a 3D printer and specific filament to build this project.  I used a Prusa Mk3 for the prototypes with great success.

Jump to the [Mechanical Assembly](Mechanical-Assembly) page for more details.

## Software 

Software is primarily written in Python, and is intended to run on Raspberry Pi OS on a standard Raspberry Pi Zero W.

### Details

Jump to the [Software Details](Software-Details) page to read about how the software is structured.

### Installation

Jump to the [Software Installation](Software-Installation) page to read about how to set up the software on your Pi.


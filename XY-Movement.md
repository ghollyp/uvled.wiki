#### Table of Contents
* [Two axis mechanics](https://github.com/ghollyp/uvled/wiki/XY-Movement#two-axis)
* [One axis mechanics](https://github.com/ghollyp/uvled/wiki/XY-Movement#one-axis)
* [Electronics](https://github.com/ghollyp/uvled/wiki/XY-Movement#electronics)
* [Grbl compilation](https://github.com/ghollyp/uvled/wiki/XY-Movement#grbl)
* [Grbl configuration](https://github.com/ghollyp/uvled/wiki/XY-Movement#configuration)
* [Pictures](https://github.com/ghollyp/uvled/wiki/XY-Movement#more-pictures)

# Mechanics
## Two axis
![XY Gantry](https://github.com/ghollyp/uvled/wiki/pictures/uvled-xy-gantry-4-800.jpg)

In order to precisely position the LED matrix panel on the paper I have built simple XY gantry. Mechanics is based on [Original Prusa i3 MK2](https://manual.prusa3d.com/c/Original_Prusa_i3_MK2_kit_assembly) printer [Y](https://manual.prusa3d.com/Guide/2.+Y-axis+assembly/104?lang=en) and [X](https://manual.prusa3d.com/Guide/3.+X-axis+assembly/105?lang=en) axis combined together.  
You will need following original Prusa [parts](https://www.prusa3d.com/downloads/others/prusai3_mk2_stl.zip):
* Y-axis-corners
* Y-idler
* Y-belt-holder
* X-end-motor
* X-end-idler

Here are some other 3d-printable parts that I have made or modified:
* Modified Prusa [X-end-motor](https://github.com/ghollyp/uvled/blob/master/stl/prusa-x-end-motor-mod.stl) (without rings around trapezoid rod)
* Modified Prusa [X-end-idler](https://github.com/ghollyp/uvled/blob/master/stl/prusa-x-end-idler-mod.stl) (without rings around trapezoid rod)
* 8x8 LED matrix [X-carriage](https://github.com/ghollyp/uvled/blob/master/stl/uvled-8x8-matrix-x-carriage.stl)
* 16x16 LED matrix [X-carriage](https://github.com/ghollyp/uvled/blob/master/stl/uvled-16x16-matrix-x-carriage.stl)
* Ziptie [Y-limit-switch-holder](https://github.com/ghollyp/uvled/blob/master/stl/uvled-y-limit-switch-ziptie.stl)
* [Y-motor-holder](https://github.com/ghollyp/uvled/blob/master/stl/uvled-y-motor-2-support.stl)
* [Y-belt-clamp](https://github.com/ghollyp/uvled/blob/master/stl/uvled-y-belt-clamp-22mm.stl) (may be used instead of Y-belt-holder)
* [Arduino Uno to Raspberry Pi mount](https://www.thingiverse.com/thing:3598081) on thingiverse

If you use original X-end-motor and X-end-idler parts you have to cut off (Dremel) the rings around trapezoid rods or use the modified parts. X-end-motor and Y-belt-holder must be glued together like [this](https://github.com/ghollyp/uvled/wiki/pictures/uvled-ybelt-xmotor-800.jpg). 

You will also need following parts:
* 2x GT2-20 pulley or GT2-16 for higher precision ([20TB5W6 or 16TB5W6](https://www.aliexpress.com/item/1pcs-lot-3D-Printer-Parts-Accessory-GT2-20teeth-20-teeth-Bore-5mm-Timing-Alumium-Pulley/32781681772.html))
* 2x GT2-20 idler or GT2-16 without teeth ([20TB3W6 or 16TB3W6](https://www.aliexpress.com/item/10pcs-GT2-Idler-Timing-Pulley-16-20-Tooth-Wheel-Bore-3-5mm-Aluminium-Gear-Teeth-Width/32822906447.html))
* GT2 [timing belt](https://www.aliexpress.com/item/5M-lot-PU-with-Steel-Core-GT2-Belt-Black-Color-2GT-Timing-Belt-6mm-Width-2M/32822761985.html)
* 1x NEMA17 stepper motor [Microcon](http://www.microcon.cz/) SX17-1005LQCEF or [similar](https://www.aliexpress.com/item/Free-Shipping-3D-printer-4-lead-Nema17-Stepper-Motor-42-motor-Nema-17-motor-42BYGH-1/32731011645.html)
* 1x NEMA17 stepper motor [Microcon](http://www.microcon.cz/) SX17-1003LQCEF or [similar](https://www.aliexpress.com/item/Free-shipping-17HS2408S-4-lead-Nema-17-Stepper-Motor-42-motor-42BYGH-0-6A-CE-ROSH/32820470484.html)
* 2x 8mm [Smooth Rods](https://www.aliexpress.com/item/Optical-Axis-300-320-330-350-390-400-500-mm-Smooth-Rods-8mm-Linear-Shaft-Rail/32816641684.html) for Y axis (for example 400mm)
* 2x M10 threaded rods for Y axis (for example 430mm) from local hardware store
* M10 nuts and washers from local hardware store
* 2x 8mm [Smooth Rods](https://www.aliexpress.com/item/Optical-Axis-300-320-330-350-390-400-500-mm-Smooth-Rods-8mm-Linear-Shaft-Rail/32816641684.html) for X axis (for example 300mm)
* 4x M8 Threaded rods for Y axis (for example 430mm) from local hardware store
* M8 nuts and washers from local hardware store
* 1x M3x25 screw, 2x M3w washer, 1x M3nN for Y-idler
* 3x M3x10 screw for Y-motor
* 2x M3nS square nuts and 2x M3x10 screws for X axis tension adjustment
* 1x M3x18 screw and 1x M3nN lock nut for X-idler
* 3x M3x18 screw for X-motor
* 3x Limit [switch](https://www.ebay.com/itm/361502769882) for X and Y endstops
* M2x12 screws for X-endstop switch
* 7x [LM8UU](https://www.aliexpress.com/item/Free-shipping-LM8UU-Linear-Bushing-8mm-CNC-Linear-Bearings-10pcs-lot/32317938156.html) linear bearings
* Zipties for fastening Y smooth rods, linear bearings, Y endstops and cable management
* Set off [brass M3 stand-offs](https://www.aliexpress.com/item/180Pcs-set-M3-L-6mm-Hex-Nut-Spacing-Screw-Brass-Threaded-Pillar-PCB-Motherboard-Standoff-Spacer/32847186020.html) to mount the PCB on the carriage depending on how far you want to have the leds from the surface.

To put everything together I recommend to follow Prusa assembly instructions for Y and X axis, they are really well made. To keep the construction rigid I would recommend to limit the gantry size to about 500x400 mm using M10/M8 threaded rods and printed Y-axis-corners. For bigger dimensions I would go for [2020 aluminium profile](https://www.aliexpress.com/item/CNC-3D-Printer-Parts-4pcs-lot-European-Standard-Anodized-V-Slot-Linear-Rail-Aluminum-Profile-Extrusion/32813616949.html) frame.

## One axis
![X Gantry](https://github.com/ghollyp/uvled/wiki/pictures/uvled-x-gantry-800.jpg)
The 1x64 LEDs line panels require to move only in one axis. The construction is more simple. Y-carriage is made from wood with 3d-printed bearing holders at both ends. Alternatively aluminium bearing [blocks](https://www.aliexpress.com/item/HOT-sale-1pc-SC8UU-SCS8UU-8mm-Linear-Ball-Bearing-Block-CNC-Router/32774422132.html) can be used as well. The smaller motor (SX17-1003LQCEF) is enough to move the carriage. Here are the 3d-printed parts:
* [Y-bearing-holder](https://github.com/ghollyp/uvled/blob/master/stl/uvled-y-bearing-holder.stl) or  [Y-bearing-holder-center](https://github.com/ghollyp/uvled/blob/master/stl/uvled-y-bearing-holder-center.stl)
* [Y-belt-clamp](https://github.com/ghollyp/uvled/blob/master/stl/uvled-y-belt-clamp-8mm.stl)

# Electronics
To drive the stepper motors I use the popular [CNC shield](https://blog.protoneer.co.nz/arduino-cnc-shield/) for Arduino UNO and A4988 stepsticks. For example:
* [Arduino UNO R3](https://www.aliexpress.com/item/high-quality-One-set-UNO-R3-CH340G-MEGA328P-for-Arduino-UNO-R3-NO-USB-CABLE/32697443734.html)
* [CNC Shield V3](https://www.aliexpress.com/item/CNC-kit-for-arduino-CNC-Shield-V3/32829060574.html)
* [A4988 Stepper Motor Driver](https://www.aliexpress.com/item/5pcs-3D-printer-Bigtree4988-stepper-motor-drive-Stepstick-MAX2A-with-heat-sink-compatible-with-A4988-support/32802244032.html)

Please follow the instructions online (for example [here](http://www.zyltech.com/arduino-cnc-shield-instructions/) or [here](https://www.youtube.com/watch?v=kcz1ygh20c0)) how to set-up the CNC shield with Arduino UNO and connect the stepper motors. You will need to insert one A4988 stepstick per motor to the CNC shield. But before that put 3 jumpers beneath the stepstick PCB to configure microstepping to 1/16. **It is very important to set current limit on each stepstick!**. There are many guides online how to do that, for [example](https://youtu.be/89BHS9hfSUk). Connect the stepper motors and limit switches.

# Grbl
[Grbl](https://github.com/gnea/grbl/wiki) is free open source firmware for [ATmega328](https://www.microchip.com/wwwproducts/en/ATmega328) Arduino boards that translates [gcode](https://en.wikipedia.org/wiki/G-code) on the serial input to signals that control stepper motor drivers. Please follow the [compilation](https://github.com/gnea/grbl/wiki/Compiling-Grbl) instructions via [Arduino IDE](https://www.arduino.cc/en/Main/Software). 

## Changes in config.h
We will need to make two compile-time configuration changes in the grbl source code. Make sure that you **do the changes in the Arduino library folder**. (for example \Users\You\Documents\Arduino\libraries\grbl)

### First change
Uncomment line:
```c
// #define HOMING_FORCE_SET_ORIGIN // Uncomment to enable.
```
to look like this:
```c
#define HOMING_FORCE_SET_ORIGIN // Uncomment to enable.
```

### Second change
Comment lines
```c
#define HOMING_CYCLE_0 (1<<Z_AXIS)                // REQUIRED: First move Z to clear workspace.
#define HOMING_CYCLE_1 ((1<<X_AXIS)|(1<<Y_AXIS))  // OPTIONAL: Then move X,Y at the same time.
```
to look like this:
```c
// #define HOMING_CYCLE_0 (1<<Z_AXIS)                // REQUIRED: First move Z to clear workspace.
// #define HOMING_CYCLE_1 ((1<<X_AXIS)|(1<<Y_AXIS))  // OPTIONAL: Then move X,Y at the same time.
```
then for two axis machine uncomment line:
```c
// #define HOMING_CYCLE_0 ((1<<X_AXIS)|(1<<Y_AXIS))  // NOT COMPATIBLE WITH COREXY: Homes both X-Y in one cycle.
```
to look like this:
```c
#define HOMING_CYCLE_0 ((1<<X_AXIS)|(1<<Y_AXIS))  // NOT COMPATIBLE WITH COREXY: Homes both X-Y in one cycle.
```
or for one axis machine uncomment line:
```c
// #define HOMING_CYCLE_0 (1<<X_AXIS)  // COREXY COMPATIBLE: First home X
```
to look like this:
```c
#define HOMING_CYCLE_0 (1<<X_AXIS)  // COREXY COMPATIBLE: First home X
```
Save config.h, compile the sketch and upload to Arduino. When everything is ok you are ready to configure grbl for your machine.

## Configuration
Please follow the [configuration](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration) guide. The important settings to change are following:

|Setting|Description, type|
|-|-|
|$3|[Direction port invert, mask](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#3--direction-port-invert-mask)|
|$20|[Soft limits, boolean](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#20---soft-limits-boolean)|
|$21|[Hard limits, boolean](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#21---hard-limits-boolean)|
|$23|[Homing dir invert, mask](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#23---homing-dir-invert-mask)|
|$25|[Homing seek, mm/min](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#25---homing-seek-mmmin)|
|$100|[X steps/mm](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#100-101-and-102--xyz-stepsmm)|
|$101|[Y steps/mm](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#100-101-and-102--xyz-stepsmm)|
|$110|[X Max rate, mm/min](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#110-111-and-112--xyz-max-rate-mmmin)|
|$111|[Y Max rate, mm/min](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#110-111-and-112--xyz-max-rate-mmmin)|
|$130|[X Max travel, mm](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#130-131-132--xyz-max-travel-mm)|
|$131|[Y Max travel, mm](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#130-131-132--xyz-max-travel-mm)|

The most important thing to set is [X/Y steps per mm](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration#100-101-and-102--xyz-stepsmm). To calculete the correct value please use the [Prusa RepRap Calculator](https://blog.prusaprinters.org/calculator/#steppermotors). Enter the pulley tooth count you have used and leave the other values at their defaults. Depending on the tooth count the value should be 80 steps/mm for 20T or 100 steps/mm for 16T. Also set the direction and homing direction masks correctly and enable hard and soft limits. Here are my configurations for [xy](https://github.com/ghollyp/uvled/wiki/files/grblxy.cfg) machine and for [x](https://github.com/ghollyp/uvled/wiki/files/grblx.cfg) machine as an example.

# More pictures
![IMG_3448](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3448.jpg)
![IMG_3450](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3450.jpg)
![IMG_3455](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3455.jpg)
![IMG_3458](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3458.jpg)
![IMG_3464](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3464.jpg)
![IMG_3466](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3466.jpg)
![IMG_3473](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3473.jpg)
![IMG_3484](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3484.jpg)
![IMG_3489](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3489.jpg)
![IMG_3492](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3492.jpg)
![IMG_3500](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3500.jpg)
![IMG_3510](https://github.com/ghollyp/uvled/wiki/pictures/IMG_3510.jpg)

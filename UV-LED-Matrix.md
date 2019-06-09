The inspiration to use UV LED matrix to make caynotype patterns came from the cheap 8x8 [LED matrix modules](https://www.youtube.com/watch?v=OZ-DK4ELhU0) driven by [MAX7219](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf). One MAX7219 chip can drive 64 individual LEDs and multiple chips can be daisy-chained together to create bigger matrix. 4-wire SPI interface connects the chip to the microprocessor (Raspberry Pi in my case). Wiring the matrix is quite simple.

![MAX7219 LED Matrix Schematics](https://github.com/ghollyp/uvled/wiki/pictures/led-matrix5mm-rev0-sch-800.png)

Unfortunately none of the available LED matrices was ultraviolet, so I soldered some test matrices on universal PCBs to proof the concept that the UV LEDs will expose the cyanotype paper. When using inexpensive LEDs from ebay you must expect that the quality vary. It is important to pick diodes with similar intensity if possible.
 
![Test Matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-test-matrix-800.jpg)

After testing several types of 5mm and 3mm UV LEDs from ebay/aliexpress I have asked my friend to design first revision of 16x16 LEDs matrix for me.

## 16x16 matrix
![16x16 matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-16x16-matrix-800.jpg)

The PCB is made for 256 3mm LEDs (16 x 16, 80.0 x 80.0 mm) with pitch 5mm and consists of 4 chained MAX7219 chips each driving 64 diodes. I have tested following diodes so far:
* 3mm Round UV LED with wavelength 390-395nm and beam angle 20 degrees from [ebay](https://www.ebay.com/itm/291473478140)
* 3mm Flat top UV LED with beam angle 120 degrees from [ebay](https://www.ebay.com/itm/162953958920)
In order to solder the diodes evenly, I have made 3d-printable [stenctil](https://github.com/ghollyp/uvled/blob/master/stl/uvled-16x16-matrix-stencil.stl).

## 8x8 matrix
![8x8 matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-8x8-matrix-800.jpg)

PCB is made for 64 5mm LEDs (8 x 8, 60.96 x 60.96 mm) with 7.62mm (300mil) pitch. Tested diodes:
* 5mm Round UV LED with wavelength 390-395nm from [ebay](https://www.ebay.com/itm/400985315501)
* 5mm Straw hat UV LED with beam angle 120 degrees from [ebay](https://www.ebay.com/itm/291739178883)

Printable solder [stencil](https://github.com/ghollyp/uvled/blob/master/stl/uvled-8x8-matrix-stencil.stl).

## 1x64 line 3mm pitch
![1x64 line](https://github.com/ghollyp/uvled/wiki/pictures/uvled-line-30-800.jpg)

PCB is made for 64 LEDS with rectangular 2x4mm base and 3mm pitch in one line. Tested diodes:
* 2mm Round top, 2x3.9mm base UV LED with 400nm wavelength and 30 degree beam angle from [ebay](https://www.ebay.com/itm/201501845986)
* 2x3x4mm Rectangular UV LED with 390-400nm wavelength and 30 degree beam angle from [ebay](https://www.ebay.com/itm/201700236892). 

Solder stencil for [2x3x4mm Rectangular LEDs](https://github.com/ghollyp/uvled/blob/master/stl/uvled-line-3-0-stencil.stl)

## 1x64 line 2.54mm pitch
![1x64 line](https://github.com/ghollyp/uvled/wiki/pictures/uvled-line-254-800.jpg)

PCB is made for 64 LEDS with rectangular 2x4mm base and 2.54mm (100mil) pitch in one line. Tested diodes are same as above. Solder stencil for [2x3x4mm Rectangular LEDs](https://github.com/ghollyp/uvled/blob/master/stl/uvled-line-2-54-stencil.stl)

## 1x64 line 2.54mm pitch SMD 0805
![1x64 line](https://github.com/ghollyp/uvled/wiki/pictures/uvled-line-254-0805-800.jpg)

PCB is made for 64 0805 SMD LEDs with 2.54mm (100mil) pitch in one line. Diodes tested:
* 0805 UV LED 390-410nm wavelength from [aliexpress](https://www.aliexpress.com/item/100pcs-LOT-SMD-SMT-UV-Purple-0805-Super-bright-LED-lamp-light-2-0-1-2/32363623540.html)

Solder stencil for [0805 LEDs](https://github.com/ghollyp/uvled/blob/master/stl/uvled-line-2-54-smd-stencil.stl)

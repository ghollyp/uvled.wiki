Inspiration came from cheap 8x8 [LED matrix modules](https://www.youtube.com/watch?v=OZ-DK4ELhU0) driven by [MAX7219](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf). One MAX7219 chip can drive 64 individual LEDs and multiple chips can be daisy-chained together to create bigger matrix. 4-wire SPI interface connects the chip to the microprocessor (Raspberry Pi in my case). Wiring the matrix is quite simple.

![MAX7219 LED Matrix Schematics](https://github.com/ghollyp/uvled/wiki/pictures/led-matrix5mm-rev0-sch-800.png)

Unfortunately none of the available LED matrices was ultraviolet, so I soldered some test matrices on universal PCB to proof the concept that the UV LEDs will expose the cyanotype paper.
 
![Test Matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-test-matrix-800.jpg)

After testing several 5mm and 3mm UV LEDs from ebay/aliexpress I have asked my friend to design first revision of 16x16 LEDs matrix for me.

## 16x16 matrix
![16x16 matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-16x16-matrix-800.jpg)

## 8x8 matrix
![8x8 matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-8x8-matrix-800.jpg)

## 1x64 line 3mm pitch
![8x8 matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-line-30-800.jpg)

## 1x64 line 2.54mm pitch
![8x8 matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-line-254-800.jpg)

## 1x64 line 2.54mm pitch SMD 0805
![8x8 matrix](https://github.com/ghollyp/uvled/wiki/pictures/uvled-line-254-0805-800.jpg)




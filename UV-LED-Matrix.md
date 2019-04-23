Inspiration came from cheap 8x8 [LED matrix modules](https://www.youtube.com/watch?v=OZ-DK4ELhU0) driven by [MAX7219](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf). One MAX7219 chip can drive 64 individual LEDs and multiple chips can be daisy-chained together to create bigger matrix. 4-wire SPI interface connects the chip to the microprocessor (Raspberry Pi in my case).

![MAX7219 LED Matrix Schematics](https://github.com/ghollyp/uvled/wiki/pictures/led-matrix5mm-rev0-sch-crop.png)

Unfortunately none of the available LED matrices was ultraviolet, so I soldered some test matrices on universal PCB to proof the concept that the UV LEDs will expose the cyanotype paper. I have successfully tested 5mm and 3mm UV LEDs from ebay/aliexpress.
 


so my friend designed a 16x16 LED matrix PCB for me. 
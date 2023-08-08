https://github.com/micronucleus/micronucleus

* USB 1.1 (Low-Speed) embedded bootloader and Linux/MacOS flashing tool that enables a rapid development cycle
* Apparently bit-bashes USB 1.1 on ATtiny GPIO lines
* Runs from reset, polls for USB activity for a few milliseconds then runs the flashed development binary
* Installed out-of-the-box on Digistump dev boards http://digistump.com/products/1

# Installation
* Requires a 3rd party ATtiny programmer such as [AVR Dragon](https://ww1.microchip.com/downloads/en/devicedoc/atmel-42723-avr-dragon_userguide.pdf)

```
sudo apt install avrdude
sudo avrdude -v -c dragon_isp -p t85 -U flash:w:chaserlights/hard/tools/bin/t85_default.hex
```

# Problems
* Occasionally the bootloader gets corrupted

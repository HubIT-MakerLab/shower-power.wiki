Welcome to the shower-power wiki!

## Equipment needed:
    • Rasberry Pi (4)
    • Elecrow 5 Inch HDMI Display
    • Adafruit NeoPixel
    • Digital Temperature sensor (-0.5 to +6.0V) https://www.az-delivery.com/products/2xds18b20wasserdicht#description 
    • Liquid Water Flow Sensor 
    • Resistance
    • Leiterplatte
    • Kabel
    • Marmalade glas + white acrylic colour

## Configuration Raspberry Pi:
* Operating System Raspberry
* Rasberian, flashen
* Rasberry Setup: connected display via HDMI 
* Connected to wifi - enter _hostname -I_ to return IP-adress
* To enable ssh-connections, go to Raspberry Pi, choose Menu > Preferences > Raspberry Pi. 
* in _Interface_, enable ssh connections
* ssh pi@192.168.1.25 , pw raspberry

## Setup Temperature sensor: 
* red= plus, black=minus, yellow=data
* Removed a little of the isolation & stabilized wire contacts with a little soldering tin
* connected to steck-board and steck board connected to raspberry pins 

## Code for temperature measurement (used from aquarium project)
* written in python
* temperature measured every second, output as .json 
* via visual studio code, copied code to raspberry OS

## NeoPixel Ring 12
* 20-30 LEDs don't need an external power source when connected to a raspberry
* No Microcontroller needed anymore in order to control NeoPixels.Use adafruits library to implement NeoPixels in Raspberry. See: https://learn.adafruit.com/neopixels-on-raspberry-pi and https://github.com/adafruit/Adafruit_CircuitPython_NeoPixel and https://github.com/adafruit/Adafruit_NeoPixel

http://www.piddlerintheroot.com/temp-sensor-ds18b20/ 

# Problems
* compatibility problems with raspberry 4 - tutorials and files meant for raspberry <3 
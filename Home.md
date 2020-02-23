Welcome to the shower-power wiki!

## Equipment needed:
    • Arduino nano
    • Elecrow 5 Inch HDMI Display
    • Adafruit NeoPixel (e.g. Ring with 12 LEDs)
    • Digital Temperature sensor (-0.5 to +6.0V) https://www.az-delivery.com/products/2xds18b20wasserdicht#description 
    • Liquid Water Flow Sensor 
    • Resistance
    • Breadboard
    • 
    • Marmalade glas + white acrylic colour

## Setup Temperature sensor: 
* red= plus, black=minus, yellow=data
* Removed a little of the isolation & stabilized wire contacts with a little soldering tin
* connected to steck-board and steck board connected to raspberry pins 

## NeoPixel Ring 12
* max number of 20-30 LEDs don't need an external power source 

http://www.piddlerintheroot.com/temp-sensor-ds18b20/ 

# Setup IDE: 
* Either with Visual Studio code & package platformio or Arduino IDE
* We used the Arduino IDE
** Choose arduino board via Tools > Board > Arduino nano w ATmega328

# Adding Neopixel Ring  
* Add Package "Adafruit_NeoPixel" Sketch menu, > Include Library > Manage Libraries or download and add from https://github.com/adafruit/Adafruit_NeoPixel

# Testing
* https://www.arduino.cc/en/tutorial/blink 
 
#Breadboard setup
* https://components101.com/microcontrollers/arduino-nano 

pins definieren für LEDs (welche pin verbunden am arduino)   #define LED_Green A1 
dann pinMode (LED_Name, output) -> aktiviert dass out sind (also dass output macht, und nicht input zum messen)

   
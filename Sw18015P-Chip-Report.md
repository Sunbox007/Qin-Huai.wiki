***
# Brief Summary
The goal of this lab is to set up a library to use a fixed kind of Vibration sensor and check if the circuit works well.

To check if the c code can control the chip, we are going to use a red led to show how it works.

If we can see the lead is bright, when we are moving the sensor, then the experiment is successful, otherwise, then we fail.

For connection, I set led as output and vibration sensor as input.

I linked them with port 7 and port 4.

This is an easy experiment and seems the sw-18015p is a simple device.

When the Sw-18015P receives the vibration, the foil inside will transform and turn on the power.

In this situation, the led will turn on, but if it does not receive any vibration, then the led will not shine.

The library is made to make use of changing the port to do checking of status of the sensor.

***
## Materials
main materials:

A red Led

An Arduino Uno

A Vibration sensor(Sw18015P)

others:

wires

board

This picture is the connection between materials:

![f8fefe50e33e15ccee39a6ce893db04](https://user-images.githubusercontent.com/98699534/162639632-bb787db9-fcc7-44ec-8d3d-b44b07787401.jpg)
***
### Explanation
The file chip_code has the main code.
 
It set a definition of library Sw-18015P.h. 
 
After these actions, we are able to use the method we setted in the Sw-18015P.h.
 
One of the methods in the file is called Vibration_Setup().
 
This allowed us to set the led and the vibration sensor as input and output.
 
Another method is Vibration_High(), this one has a function to check if our vibration sensor can receive vibration.
 
If the sensor received vibration, then we can turn on the led, if not we set the digit of led to low.
 
File named Sw-18015PSetting.h has the definition of our sensor's name and the port for led and vibration sensor.
 
If we want to change the connection port in the arduino, then we can just change it here.
 
Sw-18015P.c is the code which has the specific setting of two methods. 
 
If we want to change the functions of two methods, we can change them here.
 
For example, if we want to set a green led, we need to add the setting of green led and explain the logic.
 
The last code for IO_Marcros.h is used to make us able to use the language of Arduino IDE, we can set PinMode, DigitalWrite,DigitalRead,PinModeToggle,DigitalLevelToggle...here.
 
The goal of this library is to make it easy for users to call the functions and can switch ports and add more chips or leds easily.
 
***
#### Demo
[https://youtu.be/h2MFDs9L3A8?t=24](https://youtu.be/h2MFDs9L3A8?t=24)
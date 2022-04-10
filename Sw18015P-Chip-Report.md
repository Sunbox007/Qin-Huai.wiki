***
# Brief Summary
The goal of this lab is to set a library to use a fixed kind of Vibration sensor and check if the circuit works well. 

To check if the c code can control the chip, we are going to use a red led to show how it works. 

If we can see led is bright, when we are moving the sensor, then the experiment is success, otherwise, then we are fail. 

For connection, I set led as output and vibration sensor as input. 

I linked them with port 7 and port 4. 

This is a esay experiment seems the sw-18015p is a simple device. 

When Sw-18015P receive the vibration, the foil in side will transform and turn on the power. 

In this situation, the led will turn on, but if it does not receive any vibration, then led will not shine. 

The library is made to make use able to change the port to do checking of status of sensor.
***
## Materials
main materials:

A red Led

An Arduino Uno

A Vibration sensor(Sw18015P)

others:

wires

board

This picture is the connection between these materials:

![f8fefe50e33e15ccee39a6ce893db04](https://user-images.githubusercontent.com/98699534/162639632-bb787db9-fcc7-44ec-8d3d-b44b07787401.jpg)
***
### Explanation
The file chip_code has the main code.
 
It set a define of library Sw-18015P.h. 

After this actions, we are able to use the method we setted in the Sw-18015P.h.

The one of methods in the file is called Vibration_Setup().

This allowed us to set the led and the vibration sensor as input and output.

Another method is Vibration_High(), this one has a function to check if out vibration sensor can receive vibration.

If the sensor received vibration, then we can turn on the led, if not we set the digit of led to low.

File named Sw-18015PSetting.h has the define of our sensor's name and the port for led and vibration sensor.

If we want to chenge the connection port in arduino, then we can just change it here.

Sw-18015P.c is the code which ahs the specific setting of two methods. 

If we want to change the functions of two method, we can change here.

For example, if we want to set a green led, we need to add the setting of green led and explain the logic.

The last code for IO_Marcros.h is used to make us able to sue the language of Arduino IDE, we can set PinMode, DigitalWrite,DigitalRead,PinModeToggle,DigitalLevelToggle...here.

The goal of this library is to make users easy to call the functions and can switch ports and add more chips or leds easily.
***
#### Demo
[https://youtube.com/shorts/h2MFDs9L3A8?feature=share](https://youtube.com/shorts/h2MFDs9L3A8?feature=share)
# Introduction

  Throughout this Wiki I will show you what pieces go into this playfield and what each of them do. 
I will also show photos and describe the process of implementing the components into the playfield. For 
any code please refer to the code page as this wiki will not need code files to make sense. 

  On the play field as you will see in the demo, there is a spinning wheel, along with non moving obstacles. There are also 3 holes that score you points. The top two holes are 1 pointers and the wirl pool hole gaurded by the wheel get you the jackpot hole. The goal is to get to 5 points.

# Parts

* Plastic tubing
* Vibration Sensors
* Arduino Uno
* DC Motor
* DC Motor module
* Abundance of Wires (M-F, F-F)
* Electrical Tape
* Cardboard



# Purposes

To simplify this, I'm going to go part by part. 

## Plastic Tubing

The plastic tubing's goal is the guide the marble from a hole it falls into, to a vibrations sensor with enough speed that the sesnsor can pick up on the marble. These are glued under each hole and lead to the tray. 

## Vibration Sensors

These are taped to the ends of the plastic tubes so that when a marble rolls out of a tube, it rolls directly over the sensor. This is how we know a point has been scored. These vibration sensors are all powered, grounded, and outputed to a external arduino. This arduino then uses wireless communication to communicate with the display section of the project.

## Arduino Uno

This is what controls the DC Motor. See the DC Motor code if you want to implement. Straight forward default code.

## DC Motor & Module

These are connected together then lead to the arduino for power and a speed setting. This way the turn rod of the motor can be conected to a wheel that turns on the top surface of the pinball playfield.



# Implementation

To implement these components, we had to remove the main surface of the pinball machine so that we could glue and tape components underneath.

![https://github.com/ABendi101/Pinball-Play-Field/blob/main/IMG_3460.jpg](https://github.com/ABendi101/Pinball-Play-Field/blob/main/IMG_3460.jpg)

In this above photo you can see the entire set up under the play field. The tubes leading down from the holes with the vibration sensors
at the end of each one.

![https://github.com/ABendi101/Pinball-Play-Field/blob/main/IMG_3461.jpg](https://github.com/ABendi101/Pinball-Play-Field/blob/main/IMG_3461.jpg)

In the photo you see up close how the vibraation sensors are taped and positioned on the end of the tubes. Once the marble rolls out it makes contact sensing a signal to the point system(See display section for this).

# Video Demonstartion

[https://youtube.com/shorts/k1UpDjAmHrw](https://youtube.com/shorts/k1UpDjAmHrw)


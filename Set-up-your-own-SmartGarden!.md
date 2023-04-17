# Hareware List
* x1 Raspberry Pi (e.g Raspberry Pi 4b)
* x1 BH1750 light sensor
* x1 LED
* x1 Soil Moisture Sensor
* x1 Camera Module with USB (resolution 1980*1080)
* x1 L298N Motor Driver
* x1 Amphibious Horizontal Submersible Pump
* x1 breadboard
* x15+ m/f jumper wires
* x2 plastic hose
* x1 servo
* x2 pan-tilt mount
* x1 electric fan

![7)2BD9GBCW2ZK RFJ0~91~I](https://user-images.githubusercontent.com/63788203/232111991-ded0b773-e84d-44ad-95dd-f244d1930514.png)

# Building Your Smart Garden Step-by-step!
## Light sensor
BH1750 light sensor communicates with Raspberry Pi through i2c protocol and requires connection of SDA and SCL lines. When BH1750 is used as a slave device if its address line is connected to Ground, its address is 0x23, if its address line is connected to Source, its address is 0x5C. In demo, we connect its address line to Pin 9(Ground). 

If you want to check the hardware parameters, operating timing, registers, and other specific parameters of BH1750, please refer to the BH1750 datasheet.
Click here:
[BH1750.pdf](https://github.com/yjxgpro/SmartGarden/files/11242638/BH1750.pdf)


For details on installing i2c, please see: [Drivers](https://github.com/yjxgpro/SmartGarden/wiki/Drivers).
## L289n
<img src="https://user-images.githubusercontent.com/34979848/232326506-191fba8b-e9ad-42c0-b5f8-483abf1a0818.png" alt="L298N" width="400" height="300"/> 

We use the L298n as a switch, with the ENA controlling the pump on and off and the ENB controlling the fan on and off.  
ENA connect to GPIO21  IN1 connect to GPIO 20 IN2 connect to GPIO 26  
ENB connect to GPIO17  IN3 connect to GPIO 22 IN4 connect to GPIO 27  
The positive and negative terminals of the water pump and fan are connected to the outputs of ENA and ENB respectively


## Pan-tilt

<img src="https://user-images.githubusercontent.com/34979848/232325397-8b7c3601-2b3e-4678-8b3e-1f40f9b29acc.png" alt="PTkit" width="400" height="300"/>
<img src="https://user-images.githubusercontent.com/34979848/232325422-3e05d154-005c-4990-95e9-906357b5781e.png" alt="PT" width="400" height="300"/>

###
The pan-tilt allows around 180 degrees of yaw and 150 degrees of pitch movement (Note that this may differ depending on the servo used). Assemble the pan-tilt and two SG90 micro servos as in the image on the right, and make sure to mount the base on firm surfaces. This will be used as the pest-tracking platform. 

## Servo motors

<img src="https://user-images.githubusercontent.com/34979848/232324494-94dc2eec-28e0-475a-bcaf-cdbd2ed79437.png" alt="SG90" width="400" height="300"/>

###
Two SG90 servos are required for the pan-tilt pest tracking mechanism. There are three wires on each servo that should be connected with +5V, GND and PWM. The colours of the wires may not be the same on every model but, in general, the middle one is +5V and the one with the darkest colour is GND. The PWM ports of the yaw and pitch servos should be connected to GPIO 17 and 18.

As the bug shows up, it gets detected by the camera and the coordinates are returned. Servo_new.cpp maps these 2-D coordinates into pitch and yaw angles and calculates the corresponding PWM periods so that the pan-tilt always points to the bug.

## Fan blade and motor

<img src="https://user-images.githubusercontent.com/34979848/232324928-186db1f3-ed10-4e93-919b-cc18f872d5ec.png" alt="FanMotor" width="400" height="300"/>
<img src="https://user-images.githubusercontent.com/34979848/232324908-6c58f749-bd61-4bc5-8519-16a34dd1344f.png" alt="SG90" width="400" height="300"/>

###
A 130 size 3-6V DC motor with a fan blade is mounted on top of the pan-tilt. The positive and negative terminals of the motor are connected to Out_3 and Out_4 pins of the L298n motor drive.



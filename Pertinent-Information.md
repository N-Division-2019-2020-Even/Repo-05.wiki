# Need Statement: DECORATIVES
## 1.Ever Blooming Mechanical Tulip:
![](https://hackster.imgix.net/uploads/attachments/763359/p2113245_EChF5MPsil.JPG?auto=compress%2Cformat&w=900&h=675&fit=min)
 
## Components used:
1. Arduino Nano R3
2. SG90 Micro-servo Motor
3. TTP223 touch sensor
4. Brass wire
5. Brass tubing
6. Insulated copper wire
7. Neo pixel LED
8. White SMD 1206 LED
## Working: 
But before I will tell you how to create this beauty, let's talk briefly about how it works. Tulip consists of 6 petals each with 5 SMD white LEDs. Each petal is connected with one of the Arduino output pins. Blossom hides 7 NeoPixel RGB LEDs. From an electrical point of view, the whole flower is ground and veins in petals are a positive voltage. Petals are opened by a pushrod which is going all the way down the stem to the base. The pushrod is controlled by a movement of a small hobby servo. Small leaf on the side of the stem is connected to TTP223 touch sensor inside the base and creates a capacitive touchpad. The wooden base contains a servo motor, touch IC and Arduino Nano. 

## 2.Freeform Snowflake
![](https://hackster.imgix.net/uploads/attachments/712142/blob_CV518srd7C.blob?auto=compress%2Cformat&w=900&h=675&fit=min)
 
## Components Used:
1. Aurduino Nano R3
2. White LED
3. Resistor 1k ohm
4. Male header pins
5. Female header pins
## Working: 
This snowflake is driven by an Arduino Nano. There are 12 individually controllable LEDs and 6 pairs of controllable LEDs making a total of 18 individual pwm channels. IIt is programmed with 4 different animations that can be tuned by various parameters including background and foreground brightness and animation speed. The 3D printed base is intended to provide a nice way to hold the piece in a way to expose as much of the circuitry as possible only hiding the Arduino Nano and the connections to the pins underneath.
## 3.Corolla Desk Light
![](https://hackster.imgix.net/uploads/attachments/279567/img_1471_aKcQKvC4eB.JPG?auto=compress%2Cformat&w=1280&h=960&fit=max)
 
## Components Used:
1. Arduino 101 and Genuino 101
2. Seeed Grove Starter kit for aurduino 101
3. Pololu 5V,5A Step-Down Voltage Regulator
4. RGB LED
5. Rotary potentiometer
6. 5 positions linear switch
7. Resistor 10k ohm
## Working:
This project consists of a custom made lamp in the shape of a flower with six petals connected to a central hub. Each petal have two articulated parts and each half host a RGB LED. 
Petals can change their angle relative to central hub and the tips of the petals can further change angle made with the root of the petal, this allowing the light produced by LEDs to be focused on a area or spread around.
The main roles of the Arduino 101 board are to control the motors or servos for petals position, to generate the PWM signals to control RGB LEDs and communicate with the user through bluetooth with the help of a mobile app or another bluetooth device. 
With the help of the mobile app, user can control petals position, light color and intensity, create and store patterns for petals positions and LEDs working modes.
Commands can be given directly to lamp without a mobile app, with switches and potentiometers or by tapping the lamp base which hold Arduino board. These taps are detected with the help of Arduino's onboard accelerometer.
## 4.Mood Lamp
 ![](https://hackster.imgix.net/uploads/cover_image/file/132888/mood%20lamp.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)
## Components used:
1. Aurduino UNO
2. Breadboard
3. Red,Yellow,Green LED
## Working:
This project represents a lamp which changes color according to the tweets of the world. This project consists of an Arduino Uno, some RGB LEDs, Blynk app and IFTTT maker channel. We don't even need to write code for this application.

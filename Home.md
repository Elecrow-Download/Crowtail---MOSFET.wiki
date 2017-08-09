Crowtail-MOSFET enables you to control higher voltage project, say 50VDC, with low voltage, say 5v, on microcontroller. MOSFET is also a kind of switch. There are two screw terminals on the board. One for input power source and another for device you want to control. Crowtail-MOSFET will pass the power from one end to another when closed. But if outer power source is absent, your device can still draw power from microcontroller via the Crowtail interface.

![](https://www.elecrow.com/wiki/images/thumb/7/79/Crowtail-_MOSFET.JPG/400px-Crowtail-_MOSFET.JPG)

Feature:

Working voltage:5v

Vin: 5-15v

MOSFET Model: IRF9540N

Usage:

Here we demonstrates how to use Crowtail-MOSFET to control a fan. We provide power for it with external power source.

1.Connect this module to one of digital port D5 of Crowtail-Base Shield with the 3 pin Crowtail cable.

2. Plug Crowtail-Base Shield into the Arduino/Crowduino and connect Arduino to PC via a USB cable.

3.The hardware installation as shown below:

![](https://www.elecrow.com/wiki/images/thumb/6/63/MOSFET.JPG/800px-MOSFET.JPG)

4.Copy and paste code below to a new Arduino sketch.

int motorPin = 5;

void setup()

{

   Serial.begin(9600);

   pinMode(motorPin, OUTPUT);

   Serial.println("Crowtail- MOSFET Test Demo!");

}
 
void loop()

{

   motorOnThenOffWithSpeed();

   motorAcceleration();

}

void motorOnThenOffWithSpeed()

{

   int onSpeed  = 200;                         // a number between 0 (stopped) and 255 (full speed)

   int onTime   = 2500;

   int offSpeed = 50;                          // a number between 0 (stopped) and 255 (full speed)

   int offTime  = 1000;

   analogWrite(motorPin, onSpeed);

   delay(onTime);

   analogWrite(motorPin, offSpeed);

   delay(offTime);

}
 
void motorAcceleration()

{

   int delayTime = 50;

   for(int i=0; i<256; i++)

   {

       analogWrite(motorPin, i);

       delay(delayTime);
   }

   for(int i=255; i>=0; i--)

   {
       analogWrite(motorPin, i);

       delay(delayTime);
   }

}

5.Upload the code, you can see the fan will accelerate slowly and then decelerate, rotates in circulating just like that.

![](https://www.elecrow.com/wiki/images/thumb/b/b6/MOSFET_result.jpg/500px-MOSFET_result.jpg)



   
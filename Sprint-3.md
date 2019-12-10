## 1.SUB-SYSTEM 3: DISPLAY
## 2.FABRICATION PLAN:
The fabrication of this Subsystem is mainly related with the working of ultrasonic sensor,LCD display screen and also the activation of DC motor which results in the moment of piston over the surface most effectively. An 12v adapter is directly connected to the relay of 2 channel which is further connected to the DC motor with the help of Aurdino mega microcontroller.

## 3.INTERACTION ASPECT DETAILS:
The Sub-system 2 will detect the presence of cup in front of it by the help of ultrasonic sensor which sends the information to the Aurdino mega microcontroller,and through which DC motor begins to rotate after 4 complete rotations of the crankm the number of the cup crushed will be displayed on the LCD Screen and the number goes on increasing after each cup is crushed. This process keeps on continuing till the Aurdino is Reset.

## 4.BUILD SYSTEM IMAGE:
![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/DISPLAY.jpeg?raw=true)

## 5.PROGRAM:
#include<LiquidCrystal.h> LiquidCrystal lcd(12,11,5,4,3,2);

//const int pwm = 2 ; //initializing pin 2 as pwm const int in_1 = 26 ; const int in_2 = 27 ; int i=0,c=0;

const int trigPin = 33; const int echoPin = 34; // defines variables long duration; int distance;

void setup() { Serial.begin (9600); lcd.begin(2,2); pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output pinMode(echoPin, INPUT); // Sets the echoPin as an Input Serial.begin(9600); // Starts the serial communication //pinMode(pwm,OUTPUT) ; //we have to set PWM pin as output pinMode(in_1,OUTPUT) ; //Logic pins are also set as output pinMode(in_2,OUTPUT) ;

// put your setup code here, to run once:

}

void loop() { int duration , distance; digitalWrite (trigPin, LOW);

delayMicroseconds (4); digitalWrite (trigPin, HIGH); delayMicroseconds(10);

digitalWrite(trigPin, LOW); duration = pulseIn (echoPin, HIGH); distance = (duration/2) / 29.1; if (distance <3) { // Distance from sensor for(i=0;i<4;i++){ digitalWrite(in_1,HIGH) ; digitalWrite(in_2,LOW) ; // analogWrite(pwm,255) ; delay(00) ;

//For brake digitalWrite(in_1,HIGH) ; digitalWrite(in_2,HIGH) ; delay(00) ;

//For Anti Clock-wise motion - IN_1 = LOW , IN_2 = HIGH digitalWrite(in_1,LOW) ; digitalWrite(in_2,HIGH) ; delay(3700) ;

//For brake digitalWrite(in_1,HIGH) ; digitalWrite(in_2,HIGH) ; delay(00) ; }

// put your main code here, to run repeatedly: lcd.setCursor(0,0); lcd.print("CUP CRUSHED"); delay(500); c=c+1; Serial.println(c); lcd.setCursor(1,1); lcd.print(c);

} else { digitalWrite(in_1, HIGH); digitalWrite (in_2, HIGH); // put your main code here, to run repeatedly:

} }
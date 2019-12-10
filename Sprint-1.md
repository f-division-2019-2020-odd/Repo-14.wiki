## 1.Subsystem name : Crushing of cups.
## 2.Fabrication plan:It has acrylic sheet as its base which moves perpendicular to the ground and crush the cups  which is connected to rack and pinion and in turn 60 rpm two motors.

## 3.Interaction aspect details:
Data interaction: User given data is sent and received Between IR sensor and microcontroller.

Energy interaction: Power is supplied to IR sensor through microcontroller and DC motor1 and motor2 through 12v adapter.

## 4.Built subsystem image:
![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/crushing%20sprint.jpeg?raw=true)

## 5.Program:

void setup() { Serial.begin (9600); pinMode(in_1,OUTPUT) ; //Logic pins are also set as output pinMode(in_2,OUTPUT) ;

}

void loop() { for(i=0;i<4;i++){ digitalWrite(in_1,HIGH) ; digitalWrite(in_2,LOW) ; delay(00) ;

//For brake digitalWrite(in_1,HIGH) ; digitalWrite(in_2,HIGH) ; delay(00) ;

//For Anti Clock-wise motion - IN_1 = LOW , IN_2 = HIGH digitalWrite(in_1,LOW) ; digitalWrite(in_2,HIGH) ; delay(3700) ;

//For brake digitalWrite(in_1,HIGH) ; digitalWrite(in_2,HIGH) ; }

 
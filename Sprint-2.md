## 1.Sub system 2:DISPENSING OF CUPS 
## 2.Fabrication Part:
The fabrication of this sub-system involves usage of plywood in the piston or crushing tool and aluminium hollow pipe as binary link between piston and motor.An 60 rpm motor is used to move the piston using crank-slider mechanism.And a 2 channel relay with 12v adapter are integrated.

## 3.INTERACTION ASPECT DETAILS
Interaction	Sub-system 1	Sub-system 2
Energy interaction	Yes	Yes
Data interaction	Yes	Yes
Material interaction	Yes	No
Spatial interaction	yes	No
Explanation: subsystem 1 and subsystem 2 are two dependent subsystems. so there will be interaction .Subsystem 1 will crush the cups so that it can be deformed to it's maximum limit.

## 4.Build system image:
![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/4.jpeg?raw=true)
## 5.PROGRAMME:
void setup()
{
pinMode(8,OUTPUT);
pinMode(9,OUTPUT);
}
void loop()
{
int IR_STATE = digitalRead(10);
if (IR_STATE == 0)
{
digitalWrite(8,LOW);
digitalWrite(9,HIGH);
delay(3400);
digitalWrite(8,HIGH);
digitalWrite(9,HIGH);
delay(1200);
digitalWrite(8,LOW);
digitalWrite(9,HIGH);
delay(4000);
digitalWrite(8,HIGH);
digitalWrite(9,HIGH);
}
}
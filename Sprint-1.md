## 1.Subsystem name : Crushing of cups.
## 2.Fabrication plan:It has acrylic sheet as its base which moves perpendicular to the ground and crush the cups  which is connected to rack and pinion and in turn 60 rpm two motors.

## 3.Interaction aspect details:
Data interaction: User given data is sent and received Between IR sensor and microcontroller.

Energy interaction: Power is supplied to IR sensor through microcontroller and DC motor1 and motor2 through 12v adapter.

## 4.Built subsystem image:
![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/crushing%20sprint.jpeg?raw=true)

## 5.Program:
void setup()
{
pinMode(14,OUTPUT);
pinMode(15,OUTPUT);
}
void loop()
{
int IR_STATE = digitalRead(10);
if (IR_STATE == 0)
{
digitalWrite(14,HIGH);
digitalWrite(15,LOW);
delay(1200);
digitalWrite(14,LOW);
digitalWrite(15,HIGH);
delay(1200);
digitalWrite(14,HIGH);
digitalWrite(15,HIGH);
delay(4000);
}
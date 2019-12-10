## 1.SUB-SYSTEM 3: DISPLAY
## 2.FABRICATION PLAN:
The fabrication of this Subsystem is mainly related with the working of ultrasonic sensor,LCD display screen and also the activation of DC motor which results in the moment of piston over the surface most effectively. An 12v adapter is directly connected to the relay of 2 channel which is further connected to the DC motor with the help of Aurdino mega microcontroller.

## 3.INTERACTION ASPECT DETAILS:
The Sub-system 2 will detect the presence of cup in front of it by the help of ultrasonic sensor which sends the information to the Aurdino mega microcontroller,and through which DC motor begins to rotate after 4 complete rotations of the crankm the number of the cup crushed will be displayed on the LCD Screen and the number goes on increasing after each cup is crushed. This process keeps on continuing till the Aurdino is Reset.

## 4.BUILD SYSTEM IMAGE:
![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/DISPLAY.jpeg?raw=true)

## 5.PROGRAM:
#include<LiquidCrystal.h>
LiquidCrystal lcd(11,12,7,6,5,4);
int count = 0;
void setup()
{
lcd.begin(16,2);
}
void loop()
{
if (IR_STATE == 0)
{
lcd.setCursor(0,0);
lcd.print(" HELLO EVERYONE ");
lcd.setCursor(0,1);
lcd.print("  INSERT CUPS   ");
delay(1000);
lcd.setCursor(0,0);
lcd.clear();
lcd.print("CRUSHING CUPS...");
delay(1000);
lcd.setCursor(0,1);
lcd.print("COUNT = ");
count = count + 1;
lcd.print(count);
delay(1000);
lcd.setCursor(0,0);
lcd.clear();
lcd.print("INSERT CUPS");
delay(1000);
}
}
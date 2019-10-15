# Weightage of stated objectives

| OBJECTIVES | WEIGHTAGE |
| ------ | ------ |
| Automatic | 8 |
| Ease of use | 6 |
| Portable | 5 |
| Safety | 3 |


# PUGH CHART
| OBJECTIVES | DESIGN 1 | DESIGN 2 | DESIGN 3 | DESIGN 4 |
| ------ | ------ | ------ | ------ | ------ |
| Automatic | Datum | ++ | - | 0 |
| Ease of use | Datum | + | 0 | - |
| Portable | Datum | 0 | + | 0 |
| Safety | Datum | + | -- | - |
| +ve score | ____ | 25 | 4 | 0 |
|-ve score | ____ | 0 | -14 | -9 |
| Total | ____ | 25 | -10 | -9 |

The best concept selected is design idea 2

| DESIGN IDEA NO | OBJECTIVE | SCORE GIVEN | JUSTIFICATION |
| --- | --- | --- | --- |
| 1 | Automatic | 0 | Datum |
|   | Ease of use | 0 | Datum |
|   | Portable | 0 | Datum |
|   | Safety | 0 | Datum |  

| DESIGN IDEA NO | OBJECTIVE | SCORE GIVEN | JUSTIFICATION |
| --- | --- | --- | --- |
| 2 | Automatic | 16 | since datum involves complex machinery as compared to design 2 ,the objective of achieving automatic operation is easy in design 2 |
|   | Ease of use | 12 |design 2 has  Easy input method,easy operation with LED indicating systems. |
|   | Portable | 0 | Both datum and design 2 are of same size and masses,portability is same for both. |
|   | Safety | 3 | the datum has long exposed blades while design 2 has compact system and no exposed sharp components making it safer to use . |  

| DESIGN IDEA NO | OBJECTIVE | SCORE GIVEN | JUSTIFICATION |
| --- | --- | --- | --- |
| 3 | Automatic | -8 |    Design 3 has complex machinery movements and requires more number of commands for funtioning hence difficult to acheive automatic functionality . |
|   | Ease of use | 0 | Design 3 has a input system which exposes user to the crushing teeths and hencee not easier to use. |
|   | Portable | 4 |   design 3 is smaller in size compared to datum and compact hence portable  |
|   | Safety | -6 | Since it has sharp teeths and gears exposed, it is not  safe as datum. | 



| DESIGN IDEA NO | OBJECTIVE | SCORE GIVEN | JUSTIFICATION |
| --- | --- | --- | --- |
| 4 | Automatic | 0 | both datum and design 4 are similar in mechanical components and require similar commands hence automatic function is of same level. |
|   | Ease of use | -6 |   Design 4 has complex  machinery  and user may find difficulty in  operating as compared to datum   |
|   | Portable | 0 |  Mass,components,and space required  for datum and Design 4 are similar hence equally portable   |
|   | Safety | -3 |   in Design 4 the long belts used are near to user interaction and hence less safe than datum.    |  

DESIGN 2
![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/final%20one.jpeg)

# LIST OF SUB SYSTEMS

1.Initializing crushing

2.Crushing

3.Displaying

4.Dispensing cups

# SUBSYSTEM LIST

 ![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/Screenshot%20(8).png?raw=true)
![](https://github.com/f-division-2019-2020-odd/Repo-14/blob/master/Screenshot%20(15).png?raw=true)



# SYSTEM INTERACTION DETAIL TABLE
Interaction details material interactions solids there is a change in a state from one subsystem to other.

## Energy interactions:
Electrical energy, in the process of crushing cups is converted into mechanical energy.

## Data interactions:
Signals (displaying the number of cups crushed,alerting the user etc)that must be processed from one subsystem to next subsystem.

## Material interactions :
In the crusher we are crushing plastic cups.Initially they will be present in their proper size but once they are crushed their volume will reduce,but not their state.So after crushing only the size of the cup is going to reduce.So there is no change in the state of from one subsystem to another.

## Spacial interaction:
Geometrical dimensions proper working and tolerance to different conditions.



## Initializing The Process

| INTERACTION | PUT A CUP | SENSE A CUP |
| ------ | ------ | ------ |
| Energy interaction | No | Yes |
| Data interaction | No | Yes |
| Material interaction | Yes | Yes |
|Spatial interaction | Yes | Yes |

To put a cup in the machine so that it could sense and start the operation material interaction is required.
To sense a cup and transmit the data,data interaction takes place.Energy interactions are required only to run the sensor. Spatial interactions are also necessary.

## Crushing Process

| INTERACTION | PUT A CUP | SENSE A CUP |
| ------ | ------ | ------ |
| Energy interaction | Yes | Yes 
| Data interaction | No| Yes |
| Material interaction | Yes | No |
|Spatial interaction | Yes | Yes |

To start the crushing machine energy is needed so energy interaction is necessary and to run the display energy is needed.
Data interactions are necessary for transmitting the information.Material interactions are there for crushing.
spatial interactions takes place in both crushing and indicating process.


## Displaying 

| INTERACTION | PUT A CUP | SENSE A CUP |
| ------ | ------ | ------ |
| Energy interaction | Yes | Yes |
| Data interaction | Yes| Yes |
| Material interaction | No | Yes |
|Spatial interaction | No | No |

To display the statistics and alerting the user energy interaction is very much necessary.To display the statistics the data interactions is necessary.The material interactions are obviously necessary for both displaying the statistics and alerting the user.Spatial interactions are necessary for both displaying the statistics and alerting the user.

## Dispensing 

| INTERACTION | PUT A CUP | SENSE A CUP |
| ------ | ------ | ------ |
| Energy interaction | Yes | Yes |
| Data interaction | Yes| Yes |
| Material interaction | No | Yes |
|Spatial interaction | No | No |

To dispense the crushed cups energy interaction is very much necessary.To dispense the cups the data interactions is necessary.The material interactions and Spatial interactions are also necessary for dispensing of the cups.

# COMPONENTS HIERARCHY

| SL.NO | COMPONENTS | APPROX COST |
| ------ | ------ | ------ |
| 1. | Arduino mega 2560 | 900/- |
| 2. | DC MOTORS | 450/- |
| 3. | Wooden boards | 500/- |
| 4. | Conveyor Belt | 300/- |
| 5. | Storage container | 100/- |
| 6. | LED Display | 150/- |
| 7. | Sensors | 200/- |
| 8. | Linkage bars | 400/- |
| 9. | Other parts | 500/- |


##  Below are the Identified and prioritized objectives for Seed Sowing Bot 

1.Wireless 

2.Detecting Obstacles 

3.Portable

4.Water resistant

5.User friendly 

## Assigning the weightage for the stated Objectives
|Objectives|Weightage|
|:---|:---|
|Wireless|9|
|Portable|4|
|Water resistant|6|
|User friendly|3|
|Detecting Obstacles|8|


## PUGH Chart

|Objectives|Weightage|Design idea-1|Design idea-2|Design idea-3|Design idea-4|
|:---|:---|:---|:---|:---|:---|
|Wireless|9|++|+|-| Datum|
|Portable|4|+|-|0| Datum|
|Water resistant|6|++|-|-| Datum|
|User friendly|3|++|0|0| Datum|
|Detecting Obstacles|8|-|++|++| Datum|
|+Score||37|25|8|0|
|-Score||8|10|15|0|
|Total||29|15|7|0|

### The best Concept Design selected is:Design-1


## Justification for PUGH Chart

|Design Idea No|Objective|Score given|Justification|
|:---|:---|:---|:---|
||Wireless|++|As the range of the WIFI module is more than the bluetooth module| 
||Detecting Obstacles|-|Since the IR sensors can not work in the sunlight| 
|1|Portable|+|As it less bulkier than the datum|
||Water resistant|++|Micro controller is beside the tank and also covered with the plastic|
||User friendly|++|As it can also take the input of the distance between the seeds |
||Wireless|+|As the range of the WIFI module is more than the bluetooth module| 
||Detecting Obstacles|++|Since the ultra sonic sensors can also work in the sunlight| 
|2|Portable|-|Due to the big turbine it is difficult for transportation|
||Water resistant|-|Due to the big turbine the water can penetrate inside easily|
||User friendly|0| It is same as the datum |
||Wireless|-|It is wired| 
||Detecting Obstacles|++|Since the ultra sonic sensors can also work in the sunlight| 
|3|Portable|0|It is same as the datum|
||Water resistant|-|As the micro controller is below the water and seed tank|
||User friendly|0|It is same as the datum|


## Selected Design
![](https://user-images.githubusercontent.com/46968429/52915441-28d87d00-32fa-11e9-8a6d-92b1ca647edb.jpg)

## Clustering of sub-functions and functions into subsystem in glass box
<img width="2779" alt="clustering of glass box" src="https://user-images.githubusercontent.com/46992509/53161435-01322f00-35f0-11e9-8afa-cb1f9864fc81.PNG">

## Identified list of Subsystems: 
|Sl. No|Subsystem name|
|:---|:---|
|1.|User Authentication-1|
|2.|Processing of seeds|
|3.|User Authentication-2|

## Functional tree Vs Component hierarchy
### Functional tree
![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/52777790-9d958800-306a-11e9-990d-98501f8dc03a.PNG)
### Component hierarchy
![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/Component1.PNG)
## System Interaction details table

||Subsystem-1||
|:---|:---|:---|
||Subsystem-2|Subsystem-3|
|Energy Interaction|No|Yes|
|Data Interaction|Yes|Yes|
|Material Interaction|Yes|No|
|Spatial Interaction|No|Yes|

### Explanation:

Between subsystem user authentication-1 and subsystem processing of seeds we observe:

1.There is no energy interaction-No energy is transformed between two systems.

2.There is no spatial interaction-No movements are noticed here.

3.It involves data interaction-Asks for loading of seeds and water.

4.It involves material interaction-Seeds and water are loaded.


Between subsystem processing of seeds and subsystem  user authentication-2 we observe:

1.There is energy interaction-Power transformation occurs between them.

2.There is data interaction-Displays user once the entire task is done.

3.There is spatial interaction-Moves in one direction,that is one degree of freedom it has.
 
4.It doesn't involve material interaction-No transfer of things is noticed.


||Subsystem-2||
|:---|:---|:---|
||Subsystem-1|Subsystem-3|
|Energy Interaction|No|Yes|
|Data Interaction|Yes|Yes|
|Material Interaction|Yes|No|
|Spatial Interaction|No|No|

### Explanation:

Between subsystem processing of seeds and subsystem user authentication-1 we observe:

1.There is no energy interaction-No energy is transformed between two systems.

2.There is no spatial interaction-No movements are noticed here.

3.It involves data interaction-Asks for loading of seeds and water.

4.It involves material interaction-Seeds and water are loaded.


Between subsystem user authentication-1 and subsystem user authentication-2 we observe:

1.There is energy interaction-Power transformation occurs between them.

2.There is data interaction-Displays user once the entire task is done.

3.There is no spatial interaction-No movements are noticed here.

4.It doesn't involve material interaction-No transfer of things is noticed.

||Subsystem-3||
|:---|:---|:---|
||Subsystem-1|Subsystem-2|
|Energy Interaction|Yes|No|
|Data Interaction|Yes|Yes|
|Material Interaction|No|Yes|
|Spatial Interaction|No|No|

### Explanation:

Between subsystem user authentication-2 and subsystem user authentication-1 we observe:

1.There is energy interaction-Power transformation occurs between them.

2.There is data interaction-Displays user once the entire task is done.

3.There is no spatial interaction-No movements are noticed here.

4.It doesn't involve material interaction-No transfer of things is noticed.


Between subsystem user authentication-1 and subsystem processing of seeds we observe:

1.There is no energy interaction-No energy is transformed between two systems.

2.There is no spatial interaction-No movements are noticed here.

3.It involves data interaction-Asks for loading of seeds and water.

4.It involves material interaction-Seeds and water are loaded.














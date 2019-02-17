##  Below are the Identified and prioritized objectives for Seed Sowing Bot 

1.It should be wireless 

2.Detecting Obstacles 

3.Portable

4.Water resistant

5.User friendly 

## Assigning the weightage for the stated Objectives
|Objectives|Weightage|
|:---|:---|
|It should be wireless|9|
|Portable|4|
|Water resistant|6|
|User friendly|3|
|Detecting Obstacles|8|


## PUGH Chart

|Objectives|Weightage|Design idea-1|Design idea-2|Design idea-3|Design idea-4|
|:---|:---|:---|:---|:---|:---|
|It should be wireless|9|++|+|-| Datum|
|Portable|4|+|+|0| Datum|
|Water resistant|6|++|-|-| Datum|
|User friendly|3|+|0|0| Datum|
|Detecting Obstacles|8|+|++|++| Datum|
|+Score||45|29|8|0|
|-Score||0|6|15|0|
|Total||45|23|7|0|

### The best Concept Design selected is:Design-1


## Justification for PUGH Chart

|Design Idea No|Objective|Score given|Justification|
|:---|:---|:---|:---|
||It should be wireless|18|| 
||Detecting Obstacles|8|| 
|1|Portable|4||
||Water resistant|12||
||User friendly|3||
||It should be wireless|9|| 
||Detecting Obstacles|16|| 
|2|Portable|4||
||Water resistant|-6||
||User friendly|0||
||It should be wireless|-9|| 
||Detecting Obstacles|16|| 
|3|Portable|0||
||Water resistant|-6||
||User friendly|0||


## Selected Design
![](https://user-images.githubusercontent.com/46968429/52914347-2ae80f00-32ed-11e9-9f67-ff3a96da89d1.jpg)

## Clustering of sub-functions and functions into subsystem in glass box
<img width="2782" alt="glass box" src="https://user-images.githubusercontent.com/46992509/52777869-c6b61880-306a-11e9-92d6-63fa06599d8d.PNG">

## Identified list of Subsystems: 
|Sl. No|Subsystem name|
|:---|:---|
|1.|User Authentication-1|
|2.|Processing of seeds|
|3.|User Authentication-2|

## Functional tree Vs Component hierarchy

## System Interaction details table

||Subsystem-1||
|:---|:---|:---|
||Subsystem-2|Subsystem-3|
|Energy Interaction|No|Yes|
|Data Interaction|Yes|Yes|
|Material Interaction|Yes|No|
|Spatial Interaction|No|Yes|

### Explanation:
Between subsystem user authentication-1 and subsystem processing of seeds we observe that there is no energy interaction and spatial interaction but we observe that it involves data interaction and material interaction.Between subsystem processing of seeds and subsystem  user authentication-2 we observe that there is energy interaction,data interaction and spatial interaction but we observe that it doesn't involve material interaction.


||Subsystem-2||
|:---|:---|:---|
||Subsystem-1|Subsystem-3|
|Energy Interaction|No|Yes|
|Data Interaction|Yes|Yes|
|Material Interaction|Yes|No|
|Spatial Interaction|No|No|

### Explanation:
Between subsystem processing of seeds and subsystem user authentication-1 we observe that there is no energy interaction and spatial interaction but we observe that it involves data interaction and material interaction.Between subsystem user authentication-1 and subsystem  user authentication-2 we observe that there is energy interaction,data interaction but we observe that it doesn't involve material interaction and spatial interaction .

||Subsystem-3||
|:---|:---|:---|
||Subsystem-1|Subsystem-2|
|Energy Interaction|Yes|No|
|Data Interaction|Yes|Yes|
|Material Interaction|No|Yes|
|Spatial Interaction|No|No|

### Explanation:
Between subsystem user authentication-2 and subsystem user authentication-1 we observe that there is energy interaction and data interaction but we observe that it doesn't involve spatial interaction and material interaction.Between subsystem user authentication-1 and subsystem processing of seeds we observe that there is no energy interaction and spatial interaction but we observe that it involves material interaction,data interaction. 














## Black Box Representation

<img width="2522" alt="black box new" src="https://user-images.githubusercontent.com/46992509/52778124-4643e780-306b-11e9-893c-63e48514b603.PNG">

## Main functions of a system

1.Digging

2.Sowing

3.Covering the area with soil

4.Checking moisture level of soil

5.Watering

6.Intimating completion of work 
## User action vs System behavior
|User action|System behavior|
|:---|:---|
|On the bot|--|
|--|The bot gets turn on and asks for loading|
|Loading seeds and water|--|
|--|Digging|
|--|Sowing|
|--|Covering with soil|
|--|Watering|
|--|Stops and intimates user if any obstacle if found|
|--|Alerts User once the entire task is done|
|--|Asks user for entering the distance between seeds|
|Enters the distance between two consecutive seeds|--|
|--|Proceeds|
|--|stops and alerts user if any obstacle is found|
|Off the button|--|
|--|The bot gets turn off|


## Function Tree
<img width="2582" alt="function tree" src="https://user-images.githubusercontent.com/46992509/52777790-9d958800-306a-11e9-990d-98501f8dc03a.PNG">




## Glass Box
<img width="2782" alt="glass box" src="https://user-images.githubusercontent.com/46992509/52777869-c6b61880-306a-11e9-92d6-63fa06599d8d.PNG">




## Morphological chart

|Functions|Method-1|Method-2|Method-3|Method-4 |
|:---|:---|:---|:---|:---|
|Seed Distribution|A cone with a adjustable mouth at bottom ![](https://tse1.mm.bing.net/th?id=OIP.1SBwDMXmnESX9T9b7tRJawHaFj&pid=15.1&P=0&w=206&h=155)|Turbine  ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT9ag-l63smeXmKe1kUw0bZE4NEF2BnMmiwPnr5HxkGajydiR0m)|seeds sowed through the plough ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSilgGcfYPEVUyP3nR_xw5f7QT_jYeWfZ_5gaDhgoj1sf6ZWI4_8g) |Rotating plate with holes in it![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/download.jpg?raw=true)|
| Movement|Wheels ![](https://tse1.mm.bing.net/th?id=OIP.J3Rv1O8IaJQe-n83oL419AHaHa&pid=15.1&P=0&w=150&h=150)|Caterpillar track![](https://tse2.mm.bing.net/th?id=OIP.r2xK-mPtezETiPvupRneewHaFA&pid=15.1&P=0&w=245&h=167)|Wheels with moving chain ![](https://tse2.mm.bing.net/th?id=OIP.qjtNegzEYiq6WBBLh-exmgHaHa&pid=15.1&P=0&w=200&h=200)|
|Mode of digging|Using spokes|Plough  ![](https://tse3.mm.bing.net/th?id=OIP.cVftLrDzHKVnJBOCnzwVrwHaFj&pid=15.1&P=0&w=225&h=169)||
| Watering mechanism|Sprinkler ![](https://tse2.mm.bing.net/th?id=OIP.phnCC_stBACkaC5tc7R9WwHaE8&pid=15.1&P=0&w=254&h=170)|Drip ![](https://tse2.mm.bing.net/th?id=OIP.Fr1fAY0UEeXoupNZZ9IXjgHaE9&pid=15.1&P=0&w=231&h=155)|Tank with sprayer ![](https://tse1.mm.bing.net/th?id=OIP.uC4IxmcMXn9QPNaXoP4fJQHaHa&pid=15.1&P=0&w=300&h=300)|
|Mode of covering with soil|Triangular plate|Rectangular strip |Roller ![](https://tse4.mm.bing.net/th?id=OIP.346AXatozvnQY0J-DY3Q_QHaFb&pid=15.1&P=0&w=214&h=158)|
|Mode of communication|WIFI module![](https://tse4.mm.bing.net/th?id=OIP.8KC3yflHx85mPXdPy7P1YwHaHP&pid=15.1&P=0&w=164&h=161)|Bluetooth Module![](https://tse1.mm.bing.net/th?id=OIP.cbk0A_o7Hgt4K98qgxZZ5QHaFj&pid=15.1&P=0&w=203&h=153)| Wired ![](https://tse4.mm.bing.net/th?id=OIP.jzJs5x6l1xhG5AnPwBxp9wHaFj&pid=15.1&P=0&w=204&h=154) | voice controller ![](https://tse1.mm.bing.net/th?id=OIP.-CrMHcVJT8uplHUrEyRJLAHaHF&pid=15.1&P=0&w=157&h=151)| 
|Detecting Obstacles |IR sensor ![](https://tse3.mm.bing.net/th?id=OIP.tu3BUo9QiIDFQdO0A-RZKAHaHa&pid=15.1&P=0&w=200&h=200)|Laser Sensor Detector ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSZB8-W_gh5cnFwr-t-3bkbH0fkOqCzgZUAjQzUY9V1W6ociPbz)|Photo electric sensor ![](https://tse3.mm.bing.net/th?id=OIP.PoTKgHlmGXwcWna4AuYEggAAAA&pid=15.1&P=0&w=200&h=200)||
|Alerting|LED ![](https://camo.githubusercontent.com/48352d1673d8ff0361cf2e7f36006b639aa5eac9/68747470733a2f2f696d616765732d6e612e73736c2d696d616765732d616d617a6f6e2e636f6d2f696d616765732f492f3331366c667174756a594c2e6a7067)|Buzzer ![](https://tse3.mm.bing.net/th?id=OIP.TFg--P6x52YGZeiBrEtTzwHaHa&pid=15.1&P=0&w=200&h=200)|Displaying the message ![](https://tse3.mm.bing.net/th?id=OIP.rankQM4KT0XSnXsOzUQj1AHaEK&pid=15.1&P=0&w=277&h=157)||

## Design 1
1.Led and buzzer

2.IR sensor

3.WIFI module

4.Roller

5.Sprinkler

6.Caterpillar track

7.Rotating plate With holes
![](https://user-images.githubusercontent.com/46968429/52915441-28d87d00-32fa-11e9-8a6d-92b1ca647edb.jpg)

## Design 2
1.Led

2.Rectangular plates

3.Drip

4.Ultra Sonic Sensors

5.Bluetooth module

6.Track with a chain

7. Turbine

![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/New%20Doc%202019-02-18%2010.03.24_1.jpg?raw=true)

## Design 3
1. Buzzer

2.Triangular plate

3.IR sensor

4.Sprinkler

5.Tyres

6.A cone with a adjustable mouth at bottom 

![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/New%20Doc%202019-02-18%2010.04.50_1.jpg?raw=true)

## Design 4
1.Tyres

2.Rectangular plate

3.Bluetooth module

4.Tank with sprayer 

5.Laser sensor

6.Led

7.seeds sowed through the plough 

![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/New%20Doc%202019-02-18%2010.04.12_1.jpg?raw=true)



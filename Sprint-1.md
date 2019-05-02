# Building phase
# Sub System 1(Processing of seeds) 
## Fabrication plan
|Part|Off the shelf part/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
|:---|:---|:---|:---|:---|
|1|10 rpm DC motor|-|-|-|
|2|IR sensor|-|-|-|
|3|Rotating disc|Acrylic|-|1 hour|
|4|LED|-|-|-|
|5|one relay|-|-|-|
|6|Chessy|Steel|Bended at edges|-|1/2 an hour|
## Interaction details after building
||Subsystem-1||
|:---|:---|:---|
||Subsystem-2|
|Energy Interaction|No|
|Data Interaction|Yes|
|Material Interaction|Yes|
|Spatial Interaction|No|

### Explanation:

Between subsystem processing of seeds  and User authentication subsystem we observe:

1.There is no energy interaction-No energy is transformed between two systems.

2.There is no spatial interaction-No movements are noticed here.

3.It involves data interaction-Asks for loading of seeds and water.

4.It involve material interaction-Seeds and water are loaded.


Between subsystem processing of seeds and subsystem  user authentication-2 we observe:

1.There is energy interaction-Power transformation occurs between them.

2.There is data interaction-Displays user once the entire task is done.

3.There is spatial interaction-Moves in one direction,that is one degree of freedom it has.
 
4.It doesn't involve material interaction-No transfer of things is noticed.



## Code

char forward(char data)
{  char fa;
   int a = digitalRead(7);
   while(data!='S'&&data!='B'&&data!='F'&&data!='L'&&a!=0)
   {
       a = digitalRead(7);  
      digitalWrite(en1,HIGH);
      digitalWrite(en2,HIGH); 
      digitalWrite(in1,LOW); 
      digitalWrite(in2,HIGH);
      digitalWrite(in3,LOW); 
      digitalWrite(in4,HIGH);  
      delay((10*100)/3);
    botstop();
      digitalWrite(12,HIGH);
      digitalWrite(13,LOW);
      delay(400);
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH); 
      digitalWrite(10,HIGH);
      digitalWrite(11,LOW);
      delay(1000);
      digitalWrite(10,HIGH);
      digitalWrite(11,HIGH);
      data=Serial.read();
      fa=data;
       a = digitalRead(7);
      
  }
 



  
## Flow chart

<img width="598" alt="Capture" src="https://user-images.githubusercontent.com/46992509/55335161-40d61b80-54b8-11e9-800d-b1e6719c4aed.PNG">


## Bill Of Material
![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/Screenshot%20(16).png)

## Image
<img width="500" alt="Capture2" src="https://user-images.githubusercontent.com/46992509/57064939-853a1e80-6ce5-11e9-9d0c-ddee351e73a9.PNG">


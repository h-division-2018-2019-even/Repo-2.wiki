# Sub System 2(User authentication)
## Flow chart 

<img width="591" alt="Capture1" src="https://user-images.githubusercontent.com/46992509/55335255-6c590600-54b8-11e9-8686-15f4ef24fad4.PNG">

## Fabrication plan
|Part|Off the shelf part/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
|:---|:---|:---|:---|:---|
|1|60 rpm DC motors-2|-|-|-|
|2|Ultrasonic sensor|-|-|-|
|3|2 Relay|-|-|-|
|4|LED|-|-|-|
|5|Motor driver|-|-|-|
|6|Chessy|Steel|Bended at edges|-|1/2 an hour|
|7|Water pump|-|-|-|
|8|Battery|-|-|-|

## Interaction details after building
|| Between Subsystem-2 and||
|:---|:---|:---|
||Subsystem-1|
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


## code
void setup() 
{
  pinMode(2,OUTPUT);
  pinMode(3,OUTPUT);
  pinMode(4,OUTPUT);
  pinMode(5,OUTPUT);
  pinMode(7,INPUT);
  pinMode(12,OUTPUT);
  pinMode(13,OUTPUT);
  pinMode(11,OUTPUT);
  pinMode(10,OUTPUT);
  Serial.begin(9600);
  digitalWrite(10,LOW);
  digitalWrite(11,LOW);
}
long duration;
int distance;
int en1=9;
int in1=2;
int in2=3;
int in3=4;
int in4=5;
int en2=8;

void backward()
{   
  digitalWrite(7,LOW);
  digitalWrite(6,LOW);
  digitalWrite(12,LOW);
  digitalWrite(13,LOW);
  digitalWrite(en1,HIGH);
  digitalWrite(en2,HIGH); 
  digitalWrite(in1,HIGH); 
  digitalWrite(in2,LOW);
  digitalWrite(in3,HIGH); 
  digitalWrite(in4,LOW);  
}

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
  
switch(data)
{
  case 'R':fa=forward(data);
          break;
  case 'L':backward();
          break;
  case 'F':left();
          break;
  case 'B':right();
          break;
  case 'S':botstop();
          break;
}    
 
   return (fa);
}
void left()
{ 
  digitalWrite(10,LOW);
  digitalWrite(11,LOW);
  digitalWrite(12,LOW);
  digitalWrite(13,LOW);
  digitalWrite(en1,HIGH);
  digitalWrite(en2,HIGH); 
  digitalWrite(in1,LOW); 
  digitalWrite(in2,HIGH);
  digitalWrite(in3,HIGH); 
  digitalWrite(in4,LOW);  
}
void right()
{
  digitalWrite(10,LOW);
  digitalWrite(11,LOW);
  digitalWrite(12,LOW);
  digitalWrite(13,LOW);
  digitalWrite(en1,HIGH);
  digitalWrite(en2,HIGH); 
  digitalWrite(in1,HIGH); 
  digitalWrite(in2,LOW);
  digitalWrite(in3,LOW); 
  digitalWrite(in4,HIGH);  
}
void botstop()
{
  digitalWrite(11,LOW);
  digitalWrite(10,LOW);
  digitalWrite(12,LOW);
  digitalWrite(13,LOW);
  digitalWrite(en1,LOW);
  digitalWrite(en2,LOW); 
  digitalWrite(in1,LOW); 
  digitalWrite(in2,LOW);
  digitalWrite(in3,LOW); 
  digitalWrite(in4,LOW);

    
}
void loop()
{   
  int a=digitalRead(7);
  char data=Serial.read();
  Serial.println(a);
switch(data)
{
  case 'R':if(a!=0)
          forward(data);
          break;
  case 'L':backward();
          break;
  case 'F':left();
          break;
  case 'B':right();
          break;
  case 'S':botstop();
          break;
}
while(a==0)
{
  botstop();
  Serial.println("The water is empty ");
  a=digitalRead(7);
  data=Serial.read();
  Serial.println(a);
switch(data)
{

  case 'R':if(a!=0)
          forward(data);
          break;
  case 'L':backward();
          break;
  case 'F':left();
          break; 
  case 'B':right();
          break;
  case 'S':botstop();
          break;
}
}
}          

## Bill Of Material
![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/Screenshot%20(19).png)
## Circuit Diagram
![](https://github.com/h-division-2018-2019-even/Repo-2/blob/master/circuit1%20(1).png)
## Image
<img width="200" alt="Capture" src="https://user-images.githubusercontent.com/46992509/57064870-4e640880-6ce5-11e9-8a50-ce5efb3fb2c1.PNG">
Image for digging

<img width="500" alt="Capture23" src="https://user-images.githubusercontent.com/46992509/57065778-1dd19e00-6ce8-11e9-869c-c3a3ebbd1a28.PNG">
## Image for Watering

<img width="579" alt="Capture4" src="https://user-images.githubusercontent.com/46992509/57066029-c122b300-6ce8-11e9-996f-5f92743fa752.PNG">

## Functionality test plan
||Planed inputs for the functions|Test procedure for checking function|Expected output for the function|Actual output after testing|Pass/Fail|
|:---|:---|:---|:---|:---|:---|
|1|Power|Directly connected to battery|Movement of wheels|Movement of Wheels|Pass|




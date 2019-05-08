## SUB-SYSTEM NAME:

Movement 


## FABRICATION PLAN
The steel rod needed some cutting work to make the slider mechanism . The DC motors are connected in series so they required soldering. Peices of foam board were used to reduce the friction between the acrylic sheet and the metal slider.


## INTERACTION ASPECT DETAILS:


|-|MOVEMENT|
|-|-|
|Data Interaction|Gesture based movement requires  data transfer.|
|Material Interaction|-| 
|Energy Interaction|-| 
|Spatial interaction|-|
  

## PROGRAM

void setup()

{

  pinMode(5,OUTPUT);
 
pinMode(6,OUTPUT);
 
pinMode(7,OUTPUT);

 pinMode(8,OUTPUT);

 pinMode(11,OUTPUT);

 pinMode(12,OUTPUT);

   Serial.begin(9600);

   
pinMode(13,OUTPUT);
}

void loop()

{

char x=Serial.read();

if(x=='4')

{

  digitalWrite(7,HIGH);

 digitalWrite(8,LOW);

 digitalWrite(11,HIGH);

 digitalWrite(12,LOW);

}

if(x=='2')

{

  digitalWrite(8,LOW);

 digitalWrite(7,HIGH);

 digitalWrite(12,HIGH);

 digitalWrite(11,LOW);

}


if(x=='3')

{


  digitalWrite(8,HIGH);

 digitalWrite(7,LOW);

 digitalWrite(12,LOW);

 digitalWrite(11,HIGH);

}

if(x=='1')

{

  digitalWrite(8,HIGH);

 digitalWrite(7,LOW);

 digitalWrite(12,HIGH);

 digitalWrite(11,LOW);

}

}


## BUILT-SUBSYSTEM PHOTO
![IMG-20190421-WA0025](https://user-images.githubusercontent.com/46927366/56469327-38895480-6456-11e9-8520-5339757de854.jpg)


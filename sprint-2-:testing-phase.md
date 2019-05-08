# CRANE ARM
## FABRICATION PLAN:
Acrylic sheet of required dimensions was cut using laser cutting machine. These pieces of acrylic sheet were then combined to make the crane arm link and a sliding mechanism for the crane arm. A DC motor was attached to Arduino and the metal chassis, which controlled the length of a thread, on whose end was a hook. This thread is then hung around the linkage, on whose either ends a pulley is attached.

## INTERACTION:
This subsystem shares spatial interaction with subsystem 1, and data interaction with subsystem 1.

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

if(x=='6')

{

   digitalWrite(8,LOW);

 digitalWrite(7,LOW);

 digitalWrite(12,LOW);

 digitalWrite(11,LOW);

}

if (x=='5')

{

   digitalWrite(8,LOW);

 digitalWrite(7,LOW);

 digitalWrite(12,LOW);

 digitalWrite(11,LOW);

   digitalWrite(6,HIGH);

 digitalWrite(5,LOW);

 delay(2000);

  digitalWrite(7,HIGH);

 digitalWrite(8,LOW);

 digitalWrite(11,HIGH);

 digitalWrite(12,LOW);

 delay(500);

 

 digitalWrite(5,HIGH);

 digitalWrite(6,LOW);

 digitalWrite(8,LOW);

 digitalWrite(7,LOW);

 digitalWrite(12,LOW);

 digitalWrite(11,LOW);

 delay(2000);

digitalWrite(8,LOW);

 digitalWrite(7,LOW);

 digitalWrite(12,LOW);

 digitalWrite(11,LOW); 
 
  digitalWrite(6,LOW);
 
digitalWrite(5,LOW);

}


}


## IMAGE OF SUBSYSTEM 2:
![](https://user-images.githubusercontent.com/46936484/56778843-04b38380-67f6-11e9-880f-72d9ba54d86e.jpg)



# shooting unit 
## FABRICATION PLAN:
The shooting unit consists of two units one which is made of steel plates and combined using screws and nuts, bolts, washers. It also has a wooden cross and a nails mechanism to shoot the bands. The stepper motor is joined to the wooden cross which rotates and shoots the bands.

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



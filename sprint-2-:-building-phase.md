# shooting unit
## FABRICATION PLAN:
steel plates were used along with acrylic sheets and nuts, bolts, washers .Laser cutting was used to manufacture the parts accurately . Wooden cross and nails and a stepper motor is used to shoot the rubber bands. And a dc motor to rotate it in a 180 degrees.

## INTERACTION:
This subsystem shares spatial interaction with subsystem 1, and data interaction with subsystem 1.

## PROGRAM
/*
   -- tcp/ip --
   
   This source code of graphical user interface 
   has been generated automatically by RemoteXY editor.
   To compile this code using RemoteXY library 2.3.3 or later version 
   download by link http://remotexy.com/en/library/
   To connect using RemoteXY mobile app by link http://remotexy.com/en/download/                   
     - for ANDROID 4.1.1 or later version;
     - for iOS 1.2.1 or later version;
    
   This source code is free software; you can redistribute it and/or
   modify it under the terms of the GNU Lesser General Public
   License as published by the Free Software Foundation; either
   version 2.1 of the License, or (at your option) any later version.    
*/

//////////////////////////////////////////////
//        RemoteXY include library          //
//////////////////////////////////////////////

// RemoteXY select connection mode and include library 
#define REMOTEXY_MODE__ESP8266WIFI_LIB
#include <ESP8266WiFi.h>

#include <RemoteXY.h>

// RemoteXY connection settings 
#define REMOTEXY_WIFI_SSID "BVB_ESP8266_14"
#define REMOTEXY_WIFI_PASSWORD "123456789"
#define REMOTEXY_SERVER_PORT 6377


// RemoteXY configurate  
#pragma pack(push, 1)
uint8_t RemoteXY_CONF[] =
  { 255,4,0,0,0,21,0,8,13,0,
  5,23,17,16,30,30,2,26,31,5,
  23,58,16,30,30,2,26,31 };
  
// this structure defines all the variables of your control interface 
struct {

    // input variable
  int8_t joystick_1_x; // =-100..100 x-coordinate joystick position 
  int8_t joystick_1_y; // =-100..100 y-coordinate joystick position 
  int8_t joystick_2_x; // =-100..100 x-coordinate joystick position 
  int8_t joystick_2_y; // =-100..100 y-coordinate joystick position 

    // other variable
  uint8_t connect_flag;  // =1 if wire connected, else =0 

} RemoteXY;
#pragma pack(pop)

/////////////////////////////////////////////
//           END RemoteXY include          //
/////////////////////////////////////////////
int LM1 = D0,LM2 = D2,RM1 = D1, RM2 = D3;
int PM11 = D5,PM12 = D6,PM21 = D7, PM22 = D8;



void setup() 
{
  pinMode(LM1 , OUTPUT);
  pinMode(LM2 , OUTPUT);
  pinMode(RM1 , OUTPUT);
  pinMode(RM2 , OUTPUT);
  pinMode(PM11 , OUTPUT);
  pinMode(PM12 , OUTPUT);
  pinMode(PM21 , OUTPUT);
  pinMode(PM22 , OUTPUT);
  delay(10);
  digitalWrite(LM1,LOW);
  digitalWrite(LM2,LOW);
  digitalWrite(RM1,LOW);
  digitalWrite(RM2,LOW);
  digitalWrite(PM11,LOW);
  digitalWrite(PM12,LOW);
  digitalWrite(PM21,LOW);
  digitalWrite(PM22,LOW);
    Serial.begin(9600);
  WiFi.mode(WIFI_STA);    /* Set WiFi to station mode */
  WiFi.disconnect();     /* disconnect from an AP if it was Previously  connected*/
  delay(100);
  WiFi.begin(REMOTEXY_WIFI_SSID,REMOTEXY_WIFI_PASSWORD);
  while (WiFi.status() != WL_CONNECTED) {
     yield();
  }
  IPAddress ip = WiFi.localIP();
  Serial.println(ip);
  RemoteXY_Init (); 
delay(5000);
  // TODO you setup code
  
}

void loop() 
{ 
    int Cx=0,Cy=0,Px=0,Py=0;
    RemoteXY_Handler ();
  
    Cx = RemoteXY.joystick_1_x   ;
    Cy = RemoteXY.joystick_1_y   ;
    Px = RemoteXY.joystick_2_x ;
    Py = RemoteXY.joystick_2_y ;
    delayMicroseconds(10);
   
 // Serial.println("Data");
    Serial.print(Cx);
    Serial.print("    ");
    Serial.print(Cy);
    Serial.print("    ");
    Serial.print(Px);
    Serial.print("    ");
    Serial.println(Py); 
    if(Cx < -90)
    {
      Serial.println("Forward");
      digitalWrite(LM1,LOW);
      digitalWrite(LM2,HIGH);
      digitalWrite(RM1,LOW);
      digitalWrite(RM2,HIGH);
      //delay(50);
    }
    else if(Cx > 90 )
    {
      Serial.println("Backward");
      digitalWrite(LM1,HIGH);
      digitalWrite(LM2,LOW);
      digitalWrite(RM1,HIGH);
      digitalWrite(RM2,LOW);
      //delay(50);
    }
    else if(Cy > 90)
    {
      Serial.println("Right");
      digitalWrite(LM1,LOW);
      digitalWrite(LM2,HIGH);
      digitalWrite(RM1,HIGH);
      digitalWrite(RM2, LOW);
      //delay(50);
    }
    else if(Cy < -90 )
    {
      Serial.println("Left");
      digitalWrite(LM1,HIGH);
      digitalWrite(LM2,LOW);
      digitalWrite(RM1,LOW);
      digitalWrite(RM2,HIGH);
      //delay(50);
    }
    else
    {
      digitalWrite(LM1,LOW);
      digitalWrite(LM2, LOW);
      digitalWrite(RM1,LOW);
      digitalWrite(RM2,LOW);
     // delay(50);
    }
// }
 //if(Px != 0 & Py != 0)
  //{
    if(Px > 90)
    {
      digitalWrite(PM11,LOW);
      digitalWrite(PM12,HIGH);
      delay(100);
      digitalWrite(PM11,LOW);
      digitalWrite(PM12,LOW);
      
    }
    else if(Px < -90)
    {
      digitalWrite(PM11,HIGH);
      digitalWrite(PM12,LOW);
      delay(100);
      digitalWrite(PM11,LOW);
      digitalWrite(PM12,LOW);
      
    }
    else
    {
      digitalWrite(PM11,LOW);
      digitalWrite(PM12,LOW);
      //delay(50);
    }
    if(Py > 90)
    {
      digitalWrite(PM21,HIGH);
      digitalWrite(PM22,LOW);
      delay(100);
      digitalWrite(PM21,LOW);
      digitalWrite(PM22,LOW);
      
    }
    else if(Py < -90)
    {
      digitalWrite(PM21,LOW);
      digitalWrite(PM22,HIGH);
      delay(100);
      digitalWrite(PM21,LOW);
      digitalWrite(PM22,LOW);
      
    }
    else
    {
      digitalWrite(PM21,LOW);
      digitalWrite(PM22,LOW);
      //delay(50);
    }  

}

## IMAGE OF SUBSYSTEM 2:
![WhatsApp Image 2019-05-08 at 1 36 37 PM (1)](https://user-images.githubusercontent.com/46953458/57360220-3c77df00-7197-11e9-8da4-2aedd0ffa891.jpeg)
![WhatsApp Image 2019-05-08 at 1 36 34 PM](https://user-images.githubusercontent.com/46953458/57360237-41d52980-7197-11e9-90a2-26ee321b6126.jpeg)
![WhatsApp Image 2019-05-08 at 1 36 37 PM](https://user-images.githubusercontent.com/46953458/57360246-4699dd80-7197-11e9-8c33-25e6acc69366.jpeg)




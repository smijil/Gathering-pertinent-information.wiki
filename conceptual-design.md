## Design a gesture based crane for a museum, it must be user friendly and must have maximum range of gesture control,and it should have an alternate mode for control from a device.It must have dimensions 10 *10 *15 inch,weighing not more than 3kg and and must be able to pick and place the object of upto 10 grams,the total budget should not exceed more than Rs.4000.It must be able to change its direction and must have maximum range. It must notify if there is any obstacle in the path.
## BLACK BOX REPRESENTATION
![Screenshot (29)](https://user-images.githubusercontent.com/46953458/57354538-4f83b280-7189-11e9-94e9-4447339ef020.png)
## MAIN FUNCTIONS
1. Gesture controlled propagation.
2. Aiming.  
3. Shooting.
## USER INTERACTION-SYSTEM BEHAVIOR TABLE
# MOVEMENT

|USER|SYSTEM|
|-|-|
|Switch the device on|The device starts|
|Provide signals through gestures|Move according to the gestures given|

# OBSTACLE NOTIFICATION
|USER|SYSTEM|
|-|-|
| Provide gestures so that the bot reaches the object.     |Sense the object|
| |Stop|
|       |Notify the user|

# PLACE OBJECT
|USER|SYSTEM|
|-|-|
|       |Lift the object.|
|Move the bot through gestures.|Moves the object.|
|Stops giving gestures when the bot is at the place where the object is to be dropped. |Stops|
|        |Places the object.|
![Screenshot (32)](https://user-images.githubusercontent.com/46953458/57355063-cec5b600-718a-11e9-987b-b7784778da85.png)

## FUNCTIONAL TREE
![Screenshot (30)](https://user-images.githubusercontent.com/46953458/57354739-e8b2c900-7189-11e9-9133-146a03df08a1.png)

## GLASS BOX REPRESENTATION
![Screenshot (31)](https://user-images.githubusercontent.com/46953458/57354908-75f61d80-718a-11e9-8656-e4f73fb5f5b6.png)



## MORPHOLOGICAL CHART

## FUNCTION-MOVEMENT

SUB-FUNCTION|1ST ALTERNATIVE|2ND ALTERNATIVE|3RD ALTERNATIVE
-|-|-|-
SENSING GESTURES|Gyroscopic sensor|Accelerometer|IR sensor
MOVEMENT|Chain drives|4 wheeled structure|3 wheeled structure |

## FUNCTION-SENSING OBJECT

SUB-FUNCTION|1ST ALTERNATIVE|2ND ALTERNATIVE|3RD ALTERNATIVE
-|-|-|-
SENSING THE OBJECT|Proximity sensor|IR sensor| |
NOTIFYING THE USER|LED|Buzzer|  |

## FUNCTION-PICKING AND PLACING OBJECT

SUB-FUNCTION|1ST ALTERNATIVE|2ND ALTERNATIVE|3RD ALTERNATIVE| 4TH ALTERNATIVE
-|-|-|-|-
PICKING AND PLACING THE OBSTACLE|Linkage arm|Scissor mechanism| Pulley mechanism| A 6-linkage pulley hybrid

## CONCEPTS

CONCEPT 1

 ![design 1bb](https://user-images.githubusercontent.com/46929012/52836206-d5a2d680-310f-11e9-9b6b-a62b4315e4a3.jpg)

CONCEPT 2

![design 2 e](https://user-images.githubusercontent.com/46929012/52836372-5366e200-3110-11e9-84f3-c7cc810f1040.jpg)

CONCEPT 3 

![design 3 e](https://user-images.githubusercontent.com/46929012/52836481-b5bfe280-3110-11e9-9e02-bab03730c732.jpg)

CONCEPT 4

![design 4 e](https://user-images.githubusercontent.com/46929012/52836567-249d3b80-3111-11e9-9bb3-b0da76caeaa0.jpg)

CONCEPT 5

![design 5](https://user-images.githubusercontent.com/46929012/53038494-e900c980-34a2-11e9-9330-583d82d7b0b0.jpg)
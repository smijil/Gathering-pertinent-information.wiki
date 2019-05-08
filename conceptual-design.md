## Problem Definition 
Design a tank that is gesture controlled, electrically well insulated, is safe with enough space to store missiles
and easy to use, with specific number of gestures, limited range of wireless transmission, limited size of the tank
and limited line of sight and has to be build in an affordable range of price. 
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

![IMG_20190213_114633](https://user-images.githubusercontent.com/46953458/57363556-f3c42400-719e-11e9-8820-d3871bb4bf6e.jpg)


CONCEPT 2

![IMG_20190213_131603](https://user-images.githubusercontent.com/46953458/57363586-0179a980-719f-11e9-9ef5-bd7a58e8670b.jpg)


CONCEPT 3 

![IMG-20190328-WA0010](https://user-images.githubusercontent.com/46953458/57364129-27ec1480-71a0-11e9-8b06-5a4f8f338f3b.jpg)


CONCEPT 4

![IMG_20190213_121152](https://user-images.githubusercontent.com/46953458/57363568-f7f04180-719e-11e9-829a-61b51d6e6df9.jpg)


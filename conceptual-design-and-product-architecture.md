## Weightage for stated objectives
|Objectives | Weightage |
|-|-|
|Maximum range| 6|
|Easy to use|7|
|Gesture control |8|
|Alternative device control|4 |

## PUGH CHART
|Objectives|Weightage| Design idea 1| Design idea 2| Design idea 3 |Design idea 4 | Design idea 5|
|-|-|-|-|-|-|-|
|Maximum range | 6 | 0 |DATUM | 0  | 0  | 0|
|Easy to use| 7 | - | DATUM  |  - |  - |  +|
|Gesture control| 8|  -| DATUM | 0  |  0 | 0| 
|Alternate device control| 4| -  |  DATUM | - |  0 |0|
|Positive score||0|0|0|0|7|
|Negative score||-15|0|-11|-7|0|
|Total score||-15|0|-11|-7|7|


## JUSTIFICATION OF PUGH CHART-

DESIGN IDEA NO.|OBJECTIVE|SCORE GIVEN|JUSTIFICATION
-|-|-|-
1|MAXIMUM RANGE|0|Both the designs will have the same range.
1|EASY USAGE|-7|The design 1 is based on spring shooting, whose spring is difficult and can sometimes the spring might come out.
1|GESTURE CONTROL|-8|Both of them are gesture controlled,but controlling a spring system would be more complicated.
1|Alternate device control|-4|Controlling a spring will require more control than linkage
2|MAXIMUM RANGE|0|Both the designs will have the same range.
2|EASY USAGE|-7|The design 3 is based on wooden cross mechanism..
2|GESTURE CONTROL|0|Both of them are gesture controlled,but controlling a wooden cross mechanized shooting unit would be more complicated, as it might get weak at the cross.
2|Alternate device control|-4|Controlling a wooden cross mechanism will be better to operate.
3|MAXIMUM RANGE|0|Both the designs will have the same range.
3|EASY USAGE|-7|The design 4 is based on 4 rubber band mechanism, which is less convenient than the spring and wooden cross mechanism.
3|GESTURE CONTROL|0|Both of them are gesture controlled.
3|Alternate device control|0|controlling is almost the same.
4|MAXIMUM RANGE|The range is same.
4|EASY USAGE|This design is based on a spark chamber, which ignites the fuel to shoot, it is very complex system to make and maintain.
4|ALTERNATE DEVICE CONTROL| controls are very complex and not easy.

## SELECTED DESIGN- DESIGN 2
![design 5](https://user-images.githubusercontent.com/46929012/53076068-c1e2e000-3514-11e9-816f-885000b06bbe.jpg)

![](![53038494-e900c980-34a2-11e9-9330-583d82d7b0b0](https://user-images.githubusercontent.com/46936484/53070525-737a1500-3505-11e9-9674-1d7b61bb6968.jpg))




## Sub System list

|S.I |  Sub System name|
|-|-|
|1|Movement and sense|
|2|shooting unit and Control| |


# System interaction details table

 ## Sub System 1(shooting AND CONTROL) 

-|Sub System 1(Movement and sense)|Sub System 2(shooting unit)|
-|-|-|
Data Interaction|-|Data is received and sent to shooting unit.||
Material Interaction|-|-|
Energy Interaction|-|-|
Spatial interaction|The shooting unit system will be kept above the movement system|-|

## Sub System 1(MOVEMENT AND SENSE)

|-|Sub System 2(mobile gyroscope)|Sub System 3(shooting unit and control)|
|-|-|-|
|Data Interaction|movement gesture is received|gesture based movement requires  data transfer|
|Material Interaction|-|-|
|Energy Interaction|-|-|
|Spatial interaction|The moment system will be below the shooting unit mechanism|-|

## FUNCTIONAL TREE VS COMPONENT HIERARCHY


![Screenshot (33)](https://user-images.githubusercontent.com/46953458/57355456-b30edf80-718b-11e9-8805-ee9d40d0f339.png)



![Screenshot (32)](https://user-images.githubusercontent.com/46953458/57355063-cec5b600-718a-11e9-987b-b7784778da85.png)


## System interaction details table
### MOVEMENT AND SENSE
|USER|SYSTEM|
|-|-|
|The user provides signals  through gestures | The bot identifies the signals
|The user provides gestures to the bot and move it near the object| Sense the object|
| |Notify the user|

### GESTURE GLOVE
|USER|SYSTEM|
|-|-|
|Provides gestures.|The signals are sent to the bot|
| |The bot performs the functions accordingly|


### shooting unit AND CONTROL

|USER|SYSTEM|
|-|-|
|Commands through the mobile  | shoots the object.|
|Provides gestures for the bot to reach the desired place|Moves accordingly|
|Commands through the mobile|shoots the object|


 




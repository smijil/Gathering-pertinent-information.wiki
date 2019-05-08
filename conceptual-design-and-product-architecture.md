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
1|EASY USAGE|-7|The design 1 is based on pulley, whose thread can sometimes get entangled.
1|GESTURE CONTROL|-8|Both of them are gesture controlled,but controlling a pulley system would be more complicated.
1|Alternate device control|-4|Controlling a pulley drive will require more control than linkage
3|MAXIMUM RANGE|0|Both the designs will have the same range.
3|EASY USAGE|-7|The design 3 is based on scissor mechanism,the crane arm is less voluntary.
3|GESTURE CONTROL|0|Both of them are gesture controlled,but controlling a scissor mechanized crane arm would be more complicated, as it is comparatively less voluntary.
3|Alternate device control|-4|COntrolling a scissor will require more control than linkage.
4|MAXIMUM RANGE|0|Both the designs will have the same range.
4|EASY USAGE|-7|The design 4 is based on 4 linkage mechanism,, which is less convenient than 5 linkage mechanism.
4|GESTURE CONTROL|0|Both of them are gesture controlled.
4|Alternate device control|0|controlling both is almost the same
5|MAXIMUM RANGE|0|Both the designs will have the same range.
5|EASY USAGE|7|The design 5 is based on a 6 linkage-pulley hybrid, which is more easier to use that a 5 linkage mechanism..
5|GESTURE CONTROL|0|Both of them are gesture controlled.
5|Alternate device control|0|controlling both is almost the same


## SELECTED DESIGN- DESIGN 5

![design 5](https://user-images.githubusercontent.com/46929012/53076068-c1e2e000-3514-11e9-816f-885000b06bbe.jpg)

![](![53038494-e900c980-34a2-11e9-9330-583d82d7b0b0](https://user-images.githubusercontent.com/46936484/53070525-737a1500-3505-11e9-9674-1d7b61bb6968.jpg))




## Sub System list

|S.I |  Sub System name|
|-|-|
|1|Movement and sense|
|2|Gesture glove|
|3|Crane arm and Control| |


# System interaction details table

 ## Sub System 3(CRANE ARM AND CONTROL) 

-|Sub System 1(Movement and sense)|Sub System 2(Gesture glove)|
-|-|-|
Data Interaction|-|Data is received and sent to crane arm.||
Material Interaction|-|-|
Energy Interaction|-|-|
Spatial interaction|The crane arm system will be kept above the movement system|-|


## Sub System 2(GESTURE GLOVE)

|-|Sub System 1(Movement and sense)|Sub System 3(Crane arm and control)|
|-|-|-|
|Data Interaction|Gesture based movement requires data transfer.|Data is sent from gesture glove to the arm to take its task into action.|
|Material Interaction|-|-|
|Energy Interaction|-|-|
|Spatial interaction|-|-|




## Sub System 1(MOVEMENT AND SENSE)

|-|Sub System 2(Gesture glove)|Sub System 3(Crane arm and control)|
|-|-|-|
|Data Interaction|movement gesture is received|gesture based movement requires  data transfer|
|Material Interaction|-|-|
|Energy Interaction|-|-|
|Spatial interaction|The moment system will be below the crane arm mechanism|-|

## FUNCTIONAL TREE VS COMPONENT HIERARCHY

![function tree](https://user-images.githubusercontent.com/46929012/53075568-85fb4b00-3513-11e9-8d3e-0b2f9b859e4d.png)

![function tree01](https://user-images.githubusercontent.com/46929012/53075908-5862d180-3514-11e9-923b-afd7de39bd27.png)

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


### CRANE ARM AND CONTROL

|USER|SYSTEM|
|-|-|
|Commands through the glove   | Picks the object.|
|Provides gestures for the bot to reach the desired place|Moves accordingly|
|Commands through the glove|Place the object|


 




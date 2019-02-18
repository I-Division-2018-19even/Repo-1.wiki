## BLACK BOX REPRESENTATION:
![screenshot 53](https://user-images.githubusercontent.com/46928249/52634928-7d40be80-2eee-11e9-8050-3aca03dc7d8a.png)

## MAIN FUNCTIONS:

* Storage
* Mobility
* Rotation
## USER INTERACTION-SYSTEM BEHAVIOR TABLE: 

### 1)Storage :
|User   | System |
|-------|--------|
|Switch is turned on| (1) System gets activated|
|                   |                          |
|Loads the paper balls|(1) Senses the paper balls |
|                      |(2) Lifts the paper balls  |
|                      |(3) Opens the mouth        |
|                      |(4) Puts inside the body   |
|                      |(5) Stores inside it       | 

### 2) Rotation: 
|User   | System |
|-------|--------|
|Gives command to rotate |(1) Accepts the command |
|                        |(2) System rotates      |

### 3)Mobility : 
|User  |System   |
|------|---------|
|Gives command to follow user | (1) Accepts the command |
|User moves around | (1) System calculates distance and follows |
|                  |(2) System stops | 

## FUNCTIONAL TREE
![screenshot 64](https://user-images.githubusercontent.com/46928249/52688715-8dec4580-2f7d-11e9-8a8f-d3625dd5a762.png)

## GLASS BOX REPRESENTATION:
![screenshot 59](https://user-images.githubusercontent.com/46928249/52687683-0ac8f080-2f79-11e9-9f0b-c178e07e4eb0.png)


## Morphological Chart:
![screenshot 68](https://user-images.githubusercontent.com/46928249/52852547-ed458380-313e-11e9-988c-7d5e09b6d863.png)


# PUGH CHART : 
## Weights assigned to prioritized objectives:
| OBJECTIVES  | WEIGHTAGE  | DESIGN 1  | DESIGN 2  | DESIGN 3  | DESIGN 4  |
|-------------|------------|-----------|-----------|-----------|-----------|
|Entertainer|    7   |datum |    ++   | 0      |  +          | 
|Portable |  5     | datum    |  ++      | -         |  +         |         
|User-friendly |  8  |datum  |   +     |    +    |    0      |           
|Mobility  |  6  | datum   | ++      |    +     |    0       |           
|          |      |       |        |          |          | 
| + score  |      |       |    44     |   14    |   12       |        
| - score  |       |     |     0  |     -5    |       0    |    
|total |     |        |   44   |   9   |   12    |           
       
## Justification:

### Entertainer:

|Design no: | Score: | Justification: |
|-----------|--------|----------------|
|2 | ++ | The loader lifting mechanism and the rotation by castor wheels make it seem quite amusing.|
|3 | 0  | The pick and place mechanism and the shutter mechanism of opening of mouth make up as much of entertainment as datum.|
|4 | + | The hexa walking mechanism of the bot is quite attractive.|

### Portable:

|Design no: | Score: | Justification: |
|-----------|--------|----------------|
|2 | ++ | The body of the bot is compact making it easily portable.|
|3 | - | The shutter mechanism makes it difficult to move the bot because of the sensitive components on the top.|
|4 | + | Easy to move due to symmetrical body design.|

### User friendly:

|Design no: | Score: | Justification: |
|-----------|--------|----------------|
|2 | + | The main switch and keypad make it more user friendly when compared to other mechanical options.|
|3 | + | Even this design involves the keypad hence more user friendly.|
|4 | 0 | This design has only one switch similar to design 1, hence limiting the number of functionalities to 1.|

### Mobility:

|Design no: | Score: | Justification: |
|-----------|--------|----------------|
|2 | ++ | Easily available and controllable general wheels and castor wheels.|
|3 | + | Three wheel system, hence more controllable than caterpillar wheels.|
|4 | 0 | Hexa walking mechanism requires atleast more than 10 servo motors and is as mobile as caterpillar wheels.|







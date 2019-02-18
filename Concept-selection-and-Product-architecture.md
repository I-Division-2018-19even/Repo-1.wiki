# OBJECTIVES:
1.Entertainer

2.Portable

3.User friendly

4.Mobility

# WEIGHTAGE:

|Objectives | Weightage|
|-----------|----------|
|Entertainer| 7 |
|Portable| 5|
|User friendly|8|
|Mobility|6|

# CONCEPT DESIGN:

## DESIGN 1
![l](https://user-images.githubusercontent.com/46920842/52916438-845c3800-3305-11e9-9c9a-630e1c33ef2d.jpeg)

* The movement of the whole system is through caterpillar wheels.
* Scissor mechanism is used for lifting.
* The mouth opens through two door mechanism.
* Container used for storing is cuboid.
* Sensors used IR sensors and  ultrasonic sensor for detection.
* The system gets activated by mechanical switch.

 ## DESIGN 2
![new doc 2019-02-17 10 16 14_5](https://user-images.githubusercontent.com/46929385/52933951-e454dd80-3309-11e9-8dd9-0abaa4e2ec68.jpg)


* The movement is through four wheels.
* Lifting is done by loader bucket using linkage mechanism.
* Mouth opens with help of a linkage and hinge.
* Container used for storing is cylinder.
* IR and ultrasonic sensors are used for detection.
* The system gets activated or gets command from keypad.

## DESIGN 3
![j](https://user-images.githubusercontent.com/46920842/52916433-6f7fa480-3305-11e9-838c-2c5d26618691.jpeg)

* Mobility is supported by 3 wheels.
* Claw is used for lifting and dropping purpose.
* Shutter mechanism is used for opening the mouth.
* Container used for storing is frustum.
* IR and ultrasonic sensors are used for detection.
* The system gets activated using keypad.

## DESIGN 4
![m](https://user-images.githubusercontent.com/46920842/52916398-039d3c00-3305-11e9-8a94-6d20d0757a24.jpeg)

* Hexa walking system is used for movement.
* Loader bucket with help of servos used for lifting purpose.
* Mouth opens using one door mechanism.
* Container used for storing is hexagonal.
* Laser and proximity sensors are used for detection.
* The system gets activated using transistor as a switch.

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
|2 | 14 | The loader lifting mechanism and the rotation by castor wheels make it seem quite amusing.|
|3 | 0  | The pick and place mechanism and the shutter mechanism of opening of mouth make up as much of entertainment as datum.|
|4 | 7 | The hexa walking mechanism of the bot is quite attractive.|

### Portable:

|Design no: | Score: | Justification: |
|-----------|--------|----------------|
|2 | 10 | The body of the bot is compact making it easily portable.|
|3 | -5 | The shutter mechanism makes it difficult to move the bot because of the sensitive components on the top.|
|4 | 5 | Easy to move due to symmetrical body design.|

### User friendly:

|Design no: | Score: | Justification: |
|-----------|--------|----------------|
|2 | 8 | The main switch and keypad make it more user friendly when compared to other mechanical options.|
|3 | 8 | Even this design involves the keypad hence more user friendly.|
|4 | 0 | This design has only one switch similar to design 1, hence limiting the number of functionalities to 1.|

### Mobility:

|Design no: | Score: | Justification: |
|-----------|--------|----------------|
|2 | 12 | Easily available and controllable general wheels and castor wheels.|
|3 | 6 | Three wheel system, hence more controllable than caterpillar wheels.|
|4 | 0 | Hexa walking mechanism requires atleast more than 10 servo motors and is as mobile as caterpillar wheels.

## SELECTED DESIGN : DESIGN 2
![new doc 2019-02-17 10 16 14_5](https://user-images.githubusercontent.com/46929385/52933951-e454dd80-3309-11e9-8dd9-0abaa4e2ec68.jpg)


* The movement is through four wheels.
* Lifting is done by loader bucket using linkage mechanism.
* Mouth opens with help of a linkage and hinge.
* Container used for storing is cylinder.
* IR and ultrasonic sensors are used for detection.
* The system gets activated or gets command from keypad.

# CLUSTERING OF SUB SYSTEMS : 
![screenshot 73](https://user-images.githubusercontent.com/46928249/52898459-50e5b480-3204-11e9-98a6-6b99dbd45b8b.png)


# SUBSYSTEMS LIST :

### 1) Power supply unit
### 2) Receiving and Detecting unit
### 3) Storage unit 
### 4) Locomotary unit

# FUNCTIONAL TREE V/S COMPONENT HIERARCHY

| Functions | Components |
|-----------|------------|
| User input signal | Keypad |
| Detection of Objects | IR sensors |
| Detection of User | Ultrasonic sensor|
|Lifting the object| Loader bucket using linkage and servo motors |
|Opening the mouth | Using linkage and hinge mechanism through servo |
|Storage | Cylinder |
|Movement | Two general wheels + 2 castor wheels |
|Rotation | Two general wheels + 2 castor wheels |

# INTERACTIONS BETWEEN THE SUBSYSTEMS : 

### 1) POWER SUPPLY UNIT     
(Subsystem 1)
      
|           |RECEIVING AND DETECTING UNIT|LOCOMOTARY UNIT |STORAGE UNIT   |
|-----------|----------------|----------------------------|---------------|
|Energy Interaction |  1  |  1  |  1  |
|Data Interaction   | 0  |  0  |  0  |
|material Interaction |  0  |  0  |  0  |
|Spatial Interaction  |  0  |  0  |  0  | 

## JUSTIFICATION

POWER SUPPLY UNIT to RECEIVING AND DETECTING UNIT (ENERGY) : There is flow of energy from power supply unit to the Receiving and detecting unit.

POWER SUPPLY UNIT to STORAGE UNIT (ENERGY) : Power supply unit supplies energy to storage unit to perform storage functions.

POWER SUPPLY  UNIT TO LOCOMOTORY UNIT (ENERGY) : power supply unit supplies energy to locomotory unit to perform locomotory actions.



### 2) RECEIVING AND DETECTING UNIT
(Subsystem 2)

|            |POWER SUPPLY UNIT | STORAGE UNIT  | LOCOMOTARY UNIT |
|------------|----------------|-----------------------------|---------------|
|Energy Interaction |  1  |  0  |  0  |
|Data Interaction   |  0  |  1  |  1  |
|Material Interaction|  0  |  0  |  0  |
|Spatial Interaction |  0  |  1  |  1  |

## JUSTIFICATION 

RECEIVING AND DETECTING UNIT to POWER SUPPLY UNIT ( ENERGY ) : Receiving and detecting unit receives energy from the power supply unit to perform it’s functions.

RECEIVING AND DETECTING UNIT to STORAGE UNIT ( DATA) : Receiving command from the user is nothing but data which flows from receiving and detecting unit to storage unit to perform storage functions. 

RECEIVING AND DETECTING UNIT to STORAGE UNIT ( SPATIAL ) : A part of receiving & detecting unit (sensor to detect the paper ball ) is connected to the storage unit.

RECEIVING AND DETECTING UNIT to LOCOMOTORY UNIT( DATA) : There is flow of data from receiving & detecting unit to the locomotory unit. 

RECEIVING AND DETECTING UNIT to LOCOMOTORY UNIT( SPATIAL ) :  A part of the receiving & detecting unit (sensor for detection to follow) is connected to the locomotory unit.


### 3) STORAGE UNIT 
(Subsystem 3)

|                |POWER SUPPLY UNIT|RECEIVING AND DETECTING UNIT| LOCOMOTARY UNIT|
|----------------|----------------|---------------|-------------|
|Energy Interaction  |  1  |  0  |  0  |
|Data Interaction  |  0  |  1  |  1  |
|Material Interaction |  0  |  0  |  0  |
|Spatial Interaction  |  0  |  1  |  0  |

## JUSTIFICATION 

STORAGE UNIT  to POWER SUPPLY UNIT ( ENERGY ) : Storage unit receives energy from the power supply unit to perform storage functions.

STORAGE UNIT to RECEIVING AND DETECTING UNIT ( DATA  ) : Storage unit receives data from the receiving & detecting unit.

STORAGE UNIT to RECEIVING AND DETECTING UNIT ( SPATIAL ) : A part of receiving & detecting unit (sensor to detect the paper ball ) is connected to the storage unit.

STORAGE UNIT to LOCOMOTORY UNIT ( DATA  ) : There is flow of data from storage unit to locomotory unit when the storage is full. 


### 4)LOCOMOTARY UNIT
(Subsystem 4)

|                |POWER SUPPLY UNIT|RECEIVING AND DETECTING UNIT| STORAGE UNIT |
|----------------|----------------|---------------|----------------------------|
|Energy Interaction|  1  |  0  |  0  |
|Data Interaction|  0  |  1  |  1  |
|Material Interaction|  0  |  0  |  0  |
|Spatial Interaction|  0  |  1  |  0  |  

## JUSTIFICATION 

LOCOMOTORY  UNIT to POWER SUPPLY UNIT ( ENERGY ) : Locomotory unit receives energy from the power supply unit to perform locomotory functions.

LOCOMOTORY  UNIT to RECEIVING AND DETECTING UNIT ( DATA ) : locomotory unit receives data from the receiving & detecting unit.

LOCOMOTORY  UNIT to RECEIVING AND DETECTING UNIT ( SPATIAL ) : a part of the receiving & detecting unit (sensor for detection to follow) is connected to the locomotory unit.

LOCOMOTORY  UNIT to STORAGE UNIT ( DATA  ) : There is flow of data from storage unit to locomotory unit when the storage is full. 
        

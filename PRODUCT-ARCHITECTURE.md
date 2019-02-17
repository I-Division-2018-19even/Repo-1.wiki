# CLUSTERING OF SUB SYSTEMS : 
![screenshot 73](https://user-images.githubusercontent.com/46928249/52898459-50e5b480-3204-11e9-98a6-6b99dbd45b8b.png)


# SUBSYSTEMS LIST :

### 1) Controlling unit
### 2) Receiving and Detecting unit
### 3) Storage unit 
### 4) Locomotary unit

# INTERACTIONS BETWEEN THE SUBSYSTEMS : 

### 1) CONTROLLING UNIT     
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

|            |CONTROLLING UNIT | STORAGE UNIT  | LOCOMOTARY UNIT |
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

|                |CONTROLLING UNIT|RECEIVING AND DETECTING UNIT| LOCOMOTARY UNIT|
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

|                |CONTROLLING UNIT|RECEIVING AND DETECTING UNIT| STORAGE UNIT |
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
        

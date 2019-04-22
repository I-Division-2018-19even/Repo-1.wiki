# BUILDING PHASE:
## FABRICATION PLAN:-
| Parts of the sprint | Fabrication |
|---------------------|-------------|
|1.Body|PVC pipe,diameter - 6 inches,height - 6 inches|
|2.Head|PVC pipe,diameter - 6 inches,height - 2 inches|
|3.Linkages| Acrylic sheet|
|4.Loader bucket|Plastic| 
|5.Head cover | Foam sheet |

## 3D MODELLING:-
### HEAD PART:
![Screenshot (77)](https://user-images.githubusercontent.com/46914385/56486151-5dcca000-64f4-11e9-9159-67dbf3f03c52.png)

### BODY PART:
![Screenshot (78)](https://user-images.githubusercontent.com/46914385/56486173-6de47f80-64f4-11e9-988a-c1dd1e57f3bc.png)

### LINKAGES+CONTAINER:
![Screenshot (79)](https://user-images.githubusercontent.com/46914385/56486183-750b8d80-64f4-11e9-9b2f-1f9e14500390.png)

## CODE:
#include <Servo.h>

#include "NewPing.h"

Servo myservo; 

#define TRIGGER_PIN  10

#define ECHO_PIN     9

#define MAX_DISTANCE 400

NewPing sonar(TRIGGER_PIN, ECHO_PIN, MAX_DISTANCE);

float distance;

int pos = 0;  
 
void setup()
 {

  myservo.attach(3);  

  Serial.begin(9600);

}

void loop() 
{

  distance = sonar.ping_cm();

  Serial.println(distance);

  if(distance<=6 && distance>=3)

  { 

       for (pos = 0; pos <= 80; pos += 1)

    {  
  
        myservo.write(pos); 
            
        delay(60); 
                   
    }

     delay(500);

  for (pos = 80; pos >= 0; pos -= 1)
     
    {

      myservo.write(pos);  
            
      delay(60);  
                  
    }

  }
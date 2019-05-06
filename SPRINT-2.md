# BUILDING PHASE
## SUB SYSTEM-RECEIVING,DETECTING AND STORAGE UNIT
### FABRICATION PLAN:

|Parts of the sprint | fabrication|
|--------------------|------------|
|1. Chassis | metal|
|2. Wheels | 4 wheels (2 general wheels+2 dummy wheels) |
|3. 2 DC motors | 200 rpm each|
|4. Nuts and bolts | 4 mm |
|5. Ultrasonic sensor| -|
|6. Bluetooth module| - |
## INTERACTION ASPECT DETAILS:

### Energy interaction :
* The 2 channel relays are powered using 12V supply through adaptor.
* The bluetooth module is powered through the converted 5V supply.

### Data interaction :
* Ultrasonic sensor detects the user and sends signal to the Arduino board.
* Arduino sends the signal accordingly as the input is given through the APP interfaced by the bluetooth module.

### Spatial interaction :
* The DC motors move according to the input given.

### PROGRAM :

#define RIN1 30

#define RIN2 31

#define LIN1 46

#define LIN2 47


#include "NewPing.h"

#define TRIGGER_PIN2  13

#define ECHO_PIN2     12

#define MAX_DISTANCE 400
 
NewPing sonar2(TRIGGER_PIN2, ECHO_PIN2, MAX_DISTANCE);

float distance2;

int pos = 0; 

void setup() {
  Serial.begin(9600);

  pinMode(RIN1,OUTPUT);

  pinMode(RIN2,OUTPUT);

  pinMode(LIN1,OUTPUT);

  pinMode(LIN2,OUTPUT);
}

void loop() {

   int x;

   digitalWrite(RIN1,LOW);

   digitalWrite(RIN2,LOW);

   digitalWrite(LIN1,LOW);

   digitalWrite(LIN2,LOW);

   x=Serial.read(); 
 
   if(x=='1')
   {
         while(1)
   {
     distance2= sonar2.ping_cm();

     Serial.println(distance2);

     while(distance2<=150&&distance2>=3&&x!='2')
     {
      digitalWrite(RIN1,HIGH);

      digitalWrite(RIN2,LOW);

      digitalWrite(LIN1,HIGH);

      digitalWrite(LIN2,LOW);

      distance2= sonar2.ping_cm();

      Serial.println(distance2);

      x=Serial.read();
     }

     if(distance2>=150||distance2<=3&&x!='2')
     {
      digitalWrite(RIN1,LOW);

      digitalWrite(RIN2,LOW);

      digitalWrite(LIN1,LOW);

      digitalWrite(LIN2,LOW);

      delay(300);

      x=Serial.read(); 
     } 

     if(x=='2')

     {
      digitalWrite(RIN1,LOW);

      digitalWrite(RIN2,LOW);

      digitalWrite(LIN1,LOW);

      digitalWrite(LIN2,LOW);

      break;        
     }
   }
   }
   if(x=='3')
   {
      while(1)

      {
        digitalWrite(RIN1,HIGH);

        digitalWrite(RIN2,LOW);

        digitalWrite(LIN1,LOW);

        digitalWrite(LIN2,HIGH);

        x=Serial.read();

        if(x=='4')
        {
        digitalWrite(RIN1,LOW);

        digitalWrite(RIN2,LOW);

        digitalWrite(LIN1,LOW);

        digitalWrite(LIN2,LOW);

        break;
        }
      }
   }
   
}


### IMAGE OF SUBSYSTEM:
![subsystemryry](https://user-images.githubusercontent.com/46914385/57206452-68eafa00-6fe3-11e9-8b01-39709ca232de.jpeg)


## TESTING PHASE:
### FUNCTIONALITY TEST :
|Function | Planned inputs for the function | Test procedure for checking the functions | Expected output for the function | Actual output after testing | Pass/Fail |
|---------|---------------------------------|-------------------------------------------|--------------------------------|-----------------------------|------------|
| 1 | Rotation of the wheels with respect to the input given from the app | Input through app and checking functionality | Ultrasonic sensor calculates distance and the wheels move with respect to the input| The wheels rotate according to the input given through the app | Pass | 

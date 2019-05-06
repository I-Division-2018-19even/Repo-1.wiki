# BUILDING PHASE

## SUB SYSTEM: Receiving , Detecting & Storage unit

## FABRICATION PLAN:-
| Parts of the sprint | Fabrication |
|---------------------|-------------|
|1.Body|PVC pipe,diameter - 6 inches,height - 6 inches|
|2.Head|PVC pipe,diameter - 6 inches,height - 2 inches|
|3.Linkages| Acrylic sheet|
|4.Loader bucket|Plastic| 
|5.Head cover | Foam sheet |

## INTERACTION ASPECT DETAILS:

### Energy interaction : 
* The metal gear servo motor is powered through converted 5V supply using 12V to 5V converter with the help of 7805 IC.
* The ultrasonic sensor is also powered through the converted 5V supply, thus energy interaction exists between servo and ultrasonic sensor.

### Data interaction : 
* Both ultrasonic sensor and servo have been coded through Arduino.
* On detecting the paper ball, the signal is sent from the ultrasonic sensor to the servo.

### Spatial interaction :
* The linkage moves as the servo rotates.

## PROGRAM:
![myservo](https://user-images.githubusercontent.com/46914385/56488482-1b0ec600-64fc-11e9-9632-e49bb10dc826.jpeg)

## IMAGE OF SUBSYSTEM:
![subsystem1](https://user-images.githubusercontent.com/46914385/57206447-638daf80-6fe3-11e9-8776-671184f7eeea.jpeg)


# TESTING PHASE:

## Functionality test report

|Function | Planned inputs for the function | Test procedure for checking function | Expected output for the function | Actual output after testing |Pass/Fail |
|---------|---------------------------------|---------------------------------------|---------------------------------|-------------------------------|-----------|
| 1 | Ascending and descending movement of the loader | Placing the paper balls and checking the expected simulation of the linkage | Ultrasonic sensor must detect the paper balls and the linkage must get simulated | Paper balls sensed and linkage simulated accordingly | Pass |

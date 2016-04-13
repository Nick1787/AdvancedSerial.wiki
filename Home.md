An arduino library supporting advanced serial operator
* Transmission of binary data over serial port supporting all data types.
* Bi-directional communication [API](https://github.com/Nick1787/AdvancedSerial/wiki/API).
* Client written in C# for interfacing with arduino.
   * Real-time plotting of signals.
   * Basic serial terminal similar to arduino ide.

## Dependencies:
* [LinkedList.h](https://github.com/ivanseidel/LinkedList) - Linked list library.


# Basic Use
The library is built to be an extension of the basical serial port functionality.  Rather than extending the serial port library, AdvancedSerial accepts a pointer the serial port being used in its constructor. 

```c++
#include "AdvancedSerial.h"

//Instantiate a new advanced serial object
AdvancedSerial AdvSerial(&Serial);

//signals
float sine_value = 0;
float cosine_value = 0;

void setup(){
    //Initialize Serial port
    Serial.begin(9600);

    //Add signals to Advanced Serial which will be transmitted
    AdvSerial.addSignal("sine",&sine_value);
    AdvSerial.addSignal("cosine",&cosine_value);
}
```

All the normal features part of the default serial library are then supported via the arduino `Serial` object.  Enhanced features are available via the `AdvancedSerial` object.


```c++

unsigned long lastupdate = 0;

void loop(){
  //Update the calculated cosine and sine values;
  sine_value = 2.0 * sin( 0.5*3.1415*((double)(millis()))/1000);
  cosine_value = cos( 0.25*3.1415*((double)(millis()))/1000);

  //Print an ascii string once per second.
  if((millis() - lastupdate) > 1000){
      lastupdate = millis();
      Serial.print("Test current ms:");
      Serial.println(lastupdate);
  }

  //Execute the advanced serial code
  AdvSerial.exec();
}
```
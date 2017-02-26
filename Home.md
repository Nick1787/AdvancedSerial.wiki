AdvancedSerial is a serial interface for arduino which supports the transmission of data and text to the client simultaneously.  This allows for diagnostic and debugging messages as well as data plotting and logging simultaneously.

![Overview](https://github.com/Nick1787/AdvancedSerial/raw/master/screenshots/Slider_AdvancedSerial.png)

AdvancedSerial consists of two parts:
  1. AdvancedSerial.h - A c++ library which extends the Arduino serial object for added functionality.
  2. AdvancedSerial Client - A desktop application serial terminal for receiving and plotting data.

### Dependencies:
   _None_

# AdvancedSerial.h

## Instantiation

To instantiate a new AdvancedSerial object, include the AdvancedSerial library with a specified:
* Serial object
* Maximum number of transmitted slots

```c++
#include "AdvancedSerial.h"
//Instantiate a new advanced serial object with 500 transmit slots
AdvancedSerial AdvSerial(&Serial, 500);

void setup(){
    //Initialize Serial port at baud 9600
    Serial.begin(9600);
}
```

The Serial object is the standard object which is part of the Arduino library.  This is passed by referenced to the AdvancedSerial constructor.

The maximum number of transmitted slots tells AdvancedSerial how many slots to reserve to transmit signal data. Each time a user adds a new signal (see Transmitting Data below) a slot is consumed.  Once all slots are consumed, subsequent add signal requests are ignored.

## Transmitting Text
Advanced serial is built on-top of the existing Arduino SERIAL library.  Transmitting textual data is done using the standard serial commands.

```c++
//Print a textual message once per second.
if((millis() - lastupdate) > 1000){
    lastupdate = millis();
    Serial.print("Advanced Serial Test.  Current MS:");
    Serial.println(lastupdate);
}
```

## Transmitting Data
The main feature of AdvancedSerial is the ability to transmit, plot, and record data from the Arduino. The following is the example for for adding signals and transmitting data

```c+++
#include<AdvancedSerial.h>

//Instantiate a new Object with two transmit slots
AdvancedSerial AdvSerial(&Serial,2);   

//Some global variables
unsigned int time;
float sinValue;
float cosValue;

//Add globals to the transmit queue.  The 3rd add signal command is ingored since there are only two slots
AdvSerial.addSignal("time",&time);
AdvSerial.addSignal("sine",&sinValue);
AdvSerial.addSignal("cosine",&cosValue);   //Ignored, not enough slots.

void setup(){
    //Initialize the Serial Object
    Serial.begin(9600);
}

void exec(){
    time = millis(); 
    sinValue = sin(2 * 3.1415 * 2 * (time/1000));
    cosValue = cos(2 * 3.1415 * 4 * (time/1000));

    //Transmit the Data
    AdvSerial.exec();
}
```

Adding signals to the transmit queue is accomplished by the ```AdvancedSerial.addSignal()```  method.  Add signal accepts two arguments:

 * ```[NameString]``` is what to name the signal,
 * ```[SignalReference]```  is a variable passed by reference.

_Note: When instantiating AdvancedSerial, a maximum number of transmit slots is defined.  Once all transmit slots have been consumed, subsequent ```addSignal()``` calls are ignored._

The transmit queue is sent when the ```AdvancedSerial.exec()``` method is called.  AdvancedSerial transmits the values of all slots when this method is called.  Therefore, the rate at which data is transmitted is the rate at which ```exec()``` is called.

###Supported Data Types###

All basic data types are supported for data transmission and plotting including: byte, short, bool, float, double, int, uint, long, unsigned long.
https://github.com/Nick1787/AdvancedSerial/wiki/_new
# AdvancedSerial Client

The AdvancedSerial client is a desktop client for interfacing with arduino over the standard arduino USB connection. 

Features:
* Connecting to arduino specified by COM/BAUD
* Transmitting to arduino with specified end-of-line (EOL) characters
* Auto-scrolling
* Data plotting
* Data recording and saving to CSV
* Ability to reset the Arduino without disconnecting/reconnecting serial connection.

_Note: AdvancedSerialClient does not auto-reset the arduino when a connection is initialized.  This is intentional and a deviation from the standard arduino IDE functionality. A button is provided to reset the arduino on-demand._
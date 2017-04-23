AdvancedSerial is a serial interface for arduino which supports the transmission of data and text to the client simultaneously.  This allows for diagnostic and debugging messages as well as data plotting and logging simultaneously.

![Overview](https://github.com/Nick1787/AdvancedSerial/raw/master/screenshots/Slider_AdvancedSerial.png)

AdvancedSerial consists of two parts:
  1. AdvancedSerial.h - A c++ library which extends the Arduino serial object for added functionality.
  2. AdvancedSerial Client - A desktop application serial terminal for receiving and plotting data.

### Dependencies:
   _None_

# AdvancedSerial.h

## Instantiation

To instantiate a new AdvancedSerial object, include the AdvancedSerial library and create a new object with a specified:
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

```c++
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

## Saving Memory using PROGMEM

Advanced serial arduino library supports strings which are stored in PROGMEM.  This can drastically reduce RAM usage by storing strings in FLASH (PROGMEM) rather than RAM.  This is accomplishing using the standard arduino F() macro.

Full examples can be found in the EXAMPLES folder.  Comparing the ```AdvancedSerial_BasicExample``` and ```AdvancedSerial_BasicExample_PROGMEM```, the free RAM increased from **4104 bytes** to **4138 bytes** using PROGMEM.  The additional 34 bytes may not sound like much, but as the transfer queue grows, this can be a significant amount of memory savings.

###Adding signals with names stored in RAM###
The following stores the signal names in RAM

```c++
    //Add Signals - Using RAM to store the signal names
    AdvSerial.addSignal("timsec",&timsec);
    AdvSerial.addSignal("sine",&sine_value);
    AdvSerial.addSignal("sine25",&sine_value_25);
    AdvSerial.addSignal("sine45",&sine_value_45);
    AdvSerial.addSignal("cosine",&cosine_value);
    AdvSerial.addSignal("square",&square_value);
```

###Adding signals with names stored in RAM###
The following stores the signal names in PROGMEM utilizing the arduino F() macro.

```c++
    //Add Signals - Using Flash Memory (PROGMEM) to store the signal names
    AdvSerial.addSignal(F("timsec"),&timsec);
    AdvSerial.addSignal(F("sine"),&sine_value);
    AdvSerial.addSignal(F("sine25"),&sine_value_25);
    AdvSerial.addSignal(F("sine45"),&sine_value_45);
    AdvSerial.addSignal(F("cosine"),&cosine_value);
    AdvSerial.addSignal(F("square"),&square_value);
```

# AdvancedSerial Client

The AdvancedSerial client is a desktop client for interfacing with arduino over the standard arduino USB connection. 

![](https://github.com/Nick1787/AdvancedSerial/raw/master/screenshots/AdvancedSerial_MainWindow.png)

Features:
* Connecting to arduino specified by COM/BAUD
* Transmitting to arduino with specified end-of-line (EOL) characters
* Auto-scrolling
* Data plotting
* Data recording and saving to CSV
* Ability to reset the Arduino without disconnecting/reconnecting serial connection.

## Connecting ##

To connect to arduino, launch the client and select the appropriate COM port and BAUD rate and push "Connect".

_Note: AdvancedSerialClient does not auto-reset the arduino when a connection is initialized.  This is intentional and a deviation from the standard arduino IDE functionality. A button is provided to reset the arduino on-demand._

## DataPlotter ##

![](https://github.com/Nick1787/AdvancedSerial/raw/master/screenshots/AdvancedSerial_Plotter.png)

The Data plotter allows for real-time plotting of arduino program data on a desktop computer.  The plotter has the following features:

* Real-time plotting of arduino program data vs. time.
* Auto-scaling y-axis
* Scalable X-axis to different time intervals.
* Multiple Instances
* Over-plotting of multiple parameters
* Pausing plotting
* Displays mouse axis-coordinates on click

After connecting to arduino, the data plotter can be launched from the "Tools" menu.  Each plotter instance is launched in a new window.  

Signals are selected to be plotted by the list on the right hand side of the window.  As many signals as desired can be selected to over-plot data. The AdvancedSerial database has two test signals which can used to test plot and debugging.  They are "TEST_sin" and "TEST_cos". 

## Data Recorder ##

![](https://github.com/Nick1787/AdvancedSerial/raw/master/screenshots/AdvancedSerial_DataRecorder.png)

The data recorder allows for saving of real-time data to a CSV file for post-processing.  The Data Recorder is accessed from the Tools menu.  

The sample frequency in SamplesPerSecond can be varied to desired sample resolution.  Data cannot be sampled FASTER than the arduino is outputting data.  That is, the frequency which ```AdvancedSerial.exec()``` is called from the main program.  To achieve a constant sample rate, data is linearly interpolated between points.   

After launching a recorder session, the user selects the desired sample frequency (defualt 20 hz), and the pushes record.  The recorder runs until the user pushes ```Stop and Save```.  

All signals in the database, including "time" and the test signals are saved to the resulting CSV file. 

Below is an example of an outputted data file loaded and plotted in Excel. 
![](https://github.com/Nick1787/AdvancedSerial/raw/master/screenshots/AdvancedSerial_RecorderAndOutput.png)
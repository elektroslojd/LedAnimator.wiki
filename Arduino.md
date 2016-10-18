There are two different sketches located in the `arduino` folder. `LedAnimatorSDCard` is used for playing an animation file from a SD-card. `LedAnimatorFromSerial` is used for receiving serial data from the Procssing program. Both sketches relies on [FastLED](http://fastled.io/) for controlling the leds. `LedAnimatorSDCard` also makes use of the built-in [SD](https://www.arduino.cc/en/Reference/SD) library.


## Installing the libraries
* Download [FastLED](http://fastled.io/) and install. For more info see https://www.arduino.cc/en/Guide/Libraries
* SD is built-in to Arduino Software, no need to download anything.

## Setting up the leds
First make sure the leds are set up properly be running one of the examples provided with FastLED, `FirstLight` is a good starting point. 

## Running LedAnimatorFromSerial sketch
Set the variables to match your specific setup and upload the file. It will be waiting for incoming serial data from the Processing program.


## Running LedAnimatorSDCard sketch
Make sure you can read from the SD-card. 
Set the variables to match your specific setup and upload the file.


After downloading or cloning the repository the processing files can be found inside `processing/LedAnimator`. 

## Getting started
To get started you need to make sure you have all the right software installed first.

* Download [Processing 3](https://processing.org/download/)
* Install the following Processing libraries
	* [Video](https://processing.org/reference/libraries/video/index.html)
	* [controlP5](http://www.sojamo.de/libraries/controlP5/)
	
Both of these libraries can be installed from within Processing. Select the menu item _Sketch_ → _Import Library..._ → _Add Library..._ This will open the **Contribution Manager**, where you can browse for all the libraries you want to install.


## Running the program
There are 3 different tabs at the top left corner of the program.

* __Convert__, convert an image source to an animation file.
* __Playback__, play back an animation file already created.
* __Calibrate__, setup the communication with an Arduino


### Convert
1. Select an svg-file, for help with creating this file, see https://github.com/elektroslojd/LedAnimator/wiki/Inkscape#creating-the-file
2. Select an image source material
3. Press the __Make Animation__ button 
4. Press the __Stop Animation__ button, a .dat-file will be created in the Processing sketch folder

#### Testing svg-file
To make sure the svg-file is working correctly, tick the __Show Bounding Box__ checkbox. A red outline should appear indicating the bounding box for each object. If the object is rectangular in shape, the red outline should line up with the outline of the object, otherwise it should draw a box around the object.

![Testing svg file](https://github.com/elektroslojd/LedAnimator/blob/master/documentation/ledanimator1.png)

If no red outline is visible, make sure __Rect__ is selected. If that does not fix it, see https://github.com/elektroslojd/LedAnimator/wiki/Inkscape#troubleshooting for more help.


### Playback
1. Select an svg-file, for help with creating this file, see https://github.com/elektroslojd/LedAnimator/wiki/Inkscape#creating-the-file
2. Select a .dat-file created during the __Convert__ step
3. Use the video control buttons to start, stop and rewind the animation 


### Calibrate
The program can send the current color of each led object through serial data to the Arduino, this enables live preview and testing on the actual leds. First make sure the right sketch is loaded on the Arduino and correctly setup. https://github.com/elektroslojd/LedAnimator/wiki/Arduino#running-ledanimatorfromserial-sketch

1. Select the port the Arduino is connected to
2. Check the __Send to Serial Port__ checkbox




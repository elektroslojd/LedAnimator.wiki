To help with the creation of the svg-file to be used in the Processing program there is an extension for Inkscape. 

## Installing the Inkscape extension
Place the two files in the `inkscape` folder in the correct location. See https://inkscape.org/en/download/addons/ for more information.

After a restart of the application the extension should be available at __Extensions__ → __Elektroslöjd__ → __Set object id's__

## Creating the file
Draw a rectangle or some other shape representing all your leds. Select each object in order and use the extension to:

* move them to a layer with id:`leds`
* set the id of each object to `led1`, `led2`, `led3`...


![Using extension to set id's](https://github.com/elektroslojd/LedAnimator/blob/master/documentation/inkscape1.png)

Save the file as .svg file and try to [load it in the Processing program](https://github.com/elektroslojd/LedAnimator/wiki/Processing#testing-svg-file).


### Troubleshooting
* Make sure that in the __Document Properties__:
  - __Display Units__ is set to `px`(pixels)
  - Under __Custom Size__, __Units__ is set to `px`
  - Under __Scale__, __Scale__ is set to `1` 

* Remove any transformations on both the `leds` layer and each `led` object. Check the __XML Editor__. 

* Check that the objects are in a layer with __ID__ `leds`. If the extension is not used to prepare the file, the id needs to be set with the __XML Editor__. The renaming of a layer in the __Layers__ panel only sets the label, not the id. 

* Check that each led object has it's __ID__ set correctly. Select the object and look at the __Object Properties__ or with the __XML Editor__.
 


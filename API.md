Using the [API](http://en.wikipedia.org/wiki/Application_programming_interface) is extremely easy. Create a GUI using the normal editor but you only need to follow the "Design" and "Attributes" part (see [Editor](https://github.com/Encreedem/Graffiti/wiki/Editor)) because the "Coding" part will be done in your own program.

First you have to load the API by writing 'os.loadAPI("GraffitiAPI")'.  

After that you can set the values for all sliders and variables using these two functions:
* setVariableValue("varID", "variable-value")
* setSliderValue("sliderID", "sliderValue")

And here comes the important function:  
getInput() will automatically initialize everything and lets the user interact with the windows that you've created before. If he clicks the quit-button then the function will return "quit". If he clicks a button with funcType "function" then the param-attribute of the clicked button will be returned.

After getting the pressed button you can get the values of all other objects simply using the API itself. (e.g. "GraffitiAPI.selectedItems["testList"])  
See [Coding](https://github.com/Encreedem/Graffiti/wiki/Editor#coding) for more info about the different variables.
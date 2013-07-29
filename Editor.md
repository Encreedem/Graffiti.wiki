The editor allows you to easily create, adapt and delete windows and its objects. To create a functional GUI you have to follow those three steps:  
1. Design  
2. Attributes  
3. Coding  

### **Start the program**
Start it using the parameter "edit". If the name of your program is "Graffiti" then you should enter "Graffiti edit".
  
### **Design**  
  This is probably the easiest part. Add objects to your main-screen, make a new one, add objects to the new one and so on.
  First you need to select the "Design"-mode (just touch the text). It should now be orange and you can touch the "edit screens"-button.
  Now you will see a list of all your windows as well as the Buttons "New", "Edit" and "Delete". I guess each function is self-explanatory.
  The mainScreen-window will be shown as soon as you start the program normally, therefore i would recommend you to select it and press the "edit"-button (if you haven't changed it yet).  
  
To **create** an object you have to right-click the position where you want it to be. A list should pop up showing you all available objects. Click the object that you want to add and it should appear on your screen. You can repeat this as long as there is still space on your screen. Simple, right?  
  
**Delete**: Go to the options window (click the button in the bottom right corner) and select "Delete". Go back to your last window and click every object that you want to remove. Be careful when doing so because the only way of reverting the changes is terminating the program so that it doesn't save your changes.  
  
**Editing** your objects is almost as easy as creating or deleting them. When you touch one in "Design" mode then you will see one or two pixels with another color (depends on the object). The one on the left is for moving your object. The one on the right is for scaling (works only with buttons and sliders). Simply click one of them (it should turn white) and press the pixel for the new position/scale.

1.3 feature: horizontalAlignment and verticalAlignment
  Each attribute can either be left/top, right/bottom or stretch. Press the green/red pixel at the end of the gray lines of an object to change one of the attributes.
  Left and top won't change the design when the screen size changes. Right and bottom will move the objects and "stretch" will change position and scale of the object.
  Example for the horizontalAlignment attribute: Left pixel red and right pixel green: horizontalAlignment is "right". Both are green: "stretch". Otherwise it's "left".
  
### **Attributes**
  Each object that you've added to the window has certain attributes. The button has the default-attributes "objType"", "x" and "y" as well as some special ones: "width", "height", "text", "funcType" and "param". To edit an attribute which can't be changed in the "Design"-mode, you have to press the "options"-button, select "Attributes" and press the "last screen" button.
  If you want to change an attribute all you have to do is click it. Depending of the attribute it will either automatically change to another value (e.g. "direction"-attribute of the slider from "right" to "up") or a yellow pixel will appear. When this is the case then you have to go to the computer and enter a value for the attribute.
1.4 note: If you use a terminal then you can enter the value directly.
  
  Example:
  If the attribute is "isMultiselect" (a list-attribute) then you can touch it and it will switch between true and false.
 If the attribute is "param" (a button-attribute) then you have to enter the name of your function or screen (depending on the "funcType"-attribute)
  Note: The "elements" attribute of the list seems to be messed up. I recommend you to create the list in the actual code before you assign it in the editor.
  
### ***Coding***
If you've done everything right in the previous 2 steps then this shouldn't be hard for you.
 Basically you can do these 4 things:
* Add values for your variables.
* Add values for your sliders.
* Create arrays for your lists.
* Create functions for your buttons.
  
**Variables and Sliders:**  
When the window finishes loading then two functions get called: "getVariableValue(varID)" and "getSliderValue(sliderID)".  
You can return a certain value depending on the object ID. This value will then get displayed on the screen. Note that the variable-value can be anything while the slider-value has to be a value between 0 (empty) and 100 (full).  

**Buttons and Lists**  
Creating the function for a button is almost as easy as creating a normal one. Instead of "function myFunction() CODE end" you have to write "function userFunctions.myFunction() CODE end"  
It's almost similar with the list. Instead of "myList = { }" you have to write "userLists.myList = { string1, string2 }".  
**I'm having serious issues with showing code in the wiki. If you want to see examples then you can take a look here:** https://github.com/Encreedem/Graffiti/tree/master/AddOns

To use the AddOn, all you have to do is place it in the same directory as the program. You can start the editor and the AddOn-objects get displayed in the object-list.

##How to make an AddOn
###1) Define your objects
If you looked at the example then you should have seen the object-definition right at the beginning of the file. Basically you can put it where ever you want but I still recommend putting it at the top of your file.  
Add an object by writing \<object\>. On the next lines you should add the parameters objectID and objectType 
(everything needs to be on a separate line!).
  
Depending on the object type you will need some extra attributes:  
Button:
* defaultWidth (optional, default: 15)
* defaultHeight (optional, default: 3)
* text

Variable:
* none

Input:
* message
* isPassword

List:
* elements (separate each element with a ";". The example "Hi;there!;How are you?;I'm fine." should be valid.)
* isMultiselect

Custom:
* canScale
* canClick
* defaultWidth (only if canScale or canClick is set to true)
* defaultHeight (only if canScale or canClick is set to true)

###2) Handle events
Before I start, you need to know that there is a useful table called systemInfo which the AddOn will always get when it gets called.  
The systemInfo contains the following fields by default (some of them can be empty depending on the reason why the AddOn gets called):
* x: The x-coordinate of the object.
* y: The y-coordinate of the object.
* width: The width of the object (Empty if neither clickable nor scaleable).
* height: The height of the object (Empty if neither clickable nor scaleable).
* maxX: The horizontal size of the monitor.
* maxY: The vertical size of the monitor.
* selectedItems: The selected elements of all lists (more information in the editor-tutorial).
* userInputs: The values of all input-objects.

The main program can send two different kinds of events: **Show** and **Click** along with the parameters "objectID" and the systemInfo.  
If you use my template then one of the two methods should be called automatically.  
**Show** will be called when you need to display a variable or a custom object. All neccessary informations (like x and y coords) will be in the systemInfo.  
**Click** will be called when a button or a custom object with enabled canClick-attribute gets clicked.

###3) Save your new AddOn
The file-name has to end with ".add"
Yep, that's it.
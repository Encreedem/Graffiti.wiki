This section covers the basics of GUI creation and the explanation of objects and their attributes. Most features and buttons are self-explanatory, therefore you can simply look up those that you didn't understand when you started Graffiti.  
If you already know everything about GUI creation and GUI/program interaction then you can skip to the [[API usage|Graffiti-API-Usage]].

# Content
* [The Window Manager](#the-window-manager)
	* [New window](#new-window)
	* [Rename window](#rename-window)
	* [Edit window](#edit-window)
	* [Delete window](#delete-window)
	* [Set parent](#set-parent)
	* [Startup Window](#startup-window)
* [The Window Editor](#the-window-editor)
	* [New object](#new-object)
	* [Moving and Scaling](#moving-and-scaling)
	* [Delete objects](#delete-objects)
	* [Default buttons](#default-buttons)
* [The Attribute Editor](#the-attribute-editor)

## The Window Manager
![The Graffiti Window Manager](http://i.imgur.com/K3MHO6X.png?1)

The Window Manager is, as the name implies, your main tool to create, edit and delete your windows.

### New window
To create a new Window, you have to specify a name first. You can find the "Input" field in the upper right corner, above the "New" and "Rename" buttons.
Enter a name for the new window, press enter and click the "New" button. Please note that you can't choose a name of a window that already exists.

### Rename window
This feature uses the same Input-object as the "New"-button. Just select a window, enter the new name and click the "Rename" button.  
**Note: This feature doesn't work with Graffiti v1.7! It will be fixed with version 1.8.**

### Edit window
You can switch to the [[window editor|GUI-Creation#The-Window-Editor]] by selecting an existing window and clicking the button "Edit".

### Delete window
Select the window that you want to delete and click the "Delete" button. (Why am I writing this?)

### Set Parent
You can switch to a windows' parent by clicking its "Back" button. To set the parent, you have to select a window, click the "Set Parent" button (it should turn green) and then select the window that should be the parent.

### Startup Window
This button is only important if you plan to use the [[preview mode|Getting-Started#running-the-editor]]. The startup window is simply the one that will be shown first when starting Graffiti without any parameters.

## The Window Editor
![The Window Editor](http://i.imgur.com/2SDCmL5.png?1)
You can use the Window Editor to create, edit and delete objects and change their attributes.

### New object
To add an object to the current window, simply click any free pixel and a list of available objects should appear (see image above). Add an object by clicking one of the list items.

### Moving and scaling
Select an object by clicking it. After that you should see at least one differently colored pixel: the "Move" pixel (default: magenta). Some objects can be scaled and have a "Scale" pixel (default: "pink"). You can manipulate an objects' location or size by clicking the corresponding pixel and then clicking the new location or by dragging it.

### Delete objects
Right click an object click "Delete" in the appearing list. If you edit a window via your monitor then double-click the same pixel to open said list.

### Default buttons
The default buttons are the small, (usually) red buttons in the corners of the window.
* Back    (upper left:  switches to the [parent window](#set-parent) on click)
* Quit    (upper right: saves everything and quits Graffiti)
* Options (lower left:  switches back to the window manager)
* Refresh (lower right: draws the current window again)
The "Back" and "Refresh" buttons can be toggled.

## The Attribute Editor
![The Attribute Editor](http://i.imgur.com/oMkX8le.png?1)  
The Attribute Editor can be accessed by right-clicking an object and clicking "Attributes".  
Attributes determine how an object looks, how it reacts upon getting input from the user and how it's accessed via a program.

### Change an attribute
... by clicking it. Depending on the attribute type it will either change to something else (e.g. toggle between true and false) or wait for you to write something and press ENTER (e.g. text of a button). Attribute changes won't affect anything but the object itself, so don't be afraid to try everything out as much as you want.

### Attribute types


### Common attributes

TODO: continue
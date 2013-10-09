Welcome to the pyVFX-boilerplate wiki!

## Requirements
The app requires either PySide or PyQt and was designed with Python 2.6 and PySide for Python 2.6.

## Running the app

First off, you need to decide whether to run the app using PySide or PyQt. It really doesn't matter as the app is developed to support them both. Depending on your pipeline/environment, you may choose one over the other. If you choose PySide with Nuke, you also need to make sure you can load the pysideuic module since pysideuic is not shipped with Nuke.

Search for the row that looks like this and edit the variable to say either "PySide" or "PyQt":
```
QtType = "PySide"	# Edit this to switch between PySide and PyQt
```


### Maya
In Maya, execute:
```
import sys
sys.append.path("/path/to/pyVFX-boilerplate/")
import boilerplate
boilerplate.runMaya()
```
#### Maya on Mac OS X
Please note that on Mac OS X, you may have to create a .py symlink to the .pyw file since it seems Maya does not want to import .pyw files on OS X. This can be done with the following command:
```
ln boilerplate.pyw boilerplate.py
```

### Nuke
In Nuke, execute:
```
import sys
sys.append.path("/path/to/site-packages") # Path to the pysideuic module. This can also be set under the "PySide or PyQt" section of the script.
sys.append.path("/path/to/pyVFX-boilerplate/")
import boilerplate
boilerplate.runNuke()
```



### Standalone
Just double click the .pyw file or run the command ```python boilerplate.pyw```


## Customization

### Maya: Free floating window or docked window?
By default a window will get launched in Maya. If you want to dock the window, go into the ```runMaya()``` function and set the ```dockedWindow``` variable to ```True```. You may want to look into the ```dockControl``` command and modify it to set a minimum width among other things.

### Nuke: Free floating window or panel?
By default a window will get launched in Nuke. If you want to make a panel instead, go into the ```runNuke()``` function and set the ```launchAsPanel``` variable to ```True```.

### Using the "darkorange" stylesheet
When running the script, it inherits the window style of Maya, Nuke or the platform’s window manager. If you wish to have your UI look more like Nuke when being run standalone, you can change the variable ```darkorange``` to ```True``` in the ```runStandalone()``` function. This will then use the ”darkorange” stylesheet, created by [Yasin Uludag](http://tech-artists.org/forum/showthread.php?2359-Release-Qt-dark-orange-stylesheet).

### Using your own .ui file
Just replace the path of the ```uiFile``` variable.

### Get rid of HelloWorld
Perform a "search and replace" for ```Hello World``` (the title of the window), ```helloWorld``` (the object name) and ```HelloWorld``` (the main class) and change those into something relevant. Rename the ```boilerplate.pyw``` file too.




## Further reading

### PySide or PyQt?
I’ve designed the pyVFX-boilerplate to support either PyQt or PySide, but you could easily modify the code to auto-detect which of the two is supported on the platform and/or application running the script.

To choose either PySide or PyQt, change the variable ```QtType``` to say either ```PySide``` or ```PyQt```. The script will then always attempt to load the one you have chosen.

If you would rather auto-detect which of the two is installed, you can replace the code under PySide or PyQt. As an example, you can perform a try/except on importing PySide. If that fails it imports PyQt.

If you wish to use e.g. PySide in Maya but use PyQt in Nuke, you can move the imports into each part of the try/except under Run mode (at the top of the script).

### Loading .ui files
Right out of the box, the boilerplate reads the mainWindow.ui file (created with Qt Designer) and loads it directly into the main class; ```HelloWorld```
It does this for both PyQt and PySide and makes it easy to build parts of your UI in Qt Designer and then access it and modify it using code during runtime.

#### Accessing UI elements by code
When the UI is created, a global object `gui` is also created. You can access the UI elements not only from within the `HelloWorld` class but also from outside of this class.

#### Example 1: Access UI elements from within the HelloWorld class
```
self.listWidget.addItem("Hello")
```

#### Example 2: Access UI elements from outside the HelloWorld class
```
self.listWidget.addItem("Hello")
```

### Why pysideuic?
If the script is being run with PySide, the standard QUiLoader is not used. Instead, I’m using pysideuic which makes it possible to load the UI as if the UI would have been loaded with PyQt, making for PySide/PyQt code compatibility. This also means that the UI gets loaded _directly_ into the ```HelloWorld``` class (and not into another object, as would have been the case if I had used QUiLoader). This way you can also access all UI elements the same way, regardless of having created them in Qt Designer or by code. To summarize, this approach guarantees better compatibility between PySide and PyQt code and prevents messy coding.

Many thanks and credits goes out to [Nathan Horne](http://nathanhorne.com/), who provided code to load .ui files into Maya using pysideuic which I have, although slightly modified, re-used in the boilerplate.

#### Nuke and pysideuic
Unfortunately, The Foundry is not shipping Nuke with pysideuic. This means the boilerplate will not be able to automatically load a .ui file if using PySide in Nuke. Therefore you will have to manually edit in the path which the boilerplate will use to find and load the pysideuic module. This has to be entered on a per-platform basis. Look just under the part of the script where you decide between using PySide or PyQt.

One way to deal with this is to install PySide (which includes pysideuic) and then edit in the path to the site-packages folder of the Python installation. Optionally, you can place this Python installation in a central server location from where you load the pysideuic module so you don’t have to repeat this installation for each and every machine you may have.

Please note, you will have to make sure you have a Pyside module compiled for each platform (Windows, Linux, OS X) you intend to run the script on.

Yep, it would have been a whole lot easier if pysideuic got shipped with Nuke. Just like it gets shipped with Maya... :)
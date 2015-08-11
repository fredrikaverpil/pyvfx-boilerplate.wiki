Welcome to the pyVFX-boilerplate wiki!

## Requirements
The app requires either PySide or PyQt and was designed with Python 2.6 and PySide 1.1.1 for Python 2.6.

## Running the app

First off, you need to decide whether to run the app using PySide or PyQt. It really doesn't matter as the boilerplate is developed to support them both. Depending on your pipeline/environment, you may choose one over the other. If you choose PySide with Nuke, you also need to make sure you can load the `pysideuic` module since it is not shipped with Nuke.

Search for the row that looks like this and edit the variable to say either "Auto", "PySide" or "PyQt":
```
QT_BINDINGS = 'Auto'
```

Also, make sure that you can load PySide and pysideuic and/or PyQt and SIP. If not, you need to make sure the ```EXTERNAL_SITE_PACKAGES_PATH``` points to a site-packages folderpath which contains these.


### Maya
In Maya, execute:
```
import sys
sys.path.append("/path/to/pyVFX-boilerplate/")
import boilerplate
boilerplate.run_maya()
```

### Nuke
In Nuke, execute:
```
import sys
sys.path.append("/path/to/site-packages") # Path to the pysideuic module. This can also be set under the "PySide or PyQt" section of the script.
sys.path.append("/path/to/pyVFX-boilerplate/")
import boilerplate
boilerplate.run_nuke()
```



### Standalone
Run the command `python boilerplate.py`


## Customization

### Maya: Free floating window or docked window?
By default a window will get launched in Maya. If you want to dock the window, set the ```MAYA_LAUNCH_AS_DOCKED_WINDOW``` variable to ```True```. You may want to look into the ```dockControl``` command in the ```run_maya()``` function and modify it to set a minimum width among other things.

### Nuke: Free floating window or panel?
By default a window will get launched in Nuke. If you want to make a panel instead, set the ```NUKE_LAUNCH_AS_PANEL``` variable to ```True```.

### Using the Maya 2015 QPalette in Standalone mode
Set ```MAYA_PALETTE``` to ```True``` if you wish to use this palette in Standalone mode. A blunt and not so refined utility exists [here](https://github.com/fredrikaverpil/pyVFX-boilerplate/blob/master/utils/get_set_palette_data.py) in case you wish to grab the QPalette from a newer version of Maya or from another application which uses the QPalette. Read through the contents of that file before executing!

### Using your own .ui file
Just replace the path of the ```UI_FILE``` variable.

### Get rid of HelloWorld
Perform a "search and replace" for ```Hello World``` (the title of the window), ```helloWorld``` (the object name) and ```HelloWorld``` (the main class) and change those into something relevant. Rename the ```boilerplate.py``` file too.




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
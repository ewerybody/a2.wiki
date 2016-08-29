## How to get the project
> Currently a2 is written with Eclipse and PyDev. I'll cover how to get those and how to set up at a later point. For now that should be up to you which IDE you use. Just make sure you have the following:

* a git [client](https://windows.github.com/)
* a clone from https://github.com/ewerybody/a2.git
* [Python 3.x](https://www.python.org/)
* [PySide](http://qt-project.org/wiki/PySide) - just get it via `easy_install PySide` or probably `pip install PySide` [see](https://pypi.python.org/pypi/PySide#installing-pyside-on-a-windows-system)  
_for windows 10, use `python -m pip install pyside`_

> alternative `pip install PySide --only-binary :all:`

### Why Python 3.x?
Well there is no reason for such a new project to regard some legacy concerns and go Python 2.7...

The weird thing is: So far it will run on 2.7 no problem! :D But we should aim for it to be a 3.x project!

### Why no PyQt5?
This started with PySide and runs very fine so far. If we are happy with it and see the need to port to Qt5 ... well why not? So far I'll stick to PySide.

## Editing tools
### Python Framework
We recommend **PyDev**

1. Download [Eclipse](http://www.eclipse.org/downloads/)
2. Help --> Install New Software --> Install Package from `http://pydev.org/updates` ([official page](http://pydev.org/manual_101_install.html))

> Prerequirements:  
* [Java > 7](http://www.java.com/en/download/manual.jsp)
* [Python 3.x](https://www.python.org/)

### AutoHotKey scripts
Any kind of text editor will do, yet we recommend in descending order:

* [SciTE4AutoHotkey](http://fincs.ahk4.net/scite4ahk/)
* [Notepad++](https://notepad-plus-plus.org/download) (Lexer can be found [here](http://ahkscript.org/boards/viewtopic.php?f=7&t=50))
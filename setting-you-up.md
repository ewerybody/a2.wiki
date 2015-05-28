### what to install
Currently a2 is written with Eclipse and PyDev. I'll cover how to get those and how to set up at a later point. For now that should be up to you which IDE you use. Just make sure you have the following:

* a git [client](https://windows.github.com/)
* a clone from https://github.com/ewerybody/a2.git
* [Python 3.x](https://www.python.org/)
* [PySide](http://qt-project.org/wiki/PySide) - just get it via `easy_install PySide` or probably `pip install PySide` [see](https://pypi.python.org/pypi/PySide#installing-pyside-on-a-windows-system)  
_for windows 10, use `python -m pip install pyside`_

### Why Python 3.x?
Well there is no reason for such a new project to regard some legacy concerns and go Python 2.7...

The weird thing is: So far it will run on 2.7 no problem! :D But we should aim for it to be a 3.x project!

### Why no PyQt5?
This started with PySide and runs very fine so far. If we are happy with it and see the need to port to Qt5 ... well why not? So far I'll stick to PySide.
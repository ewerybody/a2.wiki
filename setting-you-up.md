## How to get the project
> a2 is partly written in Python 3.4 and Autohotkey. I'll cover how to get a special IDE and how to set up at a later point. For now that should be up to you which Python IDE you use. Just make sure you have the following:

* a git [client](https://windows.github.com/)
* [Python 3.4](https://www.python.org/) (currently nothing but **specifically** Python 3.4 is supported)

### Init:
Clone the repo and install dependencies (_Assuming `c:\python34` is your python installion directory_):  

* With GitHub for Windows installed:

Click the **Clone or download** button on [the a2 github homepage](https://github.com/ewerybody/a2) and then **Open in Desktop**.

* or git commandline:

```shell
git clone https://github.com/ewerybody/a2.git --recursive
cd a2
c:\python34\Scripts\pip install -r req1.txt
c:\python34\Scripts\pip install -r req2.txt
```

**make sure to add the path to the python.exe file into the `settings\a2_settings.ahk` file**

### Why Python 3.4?
Well there is no reason for such a new project to regard some legacy concerns and go Python 2.7
Unfortunately since PySide2 is in heavy development. PySides development stalled a bit and it does not easily work with 3.5 and PySide2 is not in super usable condition at the time.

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
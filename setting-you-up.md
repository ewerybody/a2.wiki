## How to get the project
> a2 is partly written in Python 3.6 and Autohotkey. I'll cover how to get a special IDE and how to set up at a later point. For now that should be up to you which Python IDE you use. Just make sure you have the following:

* a git [client](https://windows.github.com/)
* [Python 3.6](https://www.python.org/downloads/release/python-365/) (select from the Windows x86-64 ones. [The web one](https://www.python.org/ftp/python/3.6.5/python-3.6.5-amd64-webinstall.exe) is just fine)

### Init:
Clone the repo and install dependencies (_Assuming `c:\python34` is your python installion directory_):  

* With GitHub for Windows installed:

Click the **Clone or download** button on [the a2 github homepage](https://github.com/ewerybody/a2) and then **Open in Desktop**.

* or git commandline:

```shell
git clone https://github.com/ewerybody/a2.git --recursive
```
### Python Requirements:

For as long as they are not in Py package index where you can simply go `pip install PySide2` please just copy/paste the line to the commandline in your Python 3.6/scripts folder:

```
pip install --index-url=https://download.qt.io/official_releases/QtForPython/ pyside2
```

If you want to make **packages**. You also need:

```
pip install PyInstaller
```

If you **have multiple Python versions** installed **and** the 3.6 one is not available through the `PATH` environment variable:  
**make sure to add the path to the python.exe file into the `settings\a2_settings.ahk` file**

> (The `req.txt` files have been removed because it seemed impossible to make the tech preview of PySide2 available like this.)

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
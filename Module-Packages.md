Module Packages aka "module sources" are collections of multiple modules.



One can also have a `.lib` folder in a package like this:

* my_module_source
  * **.lib**
    * my_lib.**ahk** - will be included
    * foldername - will be ignored
    * someotherfile.x - will be ignored
  * module1
  * module2
  * ...

So basically all .ahk-files in there will be included. Everything else ignored.

To actually **have subfolders included** as well: Please include them explicitly like described in the docs: https://autohotkey.com/docs/commands/_Include.htm#Related
See just above the "Related" paragraph.

That is:
```#Include %A_LineFile%\..\subdir\other.ahk```
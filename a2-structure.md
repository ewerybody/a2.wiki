There is a whole bunch of components that make up a2. Here we'll try to lay them out excessively, arrange and link everything properly.

WIP!

<a href="https://github.com/ewerybody/a2/discussions" target="_blank" class="btn btn-primary mt-3 mr-3 no-underline"><span>Try a2</span> {% octicon "link-external" height:16 %}</a>

<kbd>Command</kbd>+<kbd>B</kbd>


* **data** - user data
* **lib** - Autohotkey library
  * **Autohotkey** - root of the runtime executable environment
  * **cmds** - collection of one purpose Autohotkey snippets
* **ui** - Qt for Python user interface
  * **a2ctrl** - utilities for unified handling of Qt widgets
* **_ package** - build target directory
  * **a2** - the raw assembled package
  * **a2_0.6.0_alpha.zip** - the zipped portable package
  * **a2_installer_0.6.0_alpha** - the finished setup executable
  * **a2_installer_0.6.0_alpha_silent** - the finished **silent** setup executable
  * **_ a2_installer.sfx** - main binary blob of the self extracting package
* **a2.exe** - runtime starter
* **a2ui.exe** - user interface starter
* **Uninstall a2.exe** - removal tool

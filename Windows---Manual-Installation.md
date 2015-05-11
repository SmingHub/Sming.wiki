_Please consider using a simple way of installing Sming via [Chocolatey](https://github.com/anakod/Sming/wiki/Windows-Quickstart). If not, please make sure the following steps are taken:_

##### 1. Set Environment Variables (requires Eclipse/cmd restart)

Windows System **PATH** variable should contain a path to mingw64\bin and mingw64\msys\1.0\bin:

_Make sure it is in this exact order. This step is also required for some old sming installations._
```
SETX PATH /M C:\tools\mingw64\bin;C:\tools\mingw64\msys\1.0\bin;%PATH%
```

##### Eclipse IDE variables
You can manually add variables into Eclipse IDE: Window > Preferences -> C/C++ > Build > Environment

_It won't be accessible outside Eclipse IDE_
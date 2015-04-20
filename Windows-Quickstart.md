## Install Chocolatey first:
(This is a package manger, like apt-get but for Windows.)
 
```powershell
# Powershell - run as Administrator
Set-ExecutionPolicy RemoteSigned -force
iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))
```
 
## Add package repository
```
choco sources add -name kireevco -source 'https://www.myget.org/F/kireevco-chocolatey/'
```
## Then install Sming 
```powershell
# Powershell - run as Administrator
choco install sming -y
```
 
It will install:
- Java Runtime 8
- Eclipse C/C++
- Unofficial Espressif Development Kit for Windows
- Mingw & required packages
- Latest stable version of Sming
 
If for some reason you don't want Eclipse, UDK, mingw and Environment configured just run:
```cmd
choco install sming.core -y
```

## Optionally install Sming Examples. This will download latest examples and create desktop shortcut to Eclipse with examples.
```powershell
# Run as Administrator
choco install sming.examples -y
```

## Open Eclipse and find *Basic_Blink* project
## Build Eclipse project.



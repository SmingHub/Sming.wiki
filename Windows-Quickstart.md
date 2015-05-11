## Install Chocolatey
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
## Install Sming
```powershell
# Powershell - run as Administrator
choco install sming -y
```
 
_It will install automatically_
- Java Runtime 8
- Eclipse C/C++
- Unofficial Espressif Development Kit for Windows
- Mingw & required packages
- Latest stable version of Sming
 
If for some reason you don't want Eclipse, UDK, mingw and Environment configured just run:
```cmd
choco install sming.core -y
```

## Optionally install Sming Examples. 
_This will download latest examples and create desktop shortcut *Sming Examples*._
```powershell
# Run as Administrator
choco install sming.examples -y
```
## Build Basic_Blink
1. Open Eclipse via "Sming Examples" Desktop link
2. Find *Basic_Blink* project
3. Build

## If you don't use Chocolatey
We highly recommend using our Chocolatey package as it simplifies everything, but if you don't, make sure you configure your environment properly. Check out [Manual installation](https://github.com/anakod/Sming/wiki/Windows---Manual-Installation)

##### Set Environment Variables (requires Eclipse/cmd restart)

Windows System **PATH** variable should contains:
```
C:\tools\mingw64\bin;C:\tools\mingw64\msys\1.0\bin;
```
*(From old Sming installations only first was added)*

This is required by make and Eclipse
```
SETX SMING_HOME c:\tools\Sming\Sming
SETX ESP_HOME c:\Espressif
```

##### Eclipse IDE variables
You can manually add variables into Eclipse IDE: Window > Preferences -> C/C++ > Build > Environment

*(It will not be accessible outside Eclipse IDE)*
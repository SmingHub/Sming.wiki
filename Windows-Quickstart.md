## Install Chocolatey
This is a package manger, like apt-get but for Windows. Offical website: https://chocolatey.org
 
Open an *administrative* **cmd.exe** command prompt and paste the text from the box below and press enter:
```powershell
# Install Latest Chocolatey
@powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```
 
## Add package repository
```
choco sources add -name kireevco -source 'https://www.myget.org/f/kireevco-chocolatey/'
```
## Install Sming
```powershell
# Powershell - run as Administrator
choco install sming -y -source 'https://www.myget.org/f/kireevco-chocolatey/'
```

_It will install automatically_
- Java Runtime 8
- Eclipse C/C++ ([source](https://github.com/kireevco/chocolatey-packages/blob/master/manual/eclipse-cpp/tools/chocolateyInstall.ps1))
- Unofficial Espressif Development Kit for Windows ([source](https://github.com/kireevco/chocolatey-packages/blob/master/manual/esp8266-udk/tools/chocolateyInstall.ps1))
- Mingw & required packages ([source](https://github.com/kireevco/chocolatey-packages/blob/master/manual/sming/tools/chocolateyInstall.ps1))
- Latest stable version of Sming ([source](https://github.com/kireevco/chocolatey-packages/blob/master/manual/sming.core/tools/chocolateyInstall.ps1))
- Spiffy ([source](https://github.com/kireevco/chocolatey-packages/blob/master/manual/spiffy/tools/chocolateyInstall.ps1))
 
If for some reason you don't want Eclipse, UDK, mingw and Environment configured just run:
```powershell
choco install sming.core -y -source 'https://www.myget.org/f/kireevco-chocolatey/'
```
## Configure git for Windows environment
_Configure your git client to leave line-endings intact or else patching will fail:_
```
git config --global core.autocrlf input
```

## Install Sming Examples (optional)
_This will download latest examples and create desktop shortcut *Sming Examples*._
```powershell
# Run as Administrator
choco install sming.examples -y -source 'https://www.myget.org/f/kireevco-chocolatey/'
```
### Configuration
You might want to configure your project before building. Edit Makefile-user.mk  to the proper values

### Confirm Environment
_Make sure the MinGW make.exe is the only one in the path. This will correct most "make: *** No rule to make target" problems._
```powershell
# should only show one make
where make.exe
C:\Tools\mingw64\msys\1.0\bin\make.exe
```

_Fix the SDK 1.50 Problems_

**If you're seeing errors like "undefined reference to aes_wrap", here's the fix.**

1. Open C:\Espressif
2. Rename ESP8266_SDK to ESP8266_SDK_150
3. Rename ESP8266_SDK_130 to ESP8266_SDK

## Build Sming Library 
1. Open Eclipse 
2. Find *SmingFramework* project
3. Build

or

```
cd c:\tools\sming.core\Sming
make all
```

## Build Basic_Blink
1. Open Eclipse via "Sming Examples" Desktop link
2. Find *Basic_Blink* project
3. Build

---
## Update Sming
Sming is very dynamic and updates are usually announced in gitter.
```powershell
choco upgrade sming -y -source 'https://www.myget.org/F/kireevco-chocolatey/'
```

## Force Reinstall Sming
In case something is broken, this will overwrite current sming installation.
```powershell
choco install sming -y -force -source 'https://www.myget.org/F/kireevco-chocolatey/'
```

## If you don't use Chocolatey
We highly recommend using our Chocolatey package as it simplifies everything, but if you don't, make sure you configure your environment properly. Check out [Manual installation](https://github.com/anakod/Sming/wiki/Windows---Manual-Installation)
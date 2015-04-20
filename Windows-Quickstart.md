Install Chocolatey first:
 
```powershell
# Powershell - run as Administrator
Set-ExecutionPolicy RemoteSigned -force
iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))
```
 
Add a repository
```
choco sources add -name kireevco -source 'https://www.myget.org/F/kireevco-chocolatey/'
```
Then install Sming 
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
 
Optionally install Sming Examples:
```powershell
# Run as Administrator
choco install sming.examples -y
```
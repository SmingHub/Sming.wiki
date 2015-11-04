## Prerequisites:
_(You might already have it)_

##### Xcode command line tools
_(Works with 6.2, not 6.3)_
```shell
cd ~/Downloads
curl -L -o xcode-6.2-cmd-tools.pkg https://www.dropbox.com/s/1t7ux39sccxqfwx/xcode-6.2-cmd-tools.pkg\?dl\=0
sudo installer -pkg ~/Downloads/xcode-6.2-cmd-tools.pkg -target /
```

##### Homebrew
```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
##### Eclipse
_(Optional)_
```
brew install Caskroom/cask/eclipse-cpp
```

## Install build toolchain
```shell 
brew tap homebrew/dupes
brew install binutils coreutils automake wget gawk libtool gettext gperf gnu-sed --with-default-names grep
export PATH="/usr/local/opt/gnu-sed/libexec/gnubin:$PATH"
```

## Install prebuilt ESP Open SDK
```
cd ~/
curl -L -O https://bintray.com/artifact/download/kireevco/generic/esp-open-sdk-1.3.0-macos-x86_64.tar.gz
sudo tar -zxf esp-open-sdk-1.3.0-macos-x86_64.tar.gz -C /opt/
sudo chmod -R 775 /opt/esp-open-sdk
```
Or [build it yourself](https://github.com/pfalcon/esp-open-sdk#macos)

## Get Sming Core:
```shell
cd /opt/
sudo git clone https://github.com/anakod/Sming.git
```

## Configure Environment Variables
_(used by Make and Eclipse - make sure to quit Eclipse first)_
```
/usr/libexec/PlistBuddy -c "Add :LSEnvironment:ESP_HOME string '/opt/esp-open-sdk'" /Applications/Eclipse/eclipse.app/Contents/Info.plist
/usr/libexec/PlistBuddy -c "Add :LSEnvironment:SMING_HOME string '/opt/sming/Sming'" /Applications/Eclipse/eclipse.app/Contents/Info.plist
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -v -f /Applications/Eclipse/eclipse.app
```

## Install SPIFFY
If you want to use the SPIFF file system (required for most web server examples), you need to install SPIFFY.  For OSX, the easiest way to do this is as follows:

```shell
cd <any working dir>
git clone https://github.com/alonewolfx2/spiffy.git
cd spiffy
mkdir build
make
sudo cp build/spiffy /usr/bin/
sudo chmod ugo+x /usr/bin/spiffy
```

## Get Sming Examples
```shell
mkdir -p ~/dev
cd ~/dev
git clone https://github.com/anakod/Sming.git
```

## Build Basic_Blink
1. Open Eclipse
2. Import Basic_Blink
3. Build
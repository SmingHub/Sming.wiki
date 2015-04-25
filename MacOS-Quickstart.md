## Prerequisites:
_(You might already have it)_

##### Xcode command line tools
```shell
xcode-select --install
```

##### Homebrew
```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
##### Eclipse
```
brew install eclipse-cpp
```

## Install build toolchain
```shell 
brew tap homebrew/dupes
brew install binutils coreutils automake wget gawk libtool gettext gperf gnu-sed --with-default-names grep
export PATH="/usr/local/opt/gnu-sed/libexec/gnubin:$PATH"
```

## Create case-sensitive volume
_esp-open-sdk (Crosstool-NG specifically) requires a case-sensitive volume_
```shell
sudo hdiutil create ~/Documents/case-sensitive.dmg -volname "case-sensitive" -size 10g -fs "Case-sensitive HFS+"
sudo hdiutil mount ~/Documents/case-sensitive.dmg
cd /Volumes/case-sensitive
```

## Build ESP toolchain
```shell
git clone https://github.com/pfalcon/esp-open-sdk
cd  esp-open-sdk
make STANDALONE=y # It will take a while
# Move your ESP Toolchain to /opt/esp-open-sdk
mv -r /Volumes/case-sensitive/esp-open-sdk /opt/esp-open-sdk
```

## Get Sming Core:
```shell
cd /opt/
git clone https://github.com/anakod/Sming.git
```

## Configure Environment Variables
(used by Make and Eclipse
```
# Quit Eclipse
/usr/libexec/PlistBuddy -c "Add :LSEnvironment:ESP_HOME string '/opt/esp-open-sdk'" /Applications/Eclipse/eclipse.app/Contents/Info.plist
/usr/libexec/PlistBuddy -c "Add :LSEnvironment:SMING_HOME string '/opt/sming/Sming'" /Applications/Eclipse/eclipse.app/Contents/Info.plist
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -v -f /Applications/Eclipse/eclipse.app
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
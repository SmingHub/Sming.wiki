You will need Sming 1.1 or newer to support cross-platform tools.
You might want to use [sming-bootstrap](#).
There is [precompiled esp-open-sdk](https://bintray.com/artifact/download/kireevco/generic/esp-open-sdk-linux-1.0.1.tar.gz) available.

## Install prerequisites
##### Ubuntu
```shell
sudo apt-get install make unrar autoconf automake libtool libtool-bin gcc g++ gperf flex bison texinfo gawk ncurses-dev libexpat-dev python sed python-serial srecord bc

# Install spiffy
wget https://bintray.com/artifact/download/kireevco/generic/spiffy-linux-1.0.1.tar.gz
tar -zxf spiffy-linux-1.0.1.tar.gz && sudo mv spiffy /usr/local/bin/
sudo chmod +rx /usr/local/bin/spiffy
```
You can also build Spiffy from [source](https://github.com/xlfe/spiffy).
## Prepare directory
_We recommend /opt/ but you can use anything you want_
```
mkdir -p /opt/
cd /opt/
```

## Build esp-open-sdk
(Or get [precompiled esp-open-sdk](https://bintray.com/artifact/download/kireevco/generic/esp-open-sdk-linux-1.0.1.tar.gz))
```
git clone https://github.com/pfalcon/esp-open-sdk.git
cd esp-open-sdk
make STANDALONE=y # It will take a while...
```

## Set ENV Variables
```shell
export ESP_HOME="/opt/esp-open-sdk";
export SMING_HOME="/opt/Sming/Sming"
```

## Get Sming Core:
```shell
cd /opt/
git clone https://github.com/SmingHub/Sming.git
```

## Get Sming Examples
```shell
mkdir -p ~/dev/
cd ~/dev
git clone https://github.com/SmingHub/Sming.git

## Build a 'Basic Blink' example:
cd Sming/Basic_Blink
make
```

## Configuration
You might want to configure your project before building.
Edit **Makefile-user.mk**

## Build Sming Library
```shell
cd $SMING_HOME
make
```
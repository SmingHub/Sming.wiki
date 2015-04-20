# Sming on Linux
You will need Sming 1.1 or newer to support cross-platform tools.

###Ubuntu
```shell
# Install prerequisites
sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf flex bison texinfo gawk ncurses-dev libexpat-dev python sed

# Prepare directory (We recommend /opt/ but you can use anything you want)
mkdir -p /opt/
cd /opt/
git clone https://github.com/pfalcon/esp-open-sdk.git
cd esp-open-sdk
make STANDALONE=y # It will take a while...


# Set ENV Variables (optional)
export ESP_HOME="/opt/esp-open-sdk"
export SMING_HOME="/opt/sming/Sming"
```

Get Sming Core:
```shell
cd /opt/
git clone https://github.com/anakod/Sming.git
```

Get Sming Examples
```shell
mkdir -p ~/dev/
cd ~/dev
git clone https://github.com/anakod/Sming.git

# Let's build a 'Basic Blink' example:
cd Sming/Basic_Blink

# Edit Makefile-user.mk
vim Makefile-user.mk

# Build
make
```
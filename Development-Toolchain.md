* Linux or MacOS recommended
* Debian 11 (Bullseye) and OSX 11 (Big Sur) tested

# Install

## Linux
```
sudo apt install make gcc-avr avr-libc libusb-1.0-0
sudo install chaserlights/hard/tools/etc/*.rules /etc/udev/rules.d
sudo udevadm control -R
```

# Build
```
cd chaserlights/soft
make clean flash
```

# Unit Test
```
sudo apt install build-essential ruby
sudo gem install ceedling
cd chaserlights/soft/test
ceedling clean test:all
```

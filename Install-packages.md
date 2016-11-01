## Install packages for Raspi

#### To complete a full upgrade run the following commands (screen is optional but is recommended!)
Starting a Screen:
```bash
$ sudo screen -S session1
```
Once in the Screen session:
```bash
$ sudo apt-get -y update && sudo apt-get -y upgrade
```
You can then press "Ctrl + A", then press "d" to detach from screen.

#### Updating operative system
```bash
sudo apt-get update
```

#### Installing C lib needed by Python:
```bash
sudo apt-get -y install libffi-dev
sudo apt-get -y install libssl-dev
```
#### Installing Python:
```bash
sudo apt-get -y install build-essential python-dev python-openssl
sudo apt-get -y install python-setuptools
sudo apt-get -y remove --purge python-pip
sudo apt-get -y install python-pip
sudo pip install --upgrade pip
```
#### Installing other text editor:
```bash
sudo apt-get -y install vim
```
#### Remote connection to your Raspberry Pi

Weaved services connect you easily and securely to your Pi from a mobile app, browser window and a terminal. Control remote computers using tcp hosts such as SSH. You will be able to connect to your RPi from laptop or desktop at home. The free weaved account allows for 10 registered services and 30 minute connections on up to 1 concurrent service(s).

#### Installing weaved:

Manage network devices remotely using weaved service. To install:
```bash
sudo apt-get -y install weavedconnectd
```
#### Weaved configuration:

To configure weaved in our RPi, first we need to open an account in weaved website. You can register from your laptop or desktop. Once you have it, from your Rpi terminal you will execute a command to link your RPi to your weaved account:
```bash
sudo weavedinstaller
```
#### Install for Adafruit Motor Hat
```bash
sudo apt-get install python-smbus
```
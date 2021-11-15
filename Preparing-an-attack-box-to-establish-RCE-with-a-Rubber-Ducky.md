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

# The full attack 
* DNS poisoning
* User plugs in the digispark
* Digispark accesses the poisoned IP which directs to my Kali box
* Digispark pulls down the file to the target box and sets up a netcat connection
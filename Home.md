## Index

[Introduction AC control system](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#introduction-ac-control-system)
<br>
[Video demonstration AC control system](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#video-demonstration-ac-control-system)
<br>
[Node-RED and MQTT server](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#node-red-and-mqtt-server)
<br>
[Installation Raspbian OS on Raspberry Pi 3B](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#installation-raspbian-os-on-raspberry-pi-3b)
<br>
[Setting up Node-RED](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#setting-up-node-red)
<br>
[Installing Node Package Manager](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#installing-node-package-manager)
<br>
[Adding Node-RED dashboard nodes](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#adding-node-red-dashboard-nodes)
<br>
[Adding MQTT](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#adding-mqtt)
<br>
[Connecting to a Wifi](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#connecting-to-a-wifi)
<br>
[Setting up static IP](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#setting-up-static-ip)
<br>
[Changing hostname](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#changing-hostname)
<br>
[Node-RED User login](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#node-red-user-login)
<br>
[Importing flow for AC control](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#importing-flow-for-ac-control)
<br>
[MQTT topic overview](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#mqtt-topic-overview)
<br>
[RFID function node](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki#rfid-function-node)



## Introduction AC control system

This project is about building an air condition (AC) control system. The project is divided in two parts:
* [IoT sensor node, ESP32 based](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki) 
* [Raspberry Pi with NodeRed (current wiki)](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki)

The AC system has the following purpose:
1. Recording temperature/pressure in greenhouse
2. Recording temperature in the equipment room
3. Recording entry (equipment room)
4. If the temperature difference is rising above 2˚centigrade, AC (equipment room) heating or cooling
5. Connects to an IoT management system (Node-RED)
6. Dashboard, IoT management system shows the status of the AC and can switch/override automatic mode (manual switch on/off heating or cooling

## Video demonstration AC control system
Video part 1: <br>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=uF1wu88RrfY" target="_blank"><img src="http://img.youtube.com/vi/uF1wu88RrfY/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>
<br>
Video part 2: <br>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=o497eGAGmxk" target="_blank"><img src="http://img.youtube.com/vi/o497eGAGmxk/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

## Node-RED and MQTT server

For interfacing the AC control we will install a Node-RED system with MQTT server on a Raspberry Pi 3B. In the following we will do this step by step. We will choose a Raspberry Pi, Version 3B. This is one of the latest models with sufficient performance and a built-in Wifi module compared to earlier versions.

## Installation Raspbian OS on Raspberry Pi 3B

First we need to prepare the image for the sd-card which gets inserted in the Raspberry Pi later. First we download the RASPBIAN OS from here: [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)
<br> 
We can choose between a version with desktop and one with only command line. We can use both versions, I would recommend the version with desktop since sd-cards with 8GB and more have become quite cheap. Also the 3B model has enough power. Although the light version is also totally fine, the desktop version gives less experienced users more options. An sd-card with a minimum of 8GB and class 10 is recommended. 
<br>
Download: [RASPBIAN (Desktop) April 2018](https://downloads.raspberrypi.org/raspbian_latest)
<br>
<br>
We need to unzip the .zip file. We now have an image which we need to transfer to the sd-card. For this step we need to install Win32 Disk Imager on Windows (if you use Mac or Linus - guides for [Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md) and [Mac](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md) users).
<br>Download: [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
<br>
<br>
After installing Win32 Disk Imager, open the image file which was in the .zip file. As device, choose the sd-card. Start the process:
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp28)
<br>
<br>
After the process has finished you will be asked to format the device. ! Press: Cancel ! Otherwise the installation will not work and you have to repeat the step.
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp30)
<br>
<br>
Now you can connect the Raspberry to a monitor via HDMI. You also need to plug in a keyboard and a mouse. Alternatively you can just connect the Raspberry via a network cable with your local network and check out the IP address of the Raspberry in your router set up. To control your Raspberry via a network you need to access it by SSH. [HowTo](https://www.howtogeek.com/336775/how-to-enable-and-use-windows-10s-built-in-ssh-commands/)
For this wiki we will concentrate on the set-up using a separate monitor, mouse and keyboard. 
## Setting up Node-RED
To start Node-RED we need to open a terminal and enter:
```
# node-red-start
```
We will now see the following information:
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp1)
<br>
<br>
We want Node-RED to automatically start after a reboot. We can do this by entering in the terminal:
```
# sudo systemctl enable nodered.service
```
By opening a browser we should now be able to access the interface of Node-RED by entering http://localhost:1880
<br>
<br>
On the RASPBIAN OS, Node-Red is pre-installed. If you are using a different OS you can install Node-RED by:
```
# sudo apt-get update
# sudo apt-get upgrade
# sudo apt-get install nodered
```
If you want to update Node-RED, using the following script is the best solution:
```
# bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)
```
More information: [Here](https://nodered.org/docs/hardware/raspberrypi)
## Installing Node Package Manager
We will use dashboards later. In order to add this feature to Node-RED we need to install Node Package Manager by entering the following in the terminal:
```
# sudo apt-get install npm
# sudo npm i -g npm@2.x
```
It is good practice to perform the following update before:
 ```
# sudo apt-get update
# sudo apt-get upgrade
```
## Adding Node-RED dashboard nodes
To be able to use the dashboard we need to install the functionality. First, open up Node-RED by entering http://localhost:1880 in a browser on your Raspberry. Click on the three lines on the top right and navigate to "Manage palette":
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp31)
<br>
<br>
Search for "Dashboard" and click on install:
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp32)
<br>
<br>
Confirm installation:
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp33)
<br>
<br>
We can now access the dashboard by entering http://localhost:1880/ui in a browser of the Raspberry.
## Adding MQTT
Now we add the MQTT server. We do this by entering the following in the terminal:
```
# sudo apt-get update
# sudo apt-get install mosquitto mosquitto-clients
```
We need to confirm by entering "Y". Now we can access MQTT compatible MCU-nodes by using Node-RED on the Raspberry.
## Connecting to a Wifi
In order to access the LAN later via Wifi, we will now connect the Raspberry with the in-built Wlan module to the wireless local area network (Wlan) by entering:
```
# sudo raspi-config
```
![Image](http://www.kreuzer-landshut.de/rasp13)
<br>
<br>
You can now use the setup to add your Wlan (Password and SSID needed). Alternatively, since we use the desktop version of the OS you can use the desktop interface to add a connection (upper right corner).
## Setting up static IP
In order to access the Node-RED front end and Raspberry always under the same IP in the network we will set up a static IP for the Wlan (not for the Ethernet, since we want to keep this for "emergency" access). Check out your IP settings by accessing the control interface of your router. For fritz box e.g.: http://fritz.box. Browse to your network settings and you will find a similar view like this (sorry for the German language but since this is not an international router version there is no possibility to set the language to English. Anyhow, this will not prevent us from understanding this important subject):
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp34)
<br>
<br>
We can see from the picture that the DHCP server only assigns IP automatically in the range from 192.168.178.20 to 192.168.178.200. We could also change this range but we do not need to. Therefore, our static IP for the Raspberry must be between 192.168.178.2 and 192.168.178.19, or between 192.168.178.201 and 192.168.178.254.<br>
For our project we will choose 192.168.178.233 - just because I like the number 233 the most from the available range. We need to change the `dhcpcd.config`. Just open it by:
```
# sudo nano /etc/dhcpcd.config
```
![Image](http://www.kreuzer-landshut.de/rasp36)
<br>
<br>
At the end of the file add the following:
```
interface  wlan0
static ip_address=192.168.178.233/24
static routers=192.168.178.1
static domain_name_servers=192.168.178.1
```
![Image](http://www.kreuzer-landshut.de/rasp35)
<br>
<br>
Save the new version of the file by ctrl+O and exit by ctrl+X. Now we need to restart the system by:
 ```
# sudo reboot
```
We can now access the Raspberry from any PC within the Wlan by `192.168.178.233`; Node-RED in a internet browser by `http://192.168.178.233:1880` and the dashboard by `http://192.168.178.233:1880/ui`.
## Changing hostname
We now change the hostname of the Raspberry from `raspberrypi` to `accontrol`. Then, we can also access e.g. the dashboard by `http://acccontrol:1880/ui`. This is a nice option to avoid having to always remember the IP address and for easier communication between people. However, while Linux and Mac are prepared for resolving hostnames in a LAN/WLan, Windows is not. An easy possibility to add the functionality is to e.g. install iTunes of Apple, which will add the functionality.
<br>
To change the hostname enter in the terminal:
 ```
# sudo raspi-config
```
Then go on like shown in the screenshots:
<br>
![Image](http://www.kreuzer-landshut.de/rasp13)
![Image](http://www.kreuzer-landshut.de/rasp14)
![Image](http://www.kreuzer-landshut.de/rasp15)
## Node-RED User login
We now add a user login for the Node-RED interface. First, we need to install node-red-admin:
```
# sudo npm install -g node-red-admin
```
Now we need to create a key of our password for the user. Choose any password you want to use later. Enter the following:
```
# node-red-admin hash-pw
```
After enter you will be asked to enter a password:
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp23)
<br>
<br>
Copy the key under the "Password", we will need it for the upcoming steps:
```
# sudo nano ~/.node-red/settings.js
```
![Image](http://www.kreuzer-landshut.de/rasp26)
<br>
<br>
Un-comment the `adminAuth` section like shown in the picture. Copy the password key from the previous step in "" after the `password: `. Insert a username for the user. Save the file with ctrl+O and exit with ctrl+X. Now you will have to log in to change your flows and therefore they are protected against unauthorized users.
## Importing flow for AC control
We are now set up to import the complete flow. Download the files of this project and copy the complete text in the file `Node_Red_Flow_Accontrol.txt`. Go to `http://192.168.178.233:1880`or `http://accontrol:1880` and log in with your user name and password. Go to import flows and paste the content of the text file into the import field. 
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp37)
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp38)
<br>
<br>
![Image](http://www.kreuzer-landshut.de/rasp39)
<br>
<br>
Deploy the flow in Node-RED and you are ready to check the dashboard under `http://192.168.178.233:1880/ui`or `http://accontrol:1880/ui`. Don`t forget to switch on your [MCU-Node](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki).

## MQTT topic overview
Receiving from [MCU-Node](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki):

| MQTT topic  | Description |
| ------------- | ------------- |
| AcControl/Status/TempratureGreenhouse  | Returns greenhouse temperature  |
| AcControl/Status/HumidityGreenhouse  | Returns greenhouse humidity  |
| AcControl/Status/TempratureEquipmentroom  | Returns equipment room temperature  |
| AcControl/Status/Heat  | Returns "ON" or "OFF" of AC heating  |
| AcControl/Status/Cool  | Returns "ON" or "OFF" of AC cooling  |
| AcControl/Status/Mode  | Returns "AUTO","COOL","HEAT","OFF"  |
| AcControl/Status/Sensor  | Returns "ERROR","ONLINE"  |
| AcControl/Status/RFID  | Returns ID if RFID card is red  |

Sending to [MCU-Node](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki):

| MQTT topic  | Description |
| ------------- | ------------- |
| AcControl/Mode  | Setting AC Mode: "1"=Auto, "2"=HEAT, "3"=COOL, "4"=OFF|

## RFID function node
In order to remember all entrances (RFID IDs red by entering the equipment room) we are using a function node. We can use the context function build in Node-RED to remember all past entrance. A string will be passed to a template node. In a template node we can use html formatting. The following java-script code gets added to a function node:
```javascript
var listRFID=context.get('listRFID') || "<hr>";
var timeRFIDscan= Date();
timeRFIDscan=timeRFIDscan.toLocaleString();
msg.payload ="<hr>" + "RFID#:" + msg.payload + "<br>" + timeRFIDscan + listRFID; 
context.set('listRFID', msg.payload);
return msg;
```

# Table of Contents
<!-- TOC -->

- [IoT Devices](#iot-devices)
    - [Table of Contents](#table-of-contents)
    - [Dell Edge Gateway 3000 Series](#dell-edge-gateway-3000-series)
        - [Intro](#intro)
        - [Installation Guide](#installation-guide)
        - [Ubuntu Core commands](#ubuntu-core-commands)

<!-- /TOC -->


## Dell Edge Gateway 3000 Series

### Intro
The first thing you need to do is to install the snap image with microServiceBus.node preconfigured. 

### Installation Guide
First you need to make sure that your computer allows network sharing, under properties of your network. Add the connection to the gateway. Then log in to the gateway using:
`ssh admin@[Device IP Address] # Default password 'admin'`
How to do initial setup from base image Ubuntu Core:

1. #### **Install Classic snap**

   Install classic snap with following command:

   `sudo snap install --beta --devmode classic`

2. #### **Create installation folder**

   Create a installation folder for microServiceBus agent in user home folder:

   `mkdir microServiceBus`

3. #### **Copy microServiceBus snap image**

   Copy the snap image using WinSCP (or software of choice) to the microServiceBus folder on the node. Download the image from: [microServiceBus on GitHub](https://github.com/qbranch-code/microservicebus-node/tree/master/snap)

4. #### **Enable GSM network**

   Enable the GSM network for 3G/4G use with the following commands:
   (Change apn "m2m.tele2.com"  to appropiate carrier settings)
   ```
   # Enable GSM network:
   sudo network-manager.nmcli con add type gsm ifname cdc-wdm0 con-name GSMMSB apn m2m.tele2.com
   sudo network-manager.nmcli con up GSMMSB

   # Check status by running:
   network-manager.nmcli -s con show GSMMSB

   ```

5. #### **Install snap image**

   First you need to enter classic mode:

   `sudo classic`
   
   Now you are ready to intall the microServiceBus Snap, go to the installation folder where you copied the snap to. And run following:

   `sudo snap install *.snap --devmode`
   
   Exit classic mode: `exit`

   Now you can run following command to check the status of the microServiceBus service:

   `sudo systemctl status -l snap.microservicebus-node.microservicebus-node`

   You can also start and stop with following commands:
   ```
   sudo systemctl stop snap.microservicebus-node.microservicebus-node.service
   sudo systemctl start snap.microservicebus-node.microservicebus-node.service
   ```
   
   Don't forget to create the node and add the IMEI number under properties on microservicebus.com.
   It usually takes some time when the service starts the first time before you see the node connected in microservicebus.com. 

6. #### **Change admin password**

   Change the admin password on the node to something secure. At least 10 characters with upper and lower case letters and special symbols. Change the password on the node with: 

   ```
   passwd
   ```
   Then add the password under node preferences on the node page on microservicebus.com.
   (note that only the owner of the orginacatizion on microservicebus.com can save the password)

7. #### **Synchronize time**
   ```
   snap install ntpcontrol --edge
   snap connect ntpcontrol:timeserver-control
   sudo reboot
   ```
   

### Ubuntu Core commands
Useful commands to use in Ubuntu Core, for more efficient debuging: 
```
# Start new snap shell
sudo snap run --shell microservicebus-node

# Start tail of syslog with specific search criteria
# Change last word (mSB:) to whatever suits you
sudo tail -f /var/log/syslog | grep --line-buffered mSB:

# List everything form the log related to a PID:
sudo grep '\[PID\]' /var/log/syslog*

#Change the serial port protocol to rs485
sudo dcc.cctk --serial1=rs485

# List information about the device, ex. how to get the imei number
sudo mmcli -m 0
```
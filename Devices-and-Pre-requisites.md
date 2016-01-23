Welcome to the influxDB-graphana-raspberrypi 

# Devices 
* Macbook Air - used for the controls 
* Raspberry Pi Zero - used as the InfluxDB server
* Apple USB Ethernet Adaptor
* Generic 4000mAh battery pack
* Pi Foundation OTG USB to Micro-USB adaptor

# Set up the Pi

* Download Jessie Lite from https://www.raspberrypi.org/downloads/raspbian/ 
* * For this build the Pi will run 'headless' (not using a monitor, keyboard, mouse)
* * All controls will be carried out via SSH 

* Install (burn) the image on your microSD card
* * An SD card with a minimum of 8GB needed, class10 recommended 
* * There are various ways to burn an image on to the microSD card, but we believe the easiest will be the 'pi-filler' method 
* * Download and Install pi-filler http://ivanx.com/raspberrypi/
* * Follow the pi-filler instructions and once finished pop the card in the Pi

* Configure the Pi 
* * After adding the SD card, plug the Ethernet cable connected to the Pi into your router
* * Connect the power bank to the Pi 
* * If you notice the LEDs flashing green you're good to go

* Connecting to the Pi via control device
* * This is a Mac guide
* * Open Terminal
* * We need to scan the local network for devices in order to find the Pi's IP address 
* * To do this we use the 'arp' command
    arp -a
* * This process is best done on a network with a limited amount of devices, don't attempt it in large offices or maker spaces because you won't be able to spot your pi
* * You test for your Pi by using the 'ssh' command and the IP address you want to try
    ssh pi@182.145.1.2 
* * If that is your device you'll notice a password prompt - it's usually 'raspberry' 
* * Now you're connected to your Pi - :+1: 

* Configuring your Pi 
* * At the boot the OS will take up the whole SD card 
* * To change this we'll use the command 'raps-config'
    sudo raps-config 
* * Using the config GUI we'll select ?'Expand file size'?
* * Now exit the config GUI and reboot

Now you're all set to move on to the next step -> Installing Go!


 
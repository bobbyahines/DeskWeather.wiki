# Raspberry Pi

## Parts List
* Raspberry Pi Zero W (Wifi)
* 5v power supply, micro USB
* Micro USB (male) to Full size USB (female) Converter
* Micro SD card 16gb+

## Hardware Configuration

There are two ways to set up the pi for this project: standard, and headless (no monitor or keyboard/mouse). The headless version is mildly tricky, and I don't want to leave you trouble shooting, nor do I want to rewrite what other tutorials have written. Instead we'll use the native setup features that come with the OS, then trim the setup back to a headless form. You'll need access to keyboard/mouse via a USB hub, an HDMI adapter (big to mini), and a 5v power source (all the are parts contained in the more complete starter kits). 

The sensors are being controlled by the Arduino, and the Raspi is using the Arduino as a serial device, so once setup is complete, power and usb are the only hardware needed for the pi (other than its Micro SD card).

## Software Configuration

### Operating System
While you can use most any linux distro for this, I chose the default 32-bit Debian with Raspberry Pi Desktop. As briefly mentioned in the Hardware Configuration section, this lets us vantage the GUI for an easy set up. Find `.zip` files of available OS images here: https://www.raspberrypi.org/downloads/raspbian/

Download/Imager/etc, and write the image to your Micro SD card.

#### On First Startup:

1. Eject the SD Card from your host machine, put it into the raspberry pi, and boot it up.  It will undergo one or more reboots as it resizes the file system and makes it's first auto configuration.  
2. Once the desktop loads (for the first time only), use the automated menu to configure country, timezone, keyboard, change password, set screen size, WiFi network login, and OS software updates. Note that the software updates will take 10 minutes or more (be patient with this tiny pi). 
3. Open the Raspberry Menu in the upper left corner of your screen, go to Preferences, and select Raspberry Pi Configuration. Apply the following settings:  
  * System Tab  
    * Boot: To CLI  
    * Network at Boot: Wait for network  
    * Splash screen: Disable  
  * Interfaces  
    * SSH: Enable
    * Serial Port: Enable  
4. Reboot

##### Note: sometimes it takes a couple reboots, and a couple times setting boot to CLI for it to... "stick." Once it is booting to the CLI, running `startx` at any prompt will start the Desktop GUI.

#### Configure SSH Server:

On boot to the CLI, if you look up a few lines on the screen, the IP address will be revealed.

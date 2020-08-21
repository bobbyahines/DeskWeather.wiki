# Raspberry Pi

## Parts List
* Raspberry Pi Zero W (Wifi)
* Pi Zero W Basic Starter Kit:
  * 5v, 2.5A micro USB power supply
  * Micro USB OTG Cable
  * USB Hub
  * Micro HDMI cable
  * Micro SD card 16gb+
* Monitor, keyboard, and mouse.

## Hardware Configuration

The sensors will be controlled by the Arduino, and the Raspberry Pi will use the Arduino as a serial device. Once setup is complete, power and a serial communication cable are the only hardware needed for the pi (other than its Micro SD card). For prototyping, plug in the Pi as a tiny PC, complete with monitor, keyboard, and mouse.

## Software Configuration

### Operating System
While you can use most any linux distro for this, I chose the default 32-bit Debian with Raspberry Pi Desktop. This lets us vantage the GUI for an easy set up, then later we can scale back the OS for "headless" use. Find `.zip` files of available OS images here: https://www.raspberrypi.org/downloads/raspbian/. Download/Imager/etc, and write the image to your Micro SD card.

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

### Arduino IDE

We install the arduino IDE onto the Pi so that it can act as an Arduino programmer over the Serial USB cable. On a current version Pi 4 we could just `apt install arduino`, but that package is only compatible with ARMv7 while the Raspi Zero is ARMv6. So a manual install it is: 

1. Go to https://www.arduino.cc/en/Main/Software and download the Linux ARM 32 bits version.
2. Decompress the to your `/home/pi` directory.
3. Enter its directory folder, and run `./install.sh`.
4. Next run `./arduino-linux-setup.sh`.
5. Start the ArduinoIDE. A desktop icon will have been placed for convenience.

Note: Errors are sometimes thrown during these installs. Frankly, I ignore them. I've never had one rise to the point of corrupting the installs.

6. With the IDE running, open the `Tools` menu and select `Manage Libraries...`.
7. Once the list finishes updating, filter by the phrase `Adafruit`.
8. Install the libraries for:
  * `Adafruit Unified Sensor`, by Adafruit
  * `DHT sensor library`, by Adafruit
  * `ArduinoJson`, by Benoit Blanchon

# Arduino

The following notes list the set up I used to complete the prototyping for this project. There are many different ways to skin this proverbial cat, so other shields, boards, and sensors may be substituted here when the libraries are compatible. 

***

## Parts List

### Arduino:
* Arduino Uno Rev 3
* Serial USB cable

### Shield:
* I/O Expansion Shield v7.1 (DFRobot)

### Sensors:
* DHT11 Temp/Humidity v2 (DFRobot)
* ML8511 UV Sensor v1 (DFRobot)
* SEN0114 Moisture Sensor v2 (DFRobot)

***

## Hardware Configuration

### Uno
Plug in the serial USB cable, and orientate the board with the cable pointed toward you.

### I/O Expansion Shield
Orientate the shield so that the big green wire terminals are at the "bottom". Then, carefully stack the shield on to the headers of the Uno.

### Sensors

#### DHT11 Temp/Humidity Sensor
Connect to Digital Port 2 on expansion board.

#### ML8511 UV Sensor
Connect to Analog Port 0 (zero).

#### SEN0114 Moisture Sensor
Connect to Analog Port 1 (one).

***

## Software Configuration

The ATMega328P chip on the Uno already contains its boot instructions, and is awaiting operational instructions to be loaded via the serial cable.
# The Arduino App

https://github.com/bobbyahines/DeskWeather/blob/master/SensorReader.ino

## Installing

To install this bit of C++ code to the Arduino, just copy paste it into the Arduino IDE, and click the upload button. If you followed the Device Setup sections carefully, it should load without error. 

## Testing

To see if the Arduino is streaming information over the serial USB cable, select the `Tools > Serial Monitor`, and be sure it is set to `9600 baud`. The monitor should reveal repeated readings from the sensors, reported as a json object.
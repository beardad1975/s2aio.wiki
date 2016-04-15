![](https://github.com/MrYsLab/s2aio/blob/master/images/examples/sonarWiring.png)

The diagram above shows how to wire an HC-SR04 Ultrasonic Ranging Sensor device for use with s2aio.

The trigger and echo pins are wired together and a single wire is connected to an Arduino digital input. The diagram above uses pin 12.

The pin is enabled using the Digital Pin Configuration block, selecting Sonar mode. Sonar data is monitored using using a Read Digital block.

[FirmataPlus](https://github.com/MrYsLab/pymata-aio/wiki/Uploading-FirmataPlus-to-Arduino)  must be uploaded to the Arduino, for this feature to work.


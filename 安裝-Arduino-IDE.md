從 [Arduino 網站](https://www.arduino.cc/en/Main/Software)下載最新的Arduino IDE

在安裝過程，你會看到一個安裝USB序列通訊的驅動程式。請記得要安裝這個驅動程式。

在安裝完成後，用USB線，將你的Arduino連接上電腦。

打開 Arduino IDE，從**工具** 選單，依你的情形選擇 **板子** 類型和 **序列埠**。

接著，從 **檔案/範例/01.Basics** 選單，選擇**Blink**草稿，並上傳到Arduino，這個動作用來確認是否可以與Arduino進行通訊。

For Linux users, if you are having trouble upload the sketch, you may have to add yourself to the _dialout_ group. To do this, open a terminal window and type:

sudo usermod -a -G dialout YOUR_USER_NAME

Log out of linux and log back in, then open the IDE and verify that you can upload the Blink sketch.

Once that is successful, upload StandardFirmata (supplied with the Arduino IDE) or FirmataPlus. Instructions to load FirmataPlus can be found [here](https://github.com/MrYsLab/pymata-aio/wiki/Uploading-FirmataPlus-to-Arduino). To use either the sonar or tone features of s2aio, FirmataPlus is required to be uploaded to the Arduino.
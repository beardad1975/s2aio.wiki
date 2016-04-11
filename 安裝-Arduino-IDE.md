從 [Arduino 網站](https://www.arduino.cc/en/Main/Software)下載最新的Arduino IDE

在安裝過程，你會看到一個安裝USB序列通訊的驅動程式。請記得要安裝這個驅動程式。

在安裝完成後，用USB線，將你的Arduino連接上電腦。

打開 Arduino IDE，從**工具** 選單，依你的情形選擇 **板子** 類型和 **序列埠**。

接著，從 **檔案/範例/01.Basics** 選單，選擇**Blink**草稿，並上傳到Arduino，這個動作用來確認是否可以與Arduino進行通訊。

如果你是Linux的使用者，而且無法做上傳動作，你可能要將你的使用者帳號加入_dialout_ 群組。做法是把開終端機視窗，然後輸入以下命令

sudo usermod -a -G dialout YOUR_USER_NAME

登出後，再登入一次。打開Arduino IDE並確認是可否可以上傳Blink。

當你成功完成以上動作後，就可以上傳韌體StandardFirmata (Arduino IDE己內附)或者是FirmataPlus。[這裡](https://github.com/beardad1975/pymata-aio/wiki/Uploading-FirmataPlus-to-Arduino)有上傳FirmataPlus韌體的教學。如果要使用s2aio的「超音波」或「音調」功能，你必須要上傳FirmataPlus韌體。
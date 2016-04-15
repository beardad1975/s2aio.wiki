**_FirmataPlus_** 是StandardFirmata一個自訂的強化版本，包含在pymata-aio的套件中。
支援以下功能：

1. HC-SR04 超音波距離感測器
1. 旋轉編碼器(Rotary Encoder)
1. 支援步進馬達
1. 產生壓電式蜂鳴器音調


它是在一個壓縮檔內(zip)。如果從Github下載pyamta_aio並且解壓縮，在FirmataPlus資料夾裡會有個libraries.zip。你也可以直接在[這裡](https://github.com/beardad1975/pymata-aio/blob/master/FirmataPlus/libraries.zip)下載。點選"view raw" 按鈕就可以下載

打開Arduino IDE，選擇[檔案/偏好設定]來確認你的_sketchbook(草稿碼簿)_位置。 

![](https://github.com/beardad1975/pymata-aio/blob/master/documentation/images/arduinoSketchDir.png)

確認好就可以關掉Arduino IDE，把libraries.zip檔解壓縮到sketchbook所在的資料夾。

重新啟動Arduino IDE，點選[檔案/範例/FirmataPlus/FiramataPlus]，然後上傳到你的Arduino。


![standardfirmata](https://mryslab.github.io/pymata-aio/documentation/images/firmataplus.png)
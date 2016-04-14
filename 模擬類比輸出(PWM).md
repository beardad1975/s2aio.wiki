![](https://github.com/beardad1975/s2aio/blob/master/images/blocks/analogWrite.png)

這個積木的功能是設定模擬類比輸出(PWM)的腳位。

需要輸入腳位號碼或PWM值(0到255)。

請特別注意：在設定腳位時，其他腳位的音調或超音波操作，有可能會影響設定腳位的PWM。音調模式會影響腳位3和11的PWM輸出(非Meag板)。在非Mega板, 伺服機設定會影響腳位9和10的PWM功能。在Mega板上 ，它會影響腳位10和11的PWM功能。
 
###除錯工具回傳值
| 名稱 | 說明 |
|  -------------- |  ------------ |
| 0 | 沒有錯誤 |
| 4-1 | 指定的腳位號碼不是一個整數值The pin number specified is not an integer value |
| 4-2 | 指定腳位號碼的不是合理的值 |
| 4-3 | 指定腳位並沒有設定為PWM模式 |
| 4-4 | PWM的值必需為整數值 |
| 4-5 | PWM的值必需在0到255的範圍內 |

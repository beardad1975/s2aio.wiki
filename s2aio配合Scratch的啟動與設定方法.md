## 啟動s2aio
只要在命令列(或命令列視窗)輸入
**s2aio**

會自動啟動Scratch，而且預設的英文程式積木會被安裝在Scratch的**更多積木**中。 

## 命令列參數選項

可以使用下面的參數選項，來改變s2aio的啟動設定。
```
usage: s2aio [-h] [-c CLIENT] [-l LANGUAGE] [-p COMPORT] [-b BASE_PATH] [-v]

optional arguments:
  -h, --help    show this help message and exit(顯示說明文字並離開程式)
  -c CLIENT     default = scratch [scratch | snap | no_client] (預設scratch，如果用的參數是-c no_client則不會開啟其他程式)
  -l LANGUAGE   1=English(default) 2=Chinese(zh-CN) 3=Chinese(zh-TW)  (此參數要配合上一個，如果是-l 3，會開啟中文積木範例檔)
                4=Dutch(NL) 5=French(FR) 6=German(DE) 7=Greek(GR) 8=Korean(KO)
                9=Italian(IT) 10=Portuguese(PT) 11=Spanish(ES)
  -p COMPORT    Arduino COM port - e.g. /dev/ttyACMO or COM3 (如果Arduino的連接埠com3，則用-p com3)
  -b BASE_PATH  Python File Path - e.g. /usr/local/lib/python3.5/dist-
                packages/s2aio (設定python程式路徑)
  -v            Print version and Python path (印出版本與python程式路徑)
```
### CLIENT 客戶端參數選項
預設的客戶端程式是 **Scratch**。
如果你不想讓s2aio啟動Scratch，請用 no_client 的參數選項。(用法： -c no_client) 

注意：如果你有設定客戶端參數選項設為Scratch，s2aio會自動檢查Scratch是否有關閉，如果Scratch關閉了，s2aio在2秒內就會關閉。如果你不想要這個機制，請把定客戶端參數選項設為no_client。

### LANGUAGE 語言參數選項
在預設狀況下，開啟Scratch客戶端程式，會自動匯入s2aio英文積木。要讓Scratch自動開啟別的語言積木，要用language參數選項。請依上方說明選擇你要的語言。

比如說，要讓s2aio自動開啟Scratch並匯入中文積木，你要用下列的方法啟動s2aio：

`
s2aio -l 3
`

請注意選項中的'l'是小寫L，並不是數字1。

如果你想要把預設語言改成英文以外的語言，請看下面的**_"改變s2aio的啟動預設設定"_**
### COMPORT 序列埠參數選項
s2aio會自動偵測Arduino的序列連接埠。如果你想要手動設定連接埠號碼，就可以用此參數選項。
比如說要讓s2aio使用COM23，可以輸入：

`s2aio -p COM23`

### BASE_PATH 路徑參數選項
s2aio會自動偵測相關的函式庫是否已經由pip安裝。如果要改變相關的路衡，可以使用這個選項。
範例:

`s2aio -b /usr/local/lib/python3.5/dist-packages/s2aio`

### VERSION 版本參數選項
參數選項 -v 會印出s2aio的版本號碼和s2aio函式庫的python路徑。
```
~$ s2aio -v

s2aio version 1.4 - 16 Nov 2015
Python path = /usr/local/lib/python3.5/dist-packages/s2aio
```

##改變s2aio的啟動預設設定
s2aio函式庫裡有個**configuration**的資料夾，裡面有個檔案是 **configuration.cfg**。利用s2aio -v中所顯示的路徑，就可以從裡面找到。

在你更改這個檔案之前，強烈建議你先做個備份。

### 改變預設的啟動語言。
如果要依變預設的語文為中文，請將下列這行

`scratch_language = 1`

改成 
`scratch_language = 3`

(或是你要的語言代號)
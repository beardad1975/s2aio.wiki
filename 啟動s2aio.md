s2aio的命令有以下的參數選項：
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

**IMPORTANT NOTE:** The **language** option is only available for Scratch clients.

For details on starting s2aio for Scratch click [here](https://github.com/MrYsLab/s2aio/wiki/Starting-And-Customizing-s2aio-for-Scratch).

For details on starting s2aio for Snap! click [here]
(https://github.com/MrYsLab/s2aio/wiki/Starting-And-Customizing-s2aio-for-Snap!).

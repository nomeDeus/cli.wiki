# **事前準備**
以 Python 執行 Server  
  
    python __init__.py  

### **使用**
以 python 執行 CLI.py 並使用參數  
  
    python CLI.py <argument> <param>  

### **參數列表**
+ `-h, --help` - 顯示此列表
+ `-addr, --address` - 設定IP位址
+ `-p, --project` - 設定專案名稱
+ `-a, --apk` - 附帶主程式
+ `-t, --test-apk` - 附帶測試腳本
+ `-s, --status` - 顯示裝置狀態

### **條件**
+ `-os` - 設定Andoird版本條件
+ `-api` - 設定API Level條件
+ `-devicetype` - 設定裝置種類條件
+ `-display` - 設定螢幕大小條件
+ `-arch` - 設定處理器條件

### 查詢指令功能
  
|     param     |
| :-----------  |
| -h  --help    |
  
EX :  
  
    python CLI.py -h
  
### 更改Server的IP位置
  
|     param     |
| :-----------  |
|-addr --address|
  
EX :  
  
    python CLI.py --address 127.0.0.1:5000
**備註:**  
IP預設為 127.0.0.1:5000
  
### 測試專案 / apk檔 / test_apk檔
  
|     param     |
| :-----------  |
| -p --project  |
| -a --apk      |
| -t --test-apk |
  
EX :  
  
    python CLI.py --project story3 --apk app-mock-debug.apk --test-apk app-mock-debug-androidTest.apk
**如果不使用 `--apk`、 `--test-apk`參數的話將直接進行測試**  
  
- **Server端已有apk和test_apk檔案時**  
![test_with_apk](https://i.imgur.com/sxzKnq4.png)  
  
- **Server端未有apk和test_apk檔案時**  
![test_no_apk](https://i.imgur.com/lFegtjr.png)  
  
### 加入條件
  
|     param     |
| :-----------  |
| -os           |
| -api          |
| -devicetype   |
| -display      |
| -arch         |

EX :  
  
    python CLI.py -project newstory -os 6.0 7.0 -display 640 -devicetype Smartphone -apk app-mock-debug.apk -test-apk app-mock-debug-androidTest.apk  
  
**備註:**  
**1. 條件參數後面允許多個條件 (如: -os 4.0 5.0 6.0 7.0)**  
**2. 沒有用到的條件參數可以不用輸入**  
  
### 查詢裝置狀態
  
|     param     |
| :------------ |
| -s --status   |
  
EX :  
  
    python CLI.py --status
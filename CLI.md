# **事前準備**
### Python 執行 Server  
  
    python __init__.py  

# **使用**
### python 執行 CLI.py 並使用參數  
  
    python CLI.py <argument> <param>  

### 查詢指令功能
  
|     param     |
| :-----------  |
| -h  --help    |
  
EX :  
  
    python CLI.py -h
  
### 設定IP位址
  
|     param     |
| :-----------  |
|-addr --address|
  
EX :
   
    python CLI.py --address 192.168.1.1:5000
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
# 如何使用
### 先以 Python 執行 Server
    python __init__.py  
### 再以 python 執行 CLI.py 並夾帶參數
    python CLI.py <argument> <param>  

+ 查詢指令功能
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -h  --help    |                    |
  
EX :  
  
    python CLI.py -h
  
+ 更改Server的IP位置
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -address      | IP                 |
  
EX :  
  
    python CLI.py -address 127.0.0.1:5000
  
+ 測試專案 / apk檔 / test_apk檔
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -project      | test project name  |
| -apk          | apk_file           |
| -test-apk     | apk_test_file      |
  
EX :  
  
    python CLI.py -project story3 -apk app-mock-debug.apk -test-apk app-mock-debug-androidTest.apk
**如果不帶 `-apk`和 `-test-apk`參數的話將直接進行測試**  
  
- _Server端已有apk和test_apk檔案時_  
![test_with_apk](https://i.imgur.com/sxzKnq4.png)  
  
- _Server端未有apk和test_apk檔案時_  
![test_no_apk](https://i.imgur.com/lFegtjr.png)  
  
+ 加入條件
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -os           | Android release    |
| -api          | API Level          |
| -devicetype   | Board Specification|
| -display      | Density            |
| -arch         | CPU                |

EX :  
  
    python CLI.py -project newstory -os 6.0 7.0 -display 640 -devicetype Smartphone -apk app-mock-debug.apk -test-apk app-mock-debug-androidTest.apk  
  
P.S.:
1. 條件參數後面允許多個條件 (如: -os 4.0 5.0 6.0 7.0)  
2. 沒有用到的條件參數可以不用輸入  
  
+ 查詢裝置狀態
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -status       |                    |
  
EX :  
  
    python CLI.py -status
  
+ 顯示方式 (不輸入為預設)
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -v  --verbose |                    |
  
EX :  
  
    python CLI.py -project newstory -os 6.0 7.0 -display 640 -devicetype Smartphone -apk app-mock-debug.apk -test-apk app-mock-debug-androidTest.apk -v

- _預設_  
![show_default](https://i.imgur.com/3UE1Z9j.png)  
  
- _-v, --verbose_  
![show_verbose](https://i.imgur.com/b617ZmD.png)
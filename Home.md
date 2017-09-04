Welcome to the nomeDeus wiki!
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
  
格式:  
>python CLI.py -address <IP>
  
EX :  
  
    python CLI.py -address 127.0.0.1:5000
  
+ 測試專案 / apk檔 / test_apk檔
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -project      | test project name  |
| -apk          | apk_file           |
| -test-apk     | apk_test_file      |
  
格式:  
>python CLI.py -project <test_project_name> -apk <apk_file> -test-apk <apk_test_file>
  
EX :  
  
    python CLI.py -project story3 -apk app-mock-debug.apk -test-apk app-mock-debug-androidTest.apk
>- 如果不帶 `-apk`和 `-test-apk`參數的話將直接進行測試  
  
- Server端已有apk和test_apk檔案時  
![test_with_apk](https://i.imgur.com/sxzKnq4.png)  
  
- Server端未有apk和test_apk檔案時  
![test_no_apk](https://i.imgur.com/lFegtjr.png)  
  
+ 加入條件
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -os           | Android release    |
| -api          | API Level          |
| -devicetype   | Board Specification|
| -display      | Density            |
| -arch         | CPU                |
  
格式:  
>`python CLI.py <argument 1> <param 1> <param 2> ... <param n> <argument n> <param 1> <param 2> ... <param n>`  

EX :  
  
    python CLI.py -project newstory -os 6.0 7.0 -display 640 -devicetype Smartphone -apk app-mock-debug.apk -test-apk app-mock-debug-androidTest.apk  
  
>- 條件參數後面允許多個條件  
>- 沒有用到的條件參數可以不用輸入
  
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

- 預設  
![show_default](https://i.imgur.com/3UE1Z9j.png)  
  
- -v, --verbose:  
![show_verbose](https://i.imgur.com/b617ZmD.png)
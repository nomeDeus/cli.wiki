# 如何使用
### python 執行 CLI.py
    python CLI.py  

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
  
+ 查詢裝置狀態
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -status       |                    |
  
EX :  
  
    python CLI.py -status
  
+ 顯示方式 (不輸入為預設)
  
|    argument   |       param        | 
| :------------ |:-------------------|
| -q  --quiet   |                    |
| -v  --verbose |                    |
  
EX :  
  
    python CLI.py -project newstory -os 6.0 7.0 -display 640 -devicetype Smartphone -apk app-mock-debug.apk -test-apk app-mock-debug-androidTest.apk -v

# [查看端口占用以及使用情况](https://jingyan.baidu.com/article/ab0b56306d5190c15afa7d21.html)
+ netstat -an: 被打开端口的列表
+ netstat -ano: 端口占用情况
+ netstat -ano | findstr "80": 查看单个端口占用
+ tasklist | findstr "680"： 查看端口被那个应用占用

# 文件路径过长
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" ` -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
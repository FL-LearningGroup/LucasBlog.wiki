# Windows自带工具
+ PerfMon.exe: 性能计数器
  + 监视CLR垃圾回收器: 点击 + 按钮，选择".NET CLR Memory".

# [查看端口占用以及使用情况](https://jingyan.baidu.com/article/ab0b56306d5190c15afa7d21.html)
+ netstat -an: 被打开端口的列表
+ netstat -ano: 端口占用情况
+ netstat -ano | findstr "80": 查看单个端口占用
+ tasklist | findstr "680"： 查看端口被那个应用占用
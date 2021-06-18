# [CPU BIOS DOS](https://cloud.tencent.com/developer/article/1740930)
+ **CPU**: PC加电后，CS寄存器初始化为0xF000，IP寄存器初始化为0xFFF0，所以CPU要执行的第一条指令的地址为CS:IP=0xF000:0XFFF0（Segment:Offset 表示）=0xFFFF0（Linear表示）。这个地址位于被固化EPROM中，指令是一个长跳转指令JMP   F000:E05B。这样就开启了BIOS的执行过程。
+ **BIOS**做完计算机硬件自检和初始化后，会选择一个启动设备（例如软盘、硬盘、光盘等），并且读取该设备的第一扇区(即主引导扇区或启动扇区)到内存一个特定的地址0x7c00处，然后CPU控制权会转移到那个地址继续执行。至此BIOS的初始化工作做完了。
+ **CPU**的控制权交到了 0x7C00, 如果我们把操作系统放到磁盘或光盘，接下来就可以加载DOS到内存，执行我们的操作系统了。
# CLR
What: .NET的公共语言运行时， 
Why： 核心功能:**内存管理，程序集加载， 异常处理，线程同步**。CLR是面向language compiler。不关心编程语言。
只有编程语言的编译器是面向CLR,既可以生成IL.

# 托管模块
编译器最终会生成托管模块， 托管模块是标准的windows可移植执行体PE32/32+ file(.exe, .dll)。

编译器默认将托管模块转换成程序集。

**托管模块内容**
+ PE32/32+  头文件
+ CLR 头文件
+ 元数据
  - 定义表： 定义的类型
  - 引用表： 引用的类型
  - 清单表:  内容清单，自描述
+ IL

# Assembly
What: 是一个或多类型定义及资源的集合。

Why: 是版本管控，重用，安全的单元。

程序集由清单和托管模块组成:
+ 清单： 描述了程序集包含的内存

![WindowsLoad.NetProgram](https://github.com/FL-LearningGroup/LucasBlog/blob/main/window-load-.netprogram.JPG)

# 程序集部署
分为私有部署，和共有部署

## 私有部署
部署在应用程序根目录下

## 共有部署
部署在共享的地方。包括指定共享的文件夹，网络上(使用codebase指定文件下载路径)。共有部署必须使用强命名assembly.使用密匙。

# 程序集管理
+ *.exe类型： 在*.exe同目录下创建*.exe.config xml文件。
+ *.dll类型: 在*.dll同目录下创建*.config xml文件。

# 创建强命名Assembly并安装到GAC
## 密钥
+ 生成公匙及私匙
  - sn.exe -k MyKey.snk

+ 生成PublicKey
  - sn.exe -p MyKey.snk MyKey.PublicKey sha256

+ 显示PublicKey
  - sn.exe -tp MyKey.PublicKey

## 创建强命名程序集
+ csc.exe /keyfile:MyKey.snk Program.cs

## 安装，卸载到GAC
+ gacutil.exe /i .\Program.dll
+ gacutil.exe /u Program.dll

**必须使用工具(gacutil.exe), 不能手动copy.**

将程序集安装到GAC破坏了一个基本目标: 及简单**安装。备份，还原，移动和卸载**应用程序。所以建议使用私有部署。
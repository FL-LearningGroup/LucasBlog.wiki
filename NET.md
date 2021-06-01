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

## 按照到GAC
+ gacutil.exe /i .\Program.dll

**必须使用工具(gacutil.exe), 不能手动copy.**

将程序集安装到GAC破坏了一个基本目标: 及简单安装。备份，还原，移动和卸载应用程序。所有建议使用私有部署。
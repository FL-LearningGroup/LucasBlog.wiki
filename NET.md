# 密钥
+ 生成公匙及私匙
  - sn.exe -k MyKey.snk

+ 生成PublicKey
  - sn.exe -p MyKey.snk MyKey.PublicKey sha256

+ 显示PublicKey
  - sn.exe -tp MyKey.PublicKey
# 重命名文件(大小写的区别)

解决方案：

1. 用git执行下列命令，设置本地git环境识别大小写。

  + $ git config core.ignorecase false

2. 修改文件夹名称为小驼峰searchFilter；

3. 运行下面命令删除原来缓存的大驼峰SearchFilter文件夹；

  + $ git rm --cached src/pages/base/demo/SearchFilter -r
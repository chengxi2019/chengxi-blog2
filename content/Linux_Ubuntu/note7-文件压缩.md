---
title: note7-文件压缩
created: 2026-12-30 11:15:56
tags: 
  - tar
  - gzip
  - bz2
---

### tar打包&压缩文件
tar 打包文件，也可使用指定的压缩方式压缩文件  
基础格式：  
``` bash
tar -cvf 新增压缩包名.tar 被压缩文件      #打包文件
tar -tf 压缩包名      #查看压缩包内容
tar -xvf 压缩包名     #解压
tar -xvf 压缩包名 -C /路径     #解压至指定位置
```

例如：`tar -cvf aa.tar aa.txt`压缩文件  
`tar -xvf aa.tar`解压  

>附：解压路径为空时默认解压至当前终端所在目录  
>-C必须为大写  
>-cvf与-xvf仅为打包而不压缩，压缩需gzip或bzip配合  

### 使用压缩算法进行压缩
在ubunut桌面版中gzip一般默认已安装  
而bz2可能没有安装  
**gzip**
``` bash
tar -czvf 新增压缩包.tar.gz 被压缩文件    #压缩
tar -xzvf 新增压缩包.gz     #解压
```

**bz2**
``` bash
tar -cjvf 新增压缩包.tar.bz2 被压缩文件   #压缩
tar -xjvf 新增压缩包.bz2    #解压
```

怎么记：  
gz与bj
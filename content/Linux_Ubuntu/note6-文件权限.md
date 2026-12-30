---
title: note6-文件权限与压缩
created: 2026-10-18 20:40:46
tags:
    - chmod
    - chown
    - tar
---
## 权限管理

### 查看文件权限
使用`ls -l`查看文件目前的权限  
这里顺带认识一下`ls -l`命令的组成：  
``` bash
-rw-r--r-- 1 ubuntu ubuntu 398 Sep 11 19:32 aa.txt
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 11 12:43 Project
```
`文件类型文件权限 链接数 所有者 所属组 文件大小 修改时间 文件名`  
附注：文件类型`-`开头的是普通文件,`d`开头的是文件夹,`l`开头的是链接文件(快捷方式)  
### 权限类型说明
| 符号 | 含义 | 数字法 |
| :--- | :--- | ---: |
| r | 读 | 4 |
| w | 写(修改) | 2 |
| x | 执行 | 1 |
| - | 无权限 | 0|
此4项为常用的，记忆这4项即可  

### 数字法拓展
| 数字 | 含义 |
| :---| ---: |
| 7 |   全权限(读取，修改，执行)  |
| 6 |   读取与修改  |
| 5 |   读取与执行  |
| 3 |   修改与执行  |
| 2 |   修改(不常见)  |
| 1 |   执行    |
| 0 |   没有权限    |
这些是由基础的rwx421衍生而来  

### chmod更改权限基本语法：
chmod改除了自己的文件以外的文件时需使用sudo  
格式：`chmod [u/g/o/a][+/-/=][rwx] 文件名`  
例：`sudo chmod g+w aa.txt`  

附注：同时更改多个权限时使用`,`隔开各个权限例如:`sudo chmod u+rwx,g+x aa.txt`  

### 用户类型说明
| 符号 | 含义 |
| :--- | ---: |
| u | 所有者(user) |
| g | 组用户(group) |
| o | 其他用户(others) |
| a | 所有用户(all) |

### 常用示例
 
``` bash
为所有用户增加所有权限：
chmod a+rwx filename

为其他用户减少写、执行权限：
chmod o-wx filename

数字方式设置权限（755）：
chmod 755 filename  

755 表示：所有者拥有全部权限（rwx），组用户和其他用户拥有读与执行权限（r-x）
```
>755是最常用的，记忆


### chown更改文件所有者（权限）
需要使用sudo配合  
`chmod 被给予者 文件名`  
或：`chmod 被给予者:被给予者组 文件名`  

``` bash
chown ubuntu aa.txt
将文件aa.c归属于ubuntu

chown root:root aa.txt
将文件aa.c归属于超级用户组
```
root也就是超级用户
也可同时更改文件拥有者与所属组  
`chown ubuntu:root aa.txt`
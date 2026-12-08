---
title: note12-8共享文件夹
created: 2026-12-08 15:36:08
tags: 
  - Samba
---

### 方法一：Vmware共享文件夹

- **WIN**:前往：虚拟机/虚拟机设置/选项/共享文件夹  
选择添加文件夹  

- **Ubuntu**:前往共享文件夹默认路径：`计算机/mnt/hgfs`  
在此处查看共享的文件夹  
>仅适用于本机本地分享，无需用户名及密码  

### 方法二：Winscp网络连接

WinSCP中选择新建对话：
文件协议选择：`SFTP`  
主机名：Ubuntu的IP地址  
端口号：22  
用户名：`Ubuntu`  
密码：`password`  
>如你所见，本质SSH  

### 方法三Samba服务器
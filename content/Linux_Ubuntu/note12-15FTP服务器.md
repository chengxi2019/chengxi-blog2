---
title: note12-15FTP服务器
created: 2026-12-15 23:12:59
tags: 
---

## FTP服务器
需要更改配置文件，占用21端口以及随机高位端口，需要额外创建ftp用户  

### 创建FTP服务器
严格按照步骤进行：

- 检查vsftpd服务是否安装: 
``` bash 
apt list --installed | grep vsftpd
sudo systemctl status vsftpd
ps -ef | grep vsftpd
```
注意：使用`ps -ef`时可能会查到`grep --color=auto vsftpd`查询命令本身部分，这不是真正的`vdftpd`注意分辨  

- 创建工作文件夹,并更改权限
``` bash
sudo mkdir /srv/ftp
sudo mkdir /srv/ftp/upload
sudo mkdir /srv/ftp/download
sudo chmod 777 /srv/ftp/upload
sudo chmod 755 /srv/ftp/download
```
- 更改配置文件:  
`sudo nano /etc/vsftpd.conf`,也可使用gedit打开`sudo gedit /etc/vsftpd.conf`  
在配置文件末尾加上：   
``` bash
anonymous_enable=NO
local_enable=YES
write_enable=YES
pasv_min_port=40000
pasv_max_port=50000
```

- 添加FTP用户：
`sudo useradd -d /srv/ftp ftpuser`如遇文件夹已存在提示将`-d`改为`-m`  
`sudo passwd ftpuser`随后输入密码  

- 重启服务：
`sudo systemctl restart vsftpd`  

### 使用FTP服务
在其他终端地址栏(文件资源管理器)中输入`ftp://IP地址`  
输入创建的FTP用户及密码
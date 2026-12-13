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

### 方法三：samba服务
又一种局域网内共享文件与打印机的通信协议  
与SSH不同的是，samba不仅需要系统用户还需要单独添加samba用户  
samba相关端口：139 445  


### 安装并部署samba服务
严格按照步骤执行命令：  

- 前置：检查samba服务`sudo systemctl status smbd`  
观察到为active即可  
如未安装，则执行指令安装：`sudo apt install samba samba-common`  


- 1建立共享文件夹
``` bash
mkdir samba_share   #建立共享文件夹
chmod 755 samba_share   #更改文件夹权限为755
chown -R 用户名 samba_share #更改文件夹所有者为ubuntu
```  
也可在图形界面中创建，保证文件夹存在即可  

- 2更改配置文件  
打开配置文件:(可用gedit或nano打开)  
`sudo gedit /etc/samba/smb.conf`  

在末尾加上：
``` bash
[SambaShare]
path = /home/用户名/samba_share
browsable = yes
writable = yes
read only = no
guest ok = no
valid users = 用户名
create mask = 0755
directory mask = 0755
```

- 3加入samba用户并重启服务

加入用户：`sudo smbpasswd -a 用户名`  
随后会要求输入用户密码  
重启服务：`sudo systemctl restart smbd`  
`sudo systemctl restart nmbd`

防火墙放行：`sudo ufw allow samba`

完成部署  

### 使用samba服务

在同一局域网内其他设备地址栏中输入ubuntu的IP地址  
例如：`\\10.100.5.183`  
随后打开出现的文件夹并输入samba用户名及密码  
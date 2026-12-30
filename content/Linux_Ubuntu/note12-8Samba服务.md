---
title: note12-8Samba服务
created: 2026-12-30 09:56:21
tags:
  - Samba
  - smbd
  - smb.conf
---

## Samba服务
局域网内共享文件与打印机的通信协议  
与SSH不同的是，Samba需要单独将系统用户添加为Samba用户才能使用服务  
Samba服务的进程名：`smbd`  
Samba相关端口：139 445  

### 安装并部署Samba服务
严格按照步骤执行命令：  

**前置：**检查Samba服务`apt list --installed | grep smbd`查看已安装程序列表  
或`sudo systemctl status smbd`观察到为服务状态为active  
  
如未安装，则执行指令安装：`sudo apt install samba samba-common`  

**1建立共享文件夹**
``` bash
mkdir Samba_share   #建立共享文件夹
chmod 755 Samba_share   #更改文件夹权限为755
chown -R 用户名 Samba_share #更改文件夹所有者为实际用户名
```  
也可在图形界面中创建，保证文件夹存在即可  

**2更改配置文件**  
打开配置文件:(可用gedit或nano打开)  
`sudo gedit /etc/samba/smb.conf`  

在末尾加上：
``` bash
[SambaShare]
path = 第一步建立的共享文件夹
browsable = yes
writable = yes
read only = no
guest ok = no
valid users = 被允许使用服务的Samba用户名
create mask = 0755
directory mask = 0755
```

**3加入Samba用户并重启服务**
加入用户：`sudo smbpasswd -a 用户名`  
随后会要求输入Samba用户密码  

重启服务并且防火墙放行：  
`sudo systemctl restart smbd`  
`sudo systemctl restart nmbd`  
`sudo ufw allow samba`  

完成部署  

### 使用Samba服务

在同一局域网内其他设备地址栏中输入ubuntu的IP地址,例如：`\\10.100.5.183`  
随后打开出现的文件夹并输入Samba用户名及密码  

此外，如果觉得更改配置文件繁琐，一下是能够运行的起来的最简格式  
``` bash
[SambaShare]
path = /共享文件夹路径
writable = yes
valid users = 被允许使用服务的Samba用户名
```

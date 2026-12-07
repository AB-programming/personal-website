---
external: false
title: CentOS中的基本操作
description: CentOS中的基本操作
date: 2026-12-07
---

## CentOS中的防火墙操作

关闭防火墙
```shell
sudo systemctl stop firewalld
```

禁用开机自启
```shell
sudo systemctl disable firewalld
```

启动开机自启
```shell
sudo systemctl enable firewalld
```

启动防火墙
```shell
sudo systemctl start firewalld
```

开启单个服务供外界访问
```shell
# 开放SSH服务（默认端口22）
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload # 更改后需要重载防火墙规则
```

查看当前开放的服务
```shell
firewall-cmd --list-services
```

关闭已开放的服务
```shell
sudo firewall-cmd --remove-service=ssh --permanent
sudo firewall-cmd --reload # 更改后需要重载防火墙规则
```

开启特定端口供外界访问
```shell
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload # 更改后需要重载防火墙规则
```

查看当前已开放的端口
```shell
sudo firewall-cmd --list-ports
```

关闭已开放的端口
```shell
sudo firewall-cmd --remove-port=8080/tcp --permanent
sudo firewall-cmd --reload # 更改后需要重载防火墙规则
```

## CentOS7查找服务

列出系统中所有可用的服务
```shell
systemctl list-unit-files --type=service
```

查看此刻活跃的服务
```shell
systemctl list-unit-files --type=service --state=active
```

查看此刻非运行的服务
```shell
systemctl list-unit-files --type=service --state=inactive
```

查看启动失败的服务
```shell
systemctl list-unit-files --type=service --state=failed
```

搜索相关服务
```shell
# 查看是否有MySQL相关服务
systemctl list-unit-files | grep -i mysql
# 查看是否有nginx/apache
systemctl list-unit-files | grep -E 'nginx|httpd'
```

## CentOS7中没有IPV4解决方案

如果使用的虚拟机Hyper-V执行 `ip addr` 命令时有显示eth0，但没有ipv4地址。

如果eth0的状态不是 `State UP` 说明根本没有被激活，需要手动激活网卡获取IP
可以通过以下命令激活
```shell
sudo ip link set eth0 up
```

检查是否激活
```shell
ip addr show eth0
```

修复自动启动，编辑配置文件
```shell
sudo vi /etc/sysconfig/network-scripts/ifcfg-eth0
```

取保包含
```shell
DEVICE=eth0
BOOTPROTO=dhcp
ONBOOT=yes
TYPE=Ethernet
```

保存后重启下网络服务
```shell
sudo systemctl restart network
```

如果已经激活了还是没有ipv4地址，就需要手动获取ipv4地址
```shell
sudo dhclient eth0
```

## CentOS7的yum新版本迁移

如果执行 `sudo yum install -y wget` 的时候报错：Cannot find a valid baseurl for repo: base/7/x86_64类似错误，这是CentOS 7已于 2024年6月30日正式停止维护（EOL）所导致的典型问题

解决方案如下：
原理是把 `mirror.centos.org` 改为 `vault.centos.org`

1、先备份原有的repo文件
```shell
sudo mkdir -p /etc/yum.repos.d/backup
sudo mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/backup/
```

2、创建新的CentOS-Base.repo（指向vault）
```shell
[base]
name=CentOS-$releasever - Base
baseurl=https://vault.centos.org/7.9.2009/os/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=1

[updates]
name=CentOS-$releasever - Updates
baseurl=https://vault.centos.org/7.9.2009/updates/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=1

[extras]
name=CentOS-$releasever - Extras
baseurl=https://vault.centos.org/7.9.2009/extras/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=1

[centosplus]
name=CentOS-$releasever - Plus
baseurl=https://vault.centos.org/7.9.2009/centosplus/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
enabled=0
```
以上文件放在 `/etc/yum-repos.d/CentOS-Base.repo`

3、清理并生成缓存
```shell
sudo yum clean all
sudo rm -rf /var/cache/yum
sudo yum makecache
```
4、安装wget
```shell
sudo yum install -y wget
```
正常应该是没问题了

可以验证是否修复成功
```shell
yum repolist
```

应该会显示：
```shell
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
repo id                                                                               repo name                                                                       status
base/x86_64                                                                           CentOS-7 - Base                                                                 10,072
extras/x86_64                                                                         CentOS-7 - Extras                                                                  526
mysql-connectors-community/x86_64                                                     MySQL Connectors Community                                                         294
mysql-tools-community/x86_64                                                          MySQL Tools Community                                                              120
mysql80-community/x86_64                                                              MySQL 8.0 Community Server                                                         617
updates/x86_64                                                                        CentOS-7 - Updates                                                               6,173
repolist: 17,802
```

## CentOS7中安装MySQL

1、卸载MariaDB
如果是CentOS7的话，默认安装的是MariaDB，必须先移除，避免冲突
```shell
sudo yum remove -y mariadb-libs
```

2、添加MySQL8官方Yum库
找一个空地方，下载MySQL官方repo RPM包
```shell
wget https://dev.mysql.com/get/mysql80-community-release-el7-11.noarch.rpm
```

3、安装repo包
```shell
sudo rpm -ivh mysql80-community-release-el7-11.noarch.rpm 
```

4、验证是否启用了MySQL8
```shell
yum repolist enabled | grep "mysql.*-community.*"
```
如果看到有类似 `mysql80-community` 是已启用

5、安装MySQL Server
```shell
sudo yum install -y mysql-server
```

6、启动MySQL并设置开机自启
```shell
sudo systemctl start mysqld
sudo systemctl enable mysqld
```

7、获取临时Roots密码
```shell
sudo grep 'temporary password' /var/log/mysqld.log
```

8、运行安全初始化，设置新密码
```shell
sudo mysql_secure_installation
```
会引导设置密码，密码默认需要设置强密码大小写+数字+特殊字符

接下来就可以本地登录，用户进入root后
```shell
SELECT Host, User FROM mysql.user;
```
默认如下：
```shell
+-----------+------------------+
| Host      | User             |
+-----------+------------------+
| localhost | root             |
| localhost | mysql.infoschema |
| localhost | mysql.session    |
| localhost | mysql.sys        |
+-----------+------------------+
```
使用更新命令允许远程使用root登录
```shell
UPDATE mysql.user SET Host = '%' WHERE User = 'root';
FLUSH PRIVILEGES
```





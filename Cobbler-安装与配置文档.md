##Cobbler 安装与配置文档
>   Ver 1.0

###cobbler 安装配置

#### 1.安装环境
* 安装操作系统 CentOS 7.2-x86_64
* 基本系统：1VCPU+2048M 内存+50G（动态）硬盘。
	1. 网络选择：使用网络地址转换（NAT）。 
	2. 软件包选择：Minimal Install。  
* 设置所有节点的主机名和 IP 地址，使用/etc/hosts 做好主机名解析

####2.系统优化

1.设置主机名解析

    [root@linux-node1 ~]# cat /etc/hosts 
    127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 
    ::1 localhost localhost.localdomain localhost6 localhost6.localdomain6 
    192.168.56.11 linux-node1 linux-node1.example.com 
    192.168.56.12 linux-node2 linux-node2.example.com 

2.安装 EPEL 仓库和常用命令

    [root@linux-node1 ~]# rpm -ivh http://mirrors.aliyun.com/epel/epel-release-latest-7.noarch.rpm 
    [root@linux-node1 ~]# yum install -y net-tools vim lrzsz tree screen lsof tcpdump 

3.关闭 NetworkManager 和防火墙

    [root@linux-node1 ~]# systemctl disable firewalld 
    [root@linux-node1 ~]# systemctl disable NetworkManager 

4.关闭并确认 SELinux 处于关闭状态 

    [root@linux-node1 ~]# vim /etc/sysconfig/selinux 
    SELINUX=disabled #修改为 disable 

    setenforce 0

5.更新系统并重启

    [root@linux-node1 ~]# yum update -y && reboot

6.给虚拟机做快照


####3.安装操作###

1.安装阿里云epel源

    rpm -ivh http://mirrors.aliyun.com/epel/epel-release-latest-7.noarch.rpm

2.安装所需软件和服务

    yum install -y httpd dhcp tftp cobbler  cobbler-web pykickstart xinetd


3.配置文件

cobbler.conf 和 cobbler_web.conf

    [root@CentOS7 linux-docs]# cd /etc/httpd/conf.d
    [root@CentOS7 conf.d]# ll
    总用量 36
    -rw-r--r--. 1 root root 2926 7月  18 23:30 autoindex.conf
    -rw-r--r--. 1 root root 1087 1月  24 2016 cobbler.conf
    -rw-r--r--. 1 root root 1165 1月  24 2016 cobbler_web.con
    -rw-r--r--. 1 root root  366 7月  18 23:30 README
    -rw-r--r--. 1 root root 9438 7月  18 23:22 ssl.conf
    -rw-r--r--. 1 root root 1252 7月  18 23:22 userdir.conf
    -rw-r--r--. 1 root root  824 7月  18 23:22 welcome.conf

4.启动httpd服务和cobller服务
    
    systemctl start httpd
    systemctl enable cobblerd.service

####cobbler 配置

执行 cobbler check 按提示操作

1. 修改cobbler 配置文件 /etc/cobbler/settings  

修改server，Cobbler服务器的IP。

    sed -i 's/server: 127.0.0.1/server: 10.0.0.133/' /etc/cobbler/settings

next_server，用Cobbler管理DHCP，修改本项

    sed -i 's/next_server: 127.0.0.1/next_server: 10.0.0.133/' /etc/cobbler/settings

开启用Cobbler管理DHCP参数

    sed -i 's/manage_dhcp: 0/manage_dhcp: 1/' /etc/cobbler/settings

防止循环装系统，适用于服务器第一启动项是PXE启动。

    sed -i 's/pxe_just_once: 0/pxe_just_once: 1/' /etc/cobbler/settings

设置新装系统的默认root密码123456。下面的命令来源于提示6。random-phrase-here为干扰码，可以自行设定。

    [root@linux-node1 ~]# openssl passwd -1 -salt 'cobbler' 'cobbler'
    $1$cobbler$M6SE55xZodWc9.vAKLJs6.
    [root@linux-node1 ~]# vim /etc/cobbler/settings 
    default_password_crypted: "$1$cobbler$M6SE55xZodWc9.vAKLJs6." 

2.设置tftp
    
    [root@linux-node1 ~]# vim /etc/xinetd.d/tftp
    disable = no
    [root@linux-node1 ~]# systemctl restart xinetd
    停止 xinetd：  [确定]
    正在启动 xinetd：  [确定]

3.设置后启动rsync

    systemctl start rsyncd

4.同步COBBLER官网文件

    [root@linux-node1 ~]# cobbler get-loaders  # 会自动从官网下载
    [root@linux-node1 ~]# cd /var/lib/cobbler/loaders/  # 下载的内容
    [root@linux-node1 loaders]# ls
    COPYING.elilo COPYING.yaboot  grub-x86_64.efi  menu.c32README
    COPYING.syslinux  elilo-ia64.efi  grub-x86.efi pxelinux.0  yaboot

5.配置cobbler管理DHCP

修改cobbler DHCP模板  vim /etc/cobbler/dhcp.template 

仅列出修改过的字段

    [root@linux-node1 ~]# vim /etc/cobbler/dhcp.template 
    subnet 10.0.0.0 netmask 255.255.255.0 {
     option routers 10.0.0.2;
     option domain-name-servers 10.0.0.2;
     option subnet-mask 255.255.255.0;
     range dynamic-bootp10.0.0.100 10.0.0.200;

4.修改完成后执行 cobbler sync 同步 cobbler 配置  并重启 cobbler

5.将cobbler httpd dhcpd xinetd 添加到开机启动

    systemctl enable cobblerd.service
    systemctl enable httpd.service
    systemctl enable dhcpd.service
    systemctl enable xinetd.service


到此 cobbler自身设置完成


###cobbler 生产环境构建

#### 导入操作系统镜像文件

从光盘导入镜像，挂载光驱到LINUX

    mount /dev/cdrom /mnt

导入CentOS-7镜像到cobbler 镜像路径 /var/www/cobbler/ks_mirror

    cobbler import --path=/mnt/ --name-CentOS-7-x86_64 --arch=x86_64

导入CentOS-6镜像到cobbler

    cobbler import --path=/mnt/ --name-CentOS-6-x86_64 --arch=x86_64

####上传kickstart文件

上传kickstar文件到 /var/lib/cobbler/kickstarts 

####自定义kickstart文件

修改kickstart 文件  /var/lib/cobbler/kickstarts

    cobbler profile edit --name=CentOS-7-x86_64 --kickstart=/var/lib/cobbler/kickstarts/CentOS-7-x86_64.cfg

####在kickstart文件中添加内核参数

    cobbler profile edit --name=CentOS-7-x86_64 --kopts='net.ifnames=0 biosdevname=0'

修改之后执行同步

    cobbler sync

查看 profile 文件

    cobbler profile report CentOS-7-x86_64


###系统重装

安装koan 工具

    yum install -y koan

查看可以重装的系统

    koan --server=192.168.56.11 --list=profiles

结果：

    [root@CentOS7 kickstarts]# koan --server=10.0.0.133 --list=profiles
    - looking for Cobbler at http://10.0.0.133:80/cobbler_api
    CentOS-7-x86_64
    CentOS-6-x86_64

重装成CentOS 6

    koan --replace-self --server=192.168.56.101 --profile=CentOS-6-x86_64

**如何解决koan 安装错误机器，或者cobbler自动化安装错误机器：**

1.环境设计： 装机VLAN

2.设置参数 sed -i 's/pxe_just_once: 0/pxe_just_once: 1/' /etc/cobbler/settings 避免循环装系统。

###cobbler web

####浏览器访问地址 


    https://10.0.0.133/cobbler_web 开打web管理页面

#####web页面用户登录名和密码修改

用户配置文件vim /etc/cobbler/users.conf 

修改密码 htdigest /etc/cobbler/users.digest "Cobbler" cobbler

    [root@CentOS7 cobbler]# htdigest /etc/cobbler/users.digest "Cobbler" cobbler
    Changing password for user cobbler in realm Cobbler
    New password: 
    Re-type new password: 


查明密码文件

    [root@CentOS7 cobbler]# cat users.digest 
    cobbler:Cobbler:a2d6bae81669d707b72c0bd9806e01f3

####修改Cobbler提示

    [root@linux-node1 ~]# vim /etc/cobbler/pxe/pxedefault.template
    MENU TITLE Cobbler | http://www.zyops.com
    [root@linux-node1 ~]# cobbler sync # 修改配置都要同步

###cobbler 主要目录

* /var/www/cobbler下：

	1. ks_mirror 存放所有的镜像

	2. repo_mirror  存放仓库镜像

* /var/lib/cobbler/kickstarts   存放kickstart文件

* /etc/cobbler 存放配置文件

###cobbler 工作模式

![](http://i.imgur.com/hZZ9kdd.jpg)

###COBBLER yum源构建

添加openstack源
    cobbler repo add --name=openstack-mitaka --mirror=http://mirrors.aliyun.com/centos/7.2.1511/cloud/x86_64/openstack-mitaka/ --arch=x86_64 --breed=yum

添加完成后需要同步cobbler 

    cobbler reposync


默认情况下同步后会自动下载阿里云的安装包 并自动创建 repo文件，因为设置有 yum post =1 的默认选项

在kickstart 文件中 %post %end 中间加入

    %post
    
    $yum_config_stanza
    %end

###将cobbler reposync 添加到定时任务

    echo "1 3 * * * /usr/bin/cobbler reposync --tries=3 --no-fail >/dev/null 2&>1" >> /var/spool/cron/root


###cobbler api定制安装

节点1

    cobbler system add --name=linux-node1.oldboyedu.com --mac=00:50:56:26:8C:80 --profile=CentOS-7-x86_64 --ip-address=10.0.0.161 --subnet=255.255.255.0 --gateway=10.0.0.2 --interface=eth0 --static=1 --hostname=linux-node1.oldboyedu.com --name-servers="222.246.129.80 114.114.114.114" --kickstart=/var/lib/cobbler/kickstarts/CentOS-7-x86_64.cfg

节点2

    cobbler system add --name=linux-node2.oldboyedu.com --mac=00:50:56:2E:47:81 --profile=CentOS-7-x86_64 --ip-address=10.0.0.162 --subnet=255.255.255.0 --gateway=10.0.0.2 --interface=eth0 --static=1 --hostname=linux-node2.oldboyedu.com --name-servers="222.246.129.80 114.114.114.114" --kickstart=/var/lib/cobbler/kickstarts/CentOS-7-x86_64.cfg

###CentOS 7.2 网卡 禁用可预测命名规则参数修改

1.修改网卡配置文件，将网卡和设备名称改为eth0

    vi /etc/sysconfig/network-scripts/ifcfg-eno16777736 

或者

    sed -i 's#eno16777736#eth0#g' /etc/sysconfig/network-scripts/ifcfg-eno16777736

2.修改网卡配置文件名字

cd /etc/sysconfig/network-scripts/
mv ifcfg-eno16777736 eth0

3.修改 /etc/default/grub 文件 添加 内核参数 net.ifnames=0 biosdevname=0 禁用可预测命名规则。

    vim /etc/default/grub
    GRUB_CMDLINE_LINUX="crashkernel=auto net.ifnames=0 biosdevname=0 rhgb quiet"

4.运行命令grub2-mkconfig -o /boot/grub2/grub.cfg 来重新生成GRUB配置并更新内核参数。

    grub2-mkconfig -o /boot/grub2/grub.cfg

5.重启查看网卡信息看看是否生效
##ZABBIX 3.0 CentOS7 安装与配置文档

###系统环境与系统优化

####系统环境

1.操作系统版本 CentOS 7.2 1151

2.虚拟机配置 1CPU 2G内存 50G 硬盘（动态）

3.网络采用NAT模式

4.系统软件包选择：Minimal Install

5.设置所有节点的主机名和 IP 地址，使用/etc/hosts 做好主机名解析

####软件存放路径

* 创建 /home/koala/tools 目录用于存放源码安装包
* 创建 /application 目录作为软件的编译安装目录 

####系统优化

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

####LNMP环境搭建

参考 LNMP搭建相关文档

###zabbix 安装与配置

####添加 zabbix 用户

zabbix用户为 zabbix 固定uid为 1500

    useradd -u 1500 zabbix -s /sbin/nologin

####安装依赖包

    yum -y install fping net-snmp-devel unixODBC-devel openssl-devel  OpenIPMI-devel java-devel

####安装 zabbix 3.0

1.下载安装包，并解压到tools目录 执行 tar 解压

    tar xf zabbix-3.0.3.tar.gz
    
2.进入解压目录，执行编译安装命令

    ./configure --prefix=/application/zabbix-3.0.3 --enable-server --enable-agent --enable-java --enable-ipv6 --with-mysql=/application/mysql-5.5.49/bin/mysql_config  --with-net-snmp --with-libcurl --with-libxml2 --with-openipmi --with-unixodbc --with-openssl
    
    make install

3.创建zabblx数据库对数据库进行授权，并导入表结构

创建数据库

    mysql -uroot -p123456
    
    create database zabbix character set utf8 collate utf8_bin;
    grant all on zabbix.* to zabbix@'127.0.0.1' identified by 'zabbix';
    flush privileges;

导入表结构

注意导入顺序：

1.schema.sql  # 表结构，首先导入
2.images.sql  # 图形，其次导入
3.data.sql    # 数据，最后导入

    mysql -uroot zabbix</root/tools/zabbix-3.0.3/database/mysql/schema.sql
    mysql -uroot zabbix</root/tools/zabbix-3.0.3/database/mysql/images.sql
    mysql -uroot zabbix</root/tools/zabbix-3.0.3/database/mysql/data.sql

####配置zabbix web页面 nginx+php

1.复制zabblx安装包中的PHP文件到nginx/html中并授权 www 用户权限

    mkdir -p /application/nginx/html/zabbix
    cp -a /root/tools/zabbix-3.0.3/frontends/php/* /application/nginx/html/zabbix/
    chown -R www /application/nginx/html/zabbix/



2.配置PHP

    egrep -n "^post_max_size|^max_execution_time|^max_input_time|^date.timezone" /application/php/lib/php.ini

    372:max_execution_time = 30
    382:max_input_time = 60
    660:post_max_size = 8M

修改配置文件

    sed -i 's#max_execution_time = 30#max_execution_time = 300#;s#max_input_time = 60#max_input_time = 300#;s#post_max_size = 8M#post_max_size = 16M#;910a date.timezone = Asia/Shanghai' /application/php/lib/php.ini

重启 php

    killall php-fpm
    /application/php/sbin/php-fpm

3.修改nginx配置文件

    vim /application/nginx/conf/nginx.conf
    
    worker_processes  1;
    
    events {
    worker_connections  1024;
    }
    
    
    http {
    include   mime.types;
    default_type  application/octet-stream;
    
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
      '$status $body_bytes_sent "$http_referer" '
      '"$http_user_agent" "$http_x_forwarded_for"';
    
    sendfileon;
    keepalive_timeout  65;
    
    server {
    listen   80;
    server_name  linux-node1.oldboyedu.com;
    location / {
    root   html;
    index index.php index.html index.htm;
    }
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
    root   html;
    }
    
    location ~.*\.(php|php5)?$ {
    root html;
    fastcgi_pass  127.0.0.1:9000;
    fastcgi_index index.php;
    include fastcgi.conf;
    }
    access_log  logs/zabbix.log;
    }
    
    }

    /application/nginx/sbin/nginx -s reload

####zabbix服务配置

配置数据库连接

    zabbix-3.0.3]# sed -i -e '77a DBHost=127.0.0.1' -e '111a DBPassword=zabbix' /application/zabbix/etc/zabbix_server.conf

拷贝启动脚本


    cp /root/tools/zabbix-3.0.3/misc/init.d/fedora/core/zabbix_{server,agentd} /etc/init.d/

修改启动脚本

    sed -i 's#BASEDIR=/usr/local#BASEDIR=/application/zabbix#' /etc/init.d/zabbix_{server,agentd}

添加到CentOS7的/lib/syetemd/system 中

    vim /lib/systemd/system/zabbix-server.service
    [Unit]
    Description=zabbix
    After=network.target
    
    [Service]
    Type=forking
    ExecStart=/etc/init.d/zabbix_server start
    ExecReload=/etc/init.d/zabbix_server restart
    ExecRestart=/etc/init.d/zabbix_server restart
    ExecStop=/etc/init.d/zabbix_server stop
    PrivateTmp=true
    
    [Install]
    WantedBy=multi-user.target

启动zabbix

    systemctl start zabbix-server

访问 zabbix web 页面配置

10.0.0.161/zabbix

网页添加主机 10.0.0.161

登陆用户名：Admin 密码： zabbix  为数据库用户密码

####解决图形界面中文乱码问题（服务器端）

    yum -y install wqy-microhei-fonts
    \cp /usr/share/fonts/wqy-microhei/wqy-microhei.ttc /application/nginx/html/zabbix/fonts/DejaVuSans.ttf


####安装zabbix 客户端 (在其他机器上)

1.下载本地安装包

    wget http://mirrors.aliyun.com/zabbix/zabbix/3.0/rhel/7/x86_64/zabbix-agent-3.0.3-1.el7.x86_64.rpm
    yum localinstall zabbix-agent-3.0.3-1.el7.x86_64.rpm -y

2.修改客户端配置文件指定服务器IP

    vim /etc/zabbix/zabbix_agentd.conf
    95 Server=10.0.0.161





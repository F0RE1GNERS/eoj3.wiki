这里将简述 eoj3 复杂的安装过程。

1. 准备工作：安装 apache2、mysql、python3、wsgi、sass 等。
如果你和我一样用的是 Ubuntu 14.04 的话，
```
apt-get install apache2 mysql-server git python3-pip libapache2-mod-wsgi-py3 ruby-sass libmysqlclient-dev
apt-get install similarity-tester // for clone detection
```
2. clone 项目。
3. 安装相关包：`pip3 install -r requirements.txt`。
4. 创建 apache2 配置文件：`vim /etc/apache2/sites-available/eoj.conf`:
```
Listen 8001
<VirtualHost *:8001>
    Alias /static/ /home/eoj3/static/
    Alias /upload/ /home/eoj3/upload/
    Alias /generate/ /home/eoj3/generate/
    Alias /media/ /home/eoj3/media/
    <Directory /home/eoj3/static>
        Require all granted
    </Directory>
    <Directory /home/eoj3/upload>
        Require all granted
    </Directory>
    <Directory /home/eoj3/generate>
        Require all granted
    </Directory>
    <Directory /home/eoj3/media>
        Require all granted
    </Directory>
    WSGIDaemonProcess ecnuoj.com processes=8 threads=30 display-name=%{GROUP}
    WSGIProcessGroup ecnuoj.com
    WSGIScriptAlias / /home/eoj3/eoj3/wsgi.py
    <Directory /home/eoj3/eoj3>
        <Files wsgi.py>
            Require all granted
        </Files>
    </Directory>
</VirtualHost>
```
5. `cp local_settings.example.py local_settings.py`。修改密钥。
6. 创建目录 data, generate 和 upload，打开权限。
```
mkdir data upload generate media
chgrp -R www-data media
chmod -R g+w media
chgrp -R www-data data
chmod -R g+w data
chgrp -R www-data upload
chmod -R g+w upload
chgrp -R www-data generate
chmod -R g+w generate
```
7. css 和 MySQL 迁移：
```
cd static/css && scss main.scss:main.css
进入 static/js wget https://github.com/mathjax/MathJax/archive/2.7.1.zip。解压。确认在 static/js/mathjax 目录下有 MathJax.js 文件。
mysql -u root -p
set global max_connections = 1000;  （最大连接数与预期负载和负载能力有关，修改 my.cnf 永久生效）
CREATE DATABASE eoj DEFAULT CHARACTER SET utf8;
DROP DATABASE eoj;   (in case you want to delete)
python3 manage.py makemigrations
python3 manage.py migrate
```
同时配置 Apache：
```
// if using prefork mode, mpm_prefork.conf
<IfModule mpm_prefork_module>
        StartServers                     5
        MinSpareServers           5
        MaxSpareServers          10
        MaxRequestWorkers         20
        ServerLimit             20
        MaxConnectionsPerChild   0
</IfModule>
```
修改`/etc/apache2/envvars`  
取消这行的注释来让 Apache 使用系统的 locale 设置
```
#. /etc/default/locale
```
8. 启动！
```
a2ensite eoj
service apache2 reload
```

应该已经可以访问了，你可以尝试一下！

下面安装判题服务器：

安装 docker，然后执行 `docker pull registry.cn-hangzhou.aliyuncs.com/ultmaster/ejudge:v1`。

你可以通过 `docker images` 命令查看新下载的镜像的 ID，然后启动它：`docker run -it -p 4999:4999 <id>`。这条命令将打开 4999 端口，也就是说你的判题服务器将在 4999 端口供访问。

_提示：你可能会发现这时你的终端跑到的容器里面，你可以通过 `Ctrl + P + Q` 弹出，不要按 `Ctrl + D`！_

配置判题服务器的密钥。这一步需小心，因为密钥一旦配置，需要密钥才能修改。访问判题服务器的 `/reset`，会返回一个 json。记下返回的密钥。如果返回速度较慢，请稍作等待。不可刷新：一旦刷新将无法访问！

_提示：无法访问的补救方法：删除容器，重新启动，这里不再赘述。_

## 初始化 eoj3

第一个在 eoj3 上注册的用户将自动成为超级管理员。超级管理员拥有修改管理员权限的权限。

请在 Backstage -> Server 下添加判题服务器。IP 形如 xxx.xx.xx.xx。创建完成后切勿随机点击后面的 Refresh 和 Delete。Delete 功能显然，Refresh 功能将在后文作详细说明。

接下来我们就可以添加第一道题目了。
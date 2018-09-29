## ubuntu 16.04.1 nginx彻底删除
### 1.删除nginx，-purge包括配置文件
```
sudo apt-get --purge remove nginx
```
### 2.移除全部不使用的软件包
```
sudo apt-get autoremove
```
 
### 3.罗列出与nginx相关的软件并删除
```
dpkg --get-selections|grep nginx
sudo apt-get --purge remove nginx
sudo apt-get --purge remove nginx-common
sudo apt-get --purge remove nginx-core

```

### 4.查看nginx正在运行的进程，如果有就kill掉
```
ps -ef |grep nginx

sudo kill -9 XXX
```

 
### 5.全局查找与nginx相关的文件

```
sudo  find  /  -name  nginx*
sudo rm -rf file
```
 
### 6.删除列出的所有文件

```
sudo rm -rf file

``` 
### 7.重装nginx

```
sudo apt-get update
sudo apt-get install nginx

```

### nginx的其他内容
#### 测试nginx配置是否正确
```
sudo nginx -t
nginx 
重启
sudo service nginx restart
nginx: [emerg] a duplicate default server for 0.0.0.0:80 in /etc/nginx/sites-enabled/ms.recipe_box.com.conf:2
删除/etc/nginx/sites-available/default文件，重新启动服务即可

```



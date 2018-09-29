### `make_sock: could not bind to address 0.0.0.0:80...” `
一般是IIS或其他程序占用了80端口引起的，引起的原因，可以[参考](https://wiki.apache.org/httpd/CouldNotBindToAddress)：

### 几种可能的解决方案：
1. 由于服务器的80端口被占用引起的，如果是windows的话就是IIS，停掉Default Web Site就可以了；
2. 将httpd.conf中的Listen 80行改为  Listen 81，换一个端口
3. 将httpd.conf中的Listen 80行改为  Listen 127.0.0.1:80
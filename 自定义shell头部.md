### 一直羡慕别人的shell里注释头信息。今天自己操作一下！
### 用户目录下`vim autohead.sh`
```
#!/bin/bash
#此程序的功能是新建shell文件并自动生成头说明信息
 
PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin:~/bin
export PATH
 
#判断要创建的文件是否存在，如果文件名不存在
if [ ! "$1" ]　　
	then
		echo '请输入要新建的文件名称，例如(sh AutoHead.sh Test.sh)'
		exit 1
fi 
#如果文件已经创建，直接用vim打开
if [ -f "$1" ]
	then
		vim "$1"
		exit 2
fi 
#创建定义的文件
touch "$1" 
#添加注释信息 
echo "#!/bin/bash">>"$1"
echo "#描述:">>"$1"
echo "">>"$1" 
echo "#作者:Scott Xiong">>"$1"
echo "#版本:1.0">>"$1"
echo "#创建时间:`date "+%Y-%m-%d %H:%M:%S"`">>"$1" 
echo "PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin:~/bin">>"$1"
echo "export PATH">>"$1"
#打开定义的文件
vim "$1"

```
### 然后设置快捷方式让每次操作更简洁，`vim ~/.bashrc`
```
alias ah='sh autohead.sh'
```
### 刷新一下
```
source ~/.bashrc
OK~
```
### 测试 `ah test.sh`
```
  1 #!/bin/bash                                                                 
  2 #描述:
  3 
  4 #作者:Scott Xiong
  5 #版本:1.0
  6 #创建时间:2018-10-04 10:59:47
  7 PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin:~/bin
  8 export PATH
~                                                                               
~                                                                               
~                                                                               
~                                                                               
~                              
```
#####参考：http://sancochodecurros.blogspot.com/2010/12/setup-subversion-with-xampp-under.html
```
安装参考：http://www.ibm.com/developerworks/cn/linux/l-xampp/
安装完成后，开启apache,mysql
terminal中执行：sudo /opt/lamp/lamp start

如果出现错误
1，Starting XAMPP for Linux 1.8.3-2...
   XAMPP: Starting Apache...fail.
   XAMPP: Another web server is already running.
   XAMPP: Starting MySQL...ok.
   XAMPP: Starting ProFTPD...ok.
 apache无法启动，80端口被占用
 # sudo netstat -ltnp | grep :80 查看那个进程占用端口
 # ps aux | grep process_name  然后把进程kill

2, 打开本地项目，出现An internal server error occurred.即
   http://127.0.0.1/legmall/star-law/web/  web目录下的index.php无法读取，
   页面显示An internal server error occurred.这个是权限问题，把项目权限更改为777

3, 打开本地项目，出现网站所有页面都是404 NOT FOUND?
   应该先查看apache，mysql是否启动，再查看是否是权限问题，如果是mysql is not running,执行$ ps aux|grep mysql
   查看占用端口，sudo systemctl stop mysql 停止端口，再重新启动所有端口
```
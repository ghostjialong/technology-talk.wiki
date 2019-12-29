# **背景： 生产环境环境 logrotate 日志切割cron 任务不正常**

# 1. Linux cron 机制总结：
[Linux cron 原理说明](https://www.cnblogs.com/geogre123/p/11189080.html)
crond 服务 包含cron 进程（linux 定时守护进程）+ crontab（定时任务配置文件）

默认配置加载路径/etc/cron.d/ 下所有的配置 及 /etc/crontab 文件

crontb 文件示例：
![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/11577626220_.pic_hd.jpg)

/etc/cron.d/ 下：

![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/21577627077_.pic.jpg)

配置示例：

![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/31577627284_.pic.jpg)

run-parts 指令 指定了/etc/cron.hourly 这个目录所有的脚本都会按指定的时间执行， 比如 10 * * * *， 则会在每小时的第10分钟执行
同样的， linux 存在/etc/cron.daily /etc/cron.weekly 等文件夹， 分别对应每天 每周的任务， 但是要搞明白， 文件夹的名字并不重要， 具体的执行周期全部是通过cron 命令配置的

同样的配置也可以 在/etc/crontab 下

# 2. 回到logrotate 的问题
查看logrotate 安装后 cron 配置 干了什么：
logrotate 在 /etc/cron.daily/ 目录 创建了 logrotate脚本, 这个是logrotate 的具体执行命令脚本， 即实际工作去切割日志， 但是此时corontab 任务并没有加载这个按天执行的脚本目录， 所有是不会执行具体日志切割的。

所以正确的做法是：
1） 在 /etc/cron.d 目录创建按天执行的脚本：
![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/41577628303_.pic.jpg)

2) 配置 logrotate 配置

![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/51577630206_.pic.jpg)

3) 重新加载crond 服务
systemctl restart crond

It works!
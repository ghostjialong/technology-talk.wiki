# **背景： 生产环境环境 logrotate 日志切割cron 任务不正常**

1. Linux cron 机制总结：
[Linux cron 原理说明](https://www.cnblogs.com/geogre123/p/11189080.html)
crond 服务 包含cron 进程（linux 定时守护进程）+ crontab（定时任务配置文件）

默认配置加载路径/etc/cron.d/ 下所有的配置 及 /etc/crontab 文件

crontb 文件示例：
![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/11577626220_.pic_hd.jpg)

/etc/cron.d/ 下：

![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/21577627077_.pic.jpg)

配置示例：

![](https://raw.githubusercontent.com/wiki/ghostjialong/technology-talk/images/31577627284_.pic.jpg)
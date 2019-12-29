# **背景： 生产环境环境 logrotate 日志切割cron 任务不正常**

1. Linux cron 机制总结：
[Linux cron 原理说明](https://www.cnblogs.com/geogre123/p/11189080.html)
crond 服务 包含cron 进程（linux 定时守护进程）+ crontab（定时任务配置文件）

默认配置加载路径/etc/cron.d/ 下所有的配置 及 /etc/crontab 文件

/etc/crontab示例：

SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root

# For details see man 4 crontabs

# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name  command to be executed
*  *  *  *  * root  echo "you're an excellent engineer" > /root/cron_test.log
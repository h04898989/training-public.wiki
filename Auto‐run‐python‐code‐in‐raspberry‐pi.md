# Auto run python code in raspberry-pi

[raspberry-pi 定時執行程式](https://blog.csdn.net/weixin_45380689/article/details/121706118)

`sudo vim /etc/crontab`

把開頭的`SHELL=/bin/sh`改為`SHELL=/bin/bash`

```
# 每天凌晨4點執行自動重啟
0  4    * * * root sudo reboot
```

`sudo service cron restart`
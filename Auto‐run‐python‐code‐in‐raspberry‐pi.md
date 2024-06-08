# Auto run python code in raspberry-pi

`sudo vim /etc/crontab`

把開頭的`SHELL=/bin/sh`改為`SHELL=/bin/bash`

```
# 每天凌晨4點執行自動重啟
0  4    * * * root sudo reboot
```

`sudo service cron restart`

# Reference
- [树莓派：如何利用cron设置自动重启？](https://blog.csdn.net/weixin_45380689/article/details/121706118)
- [[技術筆記] 在Raspberry Pi OS自動排程Crontab注意事項](https://medium.com/weiting-tw/%E6%8A%80%E8%A1%93%E7%AD%86%E8%A8%98-%E5%9C%A8raspberry-pi-os%E8%87%AA%E5%8B%95%E6%8E%92%E7%A8%8Bcrontab%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85-79e8cc1e815e)
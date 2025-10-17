#linux操作系统配置

通过systemd来设置一些脚本或者应用的自动运行，显著加快工作效率。

v2ray有官方的systemd文件，所以我们直接按照官方的设置跑即可

1. 将v2ray geoip.dat geosite.dat v2ctl放在/usr/local/bin/下面
2. config.json放在/usr/local/etc/v2ray/下面
3. 将官方的v2ray.service文件放在/etc/systemd/system/下
4. 重新启动下systemd,让systemd识别到新的配置
```
sudo systemctl daemon-reload
		/uslocal
```
5. 打开v2ray服务
```
sudo systemctl enable v2ray.service
```

这样v2ray就可以自启动了。
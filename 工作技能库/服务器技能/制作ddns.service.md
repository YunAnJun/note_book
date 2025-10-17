#服务器 

定制一个service服务来完成ddns的开机自启，后台定时启动

## ddns.service内容

```
[Unit]
Description=Personal DDNS Update Service
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/opt/ddns/ddns.sh
User=root
Group=root
WorkingDirectory=/opt/ddns

```



## ddns.timer

```

[Unit]
Description=Run DDNS update every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
Unit=ddns.service

[Install]
WantedBy=timers.target

```

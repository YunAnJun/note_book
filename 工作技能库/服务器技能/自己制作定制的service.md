#服务器

## service是什么
service是一种标准的系统服务接口，可以很方便且统一的实现服务的开机自启，管理日志等。由systemctl统一管理

## 为什么用service

1. 很多时候我们想要在服务器上运行自己的应用
2. 服务器上运行的程序往往是通过service的方式实现的

得出：我们也最好使用service来运行我们自己的程序



## 怎么编写自己定制的service

service全部由systemctl管理，systemctl开机后会自动扫描etc/systemd/system/路径下所有的.service和.timer文件。将所有的.server按照他们自己描述的方式运行。
一个.service就是一个服务。

所以我们第一部就是编写.service文件并且放到etc/systemd/system/路径下。这样系统就会帮我们管理service了。


一个标准 service 文件主要由三个部分组成：

### `[Unit]` — 服务描述与依赖

- **Description**：服务名称/描述
    
- **Documentation**（可选）：服务文档/链接
    
- **After**：指定服务启动顺序（依赖网络、数据库等）
    
- **Requires/Wants**：强依赖或软依赖
    
```
[Unit] Description=My Personal Service Documentation=https://example.com/docs/myservice After=network.target Wants=network-online.target

```



---

### `[Service]` — 服务行为

- **Type**：服务类型（关键字段）
    
    - `simple` → 默认，ExecStart 启动的进程就是主进程
        
    - `oneshot` → 执行一次就退出（适合脚本）
        
    - `forking` → 后台进程，适合传统守护进程
        
    - `notify` → 需要 sd_notify 通知 systemd 已就绪
        
- **ExecStart**：启动命令
    
- **ExecStop**（可选）：停止命令
    
- **Restart**（可选）：失败重启策略
    
    - `no`, `on-success`, `on-failure`, `always` 等
        
- **RestartSec**：重启间隔秒数
    
- **User/Group**（可选）：指定用户运行服务
    
- **WorkingDirectory**（可选）：服务运行目录
    
- **Environment**（可选）：环境变量
    

```
[Service] Type=simple ExecStart=/opt/myservice/start.sh ExecStop=/opt/myservice/stop.sh Restart=always RestartSec=10 User=myuser Group=myuser WorkingDirectory=/opt/myservice Environment="ENV=production"

```


---

### `[Install]` — 安装与开机启动

- **WantedBy**：指定被哪个 target 启用（最常用 `multi-user.target` 或 `timers.target`）
    
```

[Install] WantedBy=multi-user.target

> 如果是 timer 服务，则 `WantedBy=timers.target`，并配合 `.timer` 使用。

.service文件的格式如下：

```


完整模板如下：

```

[Unit]
Description=@SERVICE_NAME@ - @SERVICE_DESC@
Documentation=@SERVICE_DOC@
After=network-online.target
Wants=network-online.target

[Service]
Type=@SERVICE_TYPE@
ExecStart=@EXEC_START@
ExecStop=@EXEC_STOP@
Restart=@RESTART@
RestartSec=@RESTART_SEC@
User=@USER@
Group=@GROUP@
WorkingDirectory=@WORK_DIR@
Environment=@ENV_VARS@

[Install]
WantedBy=@WANTED_BY@

```



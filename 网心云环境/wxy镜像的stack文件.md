#docker
version: "3.8"

services:
  wxedge:
    image: registry.hub.docker.com/onething1/wxedge
    container_name: wxedge          # 容器名称
    restart: always                 # 容器重启策略
    network_mode: "host"            # 使用主机网络
    privileged: true                # 提升容器权限
    tmpfs:                          # 临时文件系统
      - /run
      - /tmp
    volumes:                        # 挂载本地磁盘
      - /home/rock/hdd_storage/docke_data/wxy/wxy:/storage:rw

# 使用方法：
# 1. 将 /你的/磁盘/路径 替换为你本地希望挂载的路径
# 2. 在 Portainer → Stacks → Add Stack → 上传此文件或直接粘贴
# 3. 点击 Deploy Stack 即可启动

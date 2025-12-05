 #服务器
发现nextcloud备份大的文件非常不方便，速度既慢又容易崩盘。最最重要的是，无法进行增量备份。那我这300G的文件一直全量备份不是要了我老命嘛，所以放弃了。

找了一个新的合理的备份工具，borg。据（AI）说是比较先进的大文件备份方案，所以我特地来试试。

说一下原理先，它会将每个文件按照块的方式进行备份，然后压缩以及块，以及排除重复的块，这样的话，大文件备份就很合适了，减少了大部分的重复数据占用磁盘。

说一下具体的操作方式：

```
# 本地仓库
borg init --encryption=repokey /path/to/repo

# 远程仓库（通过SSH）
borg init --encryption=repokey user@server:/path/to/repo

#查询仓库信息
borg info ./path
#./path为文件夹路径

#查询仓库列表
borg list /path/to/repo

#查看某次备份内容
borg list /path/to/repo::my-backup-2025-11-09_12:00

# 创建增量备份
borg create /backup/repo::"backup-{now:%Y-%m-%d}" /data

#恢复备份
borg extract /path/to/repo::my-backup-2025-11-09_12:00



borg extract /backup/repo::"backup-2025-09-30" 
- 会把归档里的文件和目录结构保留，但根目录换成当前路径
  

#远程归档

```

## 注意事项
1. 多个仓库的话无法进行联合去重
2. 单个仓库禁止多线程写入多个归档，只能单一线程压缩归档。
# HDFS 常见问题

本文汇总 HDFS 的常见问题。更多用户侧问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。

## 访问 HDFS 提示 Operation category READ is not supported in state standby

UHadoop 的 Master 配置为 HA，NameNode 有两个，同一时刻一个为 Active，另一个为 Standby。内存占用过高或网络波动都可能导致主从切换。不建议客户端使用 Master 节点 IP 访问 HDFS 数据。

如果所在机器已部署 UHadoop 客户端（部署方法见[集群访问](/uhadoop/developer/access)），直接执行 `hadoop fs -ls /` 或 `hadoop fs -ls hdfs://Ucluster/` 访问。

客户端代码可以将集群的 `/home/hadoop/conf/hdfs-site.xml` 和 `/home/hadoop/conf/core-site.xml` 复制到本地，通过 `conf.addResource` 加载两个文件，再使用 `hdfs://Ucluster/` 访问 HDFS 数据。示例见[HDFS 开发指南](/uhadoop/developer/hdfs/develop)。

## HDFS 实际可用空间为什么比配置的小

HDFS 不会固定按磁盘容量的 90% 分配空间。DataNode 的 `Configured Capacity` 等于 `dfs.datanode.data.dir` 所在磁盘容量减去 `dfs.datanode.du.reserved`。例如 Core 节点的 `/data` 数据盘约 197G，未额外配置 `dfs.datanode.du.reserved`（取值为 `0`）时，`hdfs dfsadmin -report` 中单节点 `Configured Capacity` 约为 196.62 GB，接近磁盘总容量。实际值以节点磁盘和 `hdfs-site.xml` 配置为准。

节点上的 `/data` 还存放 NodeManager 的本地目录、Core1 的 ZooKeeper 和 JournalNode 数据，文件系统本身也有保留空间，因此 `hdfs dfsadmin -report` 中的 `DFS Remaining` 会小于 `Configured Capacity`。可以在节点上执行以下命令确认实际值：

```bash
df -h /data
hdfs getconf -confKey dfs.datanode.data.dir
hdfs getconf -confKey dfs.datanode.du.reserved
hdfs dfsadmin -report
```

## 回收站占用大量空间且文件未正常清理，如何清理

HDFS 回收站 `fs.trash.interval=7320`，单位为分钟，约 5 天；未显式配置 `fs.trash.checkpoint.interval` 时取值为 `0`。该值为 `0` 或大于 `fs.trash.interval` 时，Hadoop 使用 `fs.trash.interval` 作为实际检查周期。NameNode 日志会显示 `Deletion interval = 7320 minutes, Emptier interval = 7320 minutes`，即实际每 5 天执行一次回收站检查。具体值以集群 `hdfs-site.xml` 为准。

删除文件时先移动到 `/user/<用户名>/.Trash/Current/`；回收站清理线程运行时会清理超过保留时间的旧检查点，并把 `Current` 中的内容移动到以时间戳命名的检查点目录。因此文件通常保存约 5 到 10 天。可以通过 `fs.trash.interval` 修改保留时间，通过 `fs.trash.checkpoint.interval` 修改检查周期。修改方法和清理说明见[HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)。

## LZO 找不到 Native 库

错误 `Could not load native gpl library` 表示客户端环境变量与集群不一致，确认当前客户端的 `LD_LIBRARY_PATH` 配置与集群一致。

错误 `java.lang.RuntimeException: native-lzo library not available` 表示执行任务的机器没有安装 lzo-devel，程序找不到 `liblzo2.so.2`。在该机器上执行 `yum install lzo lzo-devel` 安装。

## HDFS 读数据响应慢

出现以下警告时，检查磁盘 IO、节点 GC 和网络带宽。

```text
WARN org.apache.hadoop.hdfs.server.datanode.DataNode: Slow BlockReceiver write data to disk cost
```

## HDFS 并发写入失败

HDFS 支持多个客户端并发读取，也支持一个客户端写入时其他客户端读取，但写入不能并发。一个文件同一时刻只能由一个客户端写入。一个客户端获得 NameNode 的写权限后，会锁定对应 DataNode 上的数据块，直到操作完成。

## 添加 Core 节点后是否需要数据均衡

添加节点成功后，后台会自动进行数据均衡。如果较长时间后数据仍不均衡，可以在控制台**数据均衡**页面提交请求，或在 Master 节点以 root 用户执行 umrAgent 中的 `balance.sh` 脚本，例如 `bash /home/hadoop/.versions/umrAgent/script/balance.sh 50000000 10`。脚本参数和低使用率集群的均衡方法见[HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)。

## 相关页面

- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍架构和基本概念。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令。
- [HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)介绍服务重启、数据均衡、DFSAdmin 命令和副本管理。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 WebHDFS、HttpFS 和 Java 客户端访问。
- [HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)介绍回收站和读写注意事项。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。

# HDFS 最佳实践

本文汇总 HDFS 小文件控制、回收站、目录文件数量、网络重试、磁盘坏卷、目录保护和容量均衡等常见实践。HDFS 命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## 控制小文件个数

大量小文件会增加 NameNode 的内存和元数据压力。写入前尽量合并小文件，已有小文件可以通过 MapReduce 或 Spark 任务合并。规划目录结构时避免产生大量小文件。

## 配置回收站

HDFS 回收站由 `hdfs-site.xml` 中的 `fs.trash.interval` 和 `fs.trash.checkpoint.interval` 控制。`fs.trash.interval=7320`，单位为分钟，约 5 天；未显式配置 `fs.trash.checkpoint.interval` 时取值为 `0`。Hadoop 在 `fs.trash.checkpoint.interval` 为 `0` 或大于 `fs.trash.interval` 时使用 `fs.trash.interval` 作为实际检查周期，因此实际检查周期为 7320 分钟，约 5 天。实际值以集群 `hdfs-site.xml` 为准。

删除文件时，不带 `-skipTrash` 的 `hadoop fs -rm` 会将文件移入 `/user/<用户名>/.Trash/Current/` 目录。回收站清理线程按检查周期运行，清理超过保留时间的旧检查点，并把 `Current` 中的内容移动到时间戳检查点目录。由于文件先进入 `Current` 等待下一次检查，再进入检查点等待清理，通常会保存约 5 到 10 天。带 `-skipTrash` 的删除操作直接释放空间，不经过回收站。

需要调整回收站参数时，在控制台**服务管理** > **参数配置**中修改 `hdfs-site.xml` 的 `fs.trash.interval` 和 `fs.trash.checkpoint.interval`，修改后重启 Hadoop 服务生效。回收站占用空间和清理的更多说明见[HDFS 常见问题](/uhadoop/developer/hdfs/faq)，删除命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)。

## 配置 HDFS 单目录文件数量

`dfs.namenode.fs-limits.max-directory-items` 控制单个目录允许的文件和子目录数量上限，HDFS 默认值为 `1048576`。目录内文件数量超过限制时，创建文件会失败。可以在 Master 或 Client 节点执行 `hdfs getconf -confKey dfs.namenode.fs-limits.max-directory-items` 确认集群实际配置值。需要调整时在控制台**服务管理** > **参数配置**中修改 `hdfs-site.xml`，修改后重启 Hadoop 服务生效。

## 网络不稳定时降低客户端异常概率

网络波动时，可以适当增加客户端重试次数和连接超时时间。

- `ipc.client.connect.max.retries.on.timeouts` 控制连接超时时的最大重试次数，常用配置值为 `45`。
- `ipc.client.connect.timeout` 控制客户端连接超时时间，单位为毫秒，常用配置值为 `20000`。

参数通过控制台**服务管理** > **参数配置**修改后重启 Hadoop 服务生效。

## 配置可容忍的磁盘坏卷

`dfs.datanode.failed.volumes.tolerated` 表示 DataNode 允许的磁盘坏卷数量，默认值为 `0`。设置为大于 0 的值后，DataNode 在允许数量的磁盘卷故障时仍可继续服务，超过该数量后停止服务。应结合节点数据盘数量谨慎设置。

## 防止目录被误删

可以通过 `fs.protected.directories` 配置受保护的目录列表（多个路径用逗号分隔），防止关键目录被直接删除。也可以使用 HDFS 快照和回收站保护数据，快照操作见[HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)。

## 使用 Balancer 进行容量均衡

新增或扩容 Core 节点后需要执行数据均衡。控制台的**数据均衡**功能和命令行 Balance 参数、阈值及带宽调优见[HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)。集群使用率低于控制台最小阈值 5% 时，可使用 umrAgent 中的 `balance.sh` 脚本手动设置带宽和 1% 阈值执行均衡。数据均衡会占用网络和磁盘资源，建议在业务低峰期执行。

## 读写注意事项

- 客户端和应用程序使用 `hdfs://Ucluster/path` 访问 HDFS。客户端会自动切换 Active NameNode，不要在应用中写死 Master 节点 IP。
- HDFS 支持多个客户端并发读取同一文件，也支持一个客户端写入时其他客户端读取，但不支持多个客户端同时写入同一文件。获得 NameNode 写权限的客户端会锁定正在写入的数据块，直到操作完成。
- 使用 `hadoop fs -rm` 删除的文件会进入回收站。需要立即释放空间时使用 `-skipTrash`。
- 读数据响应慢或出现 `Slow BlockReceiver write data to disk cost` 警告时，检查磁盘 IO、节点 GC 和网络带宽，详见[HDFS 常见问题](/uhadoop/developer/hdfs/faq)。
- 修改参数时通过控制台**服务管理** > **参数配置**完成，修改后重启 Hadoop 服务生效。

## 相关页面

- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍架构和基本概念。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令和删除命令。
- [HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)介绍服务重启、数据均衡、DFSAdmin、快照、配额和副本管理。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 Java 客户端、WebHDFS 和 HttpFS。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题和排查方法。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。

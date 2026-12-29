# YARN调度器

YARN 调度器决定应用程序如何获取容器资源，资源规整化规则和队列配置随调度器类型变化。

## 默认调度器

UHadoop 集群默认使用 Fair Scheduler，实际以 `yarn-site.xml` 中的 `yarn.resourcemanager.scheduler.class` 为准。

## 规整化因子

UHadoop 集群默认使用 Fair Scheduler，通过以下参数设置规整化因子，默认值分别为 1024 和 1。

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `yarn.scheduler.increment-allocation-mb` | Fair Scheduler 内存规整化因子 | 1024 |
| `yarn.scheduler.increment-allocation-vcores` | Fair Scheduler vCore 规整化因子 | 1 |

应用程序申请的资源量不是规整化因子的整数倍时，YARN 将其调整为最小的整数倍，计算公式为 `ceil(a / b) * b`。`a` 是应用程序申请的资源量，`b` 是规整化因子。资源分配范围和示例见[YARN资源配置](/uhadoop/developer/yarn/resources)。

Capacity Scheduler 不使用 `yarn.scheduler.increment-allocation-mb` 和 `yarn.scheduler.increment-allocation-vcores`，容器资源按最小可申请资源量规整化。

## 调度器配置

调度器参数在 `yarn-site.xml` 中配置，通过控制台**服务管理** > **参数配置**修改并重启 YARN 服务后生效，操作见[服务管理](/uhadoop/guide/service/index)。

`yarn.resourcemanager.scheduler.class` 指定调度器。Fair Scheduler 的类名为 `org.apache.hadoop.yarn.server.resourcemanager.scheduler.fair.FairScheduler`，Capacity Scheduler 的类名为 `org.apache.hadoop.yarn.server.resourcemanager.scheduler.capacity.CapacityScheduler`。修改调度器前确认业务影响，修改后重启 YARN 服务使配置生效。

## Capacity Scheduler（容量调度器）

Capacity Scheduler 通过层次化队列管理资源，为队列提供容量保障，并允许队列在有空闲资源时使用超过自身容量的资源。UHadoop 集群默认使用 Fair Scheduler，启用 Capacity Scheduler 时需要修改调度器类并配置 `capacity-scheduler.xml`。

### 基本概念

- 队列层级：所有队列从 `root` 开始组织，可以配置子队列。`yarn.scheduler.capacity.root.queues` 列出根队列下的子队列，默认只有 `default`。
- 队列容量：`capacity` 表示队列的容量占比，同级队列的 `capacity` 之和为 100%。队列可以借用空闲资源，但不会影响其他队列的容量保障。
- 最大容量：`maximum-capacity` 限制队列最多可以使用的资源比例，默认值 `-1` 表示不限制。队列有空闲容量时，其他队列可以借用空闲资源，但不会超过各自的 `maximum-capacity`。
- 单用户限制：`user-limit-factor` 控制单个用户最多可以使用的队列容量倍数，默认值为 1，即单个用户最多使用队列配置的容量。
- 应用主节点限制：`maximum-am-resource-percent` 限制 ApplicationMaster 可使用的资源比例，用于控制并发运行的应用程序数量。
- 资源计算器：`resource-calculator` 决定调度时如何比较资源。`DefaultResourceCalculator` 只按内存计算，`DominantResourceCalculator` 同时考虑内存和 CPU。
- 队列映射和权限：`queue-mappings` 按用户或用户组将应用映射到队列；`acl_submit_applications` 和 `acl_administer_queue` 控制队列的提交和管理权限。

### 常用配置

以下参数在 `/home/hadoop/conf/capacity-scheduler.xml` 中配置，默认值以集群当前配置文件为准。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `yarn.scheduler.capacity.maximum-applications` | `10000` | 全局允许的等待和运行应用总数 |
| `yarn.scheduler.capacity.maximum-am-resource-percent` | `0.1` | ApplicationMaster 可使用的资源比例 |
| `yarn.scheduler.capacity.resource-calculator` | `org.apache.hadoop.yarn.util.resource.DefaultResourceCalculator` | 调度资源计算器 |
| `yarn.scheduler.capacity.root.queues` | `default` | 根队列下的子队列列表 |
| `yarn.scheduler.capacity.root.<队列名>.capacity` | 默认队列为 `100` | 队列容量占比 |
| `yarn.scheduler.capacity.root.<队列名>.maximum-capacity` | 默认队列为 `100` | 队列最大容量占比 |
| `yarn.scheduler.capacity.root.<队列名>.user-limit-factor` | `1` | 单用户容量倍数 |
| `yarn.scheduler.capacity.root.<队列名>.state` | `RUNNING` | 队列状态，可选 `RUNNING` 或 `STOPPED` |
| `yarn.scheduler.capacity.root.<队列名>.acl_submit_applications` | `*` | 允许提交应用的 ACL |
| `yarn.scheduler.capacity.root.<队列名>.acl_administer_queue` | `*` | 允许管理队列的 ACL |
| `yarn.scheduler.capacity.queue-mappings` | 空 | 用户或用户组到队列的映射规则 |
| `yarn.scheduler.capacity.node-locality-delay` | `40` | 节点本地化调度延迟 |

### 配置示例

启用 Capacity Scheduler 时，在 `yarn-site.xml` 中设置调度器类。

```xml
<property>
  <name>yarn.resourcemanager.scheduler.class</name>
  <value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.capacity.CapacityScheduler</value>
</property>
```

在 `capacity-scheduler.xml` 中配置队列。以下示例配置 `default` 和 `analytics` 两个队列，容量分别为 60% 和 40%，`analytics` 最多可以使用 80% 的资源。

```xml
<configuration>
  <property>
    <name>yarn.scheduler.capacity.root.queues</name>
    <value>default,analytics</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.default.capacity</name>
    <value>60</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.default.maximum-capacity</name>
    <value>100</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.analytics.capacity</name>
    <value>40</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.analytics.maximum-capacity</name>
    <value>80</value>
  </property>
</configuration>
```

修改配置后重启 YARN 服务，通过 ResourceManager Web UI 查看队列状态和资源使用情况。队列配置和资源规整化规则调整前，确认不会影响正在运行的应用。

## 相关页面

- [YARN概述](/uhadoop/developer/yarn/overview)介绍基本概念和常用操作。
- [YARN资源配置](/uhadoop/developer/yarn/resources)介绍资源分配、规整化和参数修改。
- [YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)介绍 ResourceManager HA 和服务重启。
- [YARN常见问题](/uhadoop/developer/yarn/faq)汇总常见问题。
- [服务管理](/uhadoop/guide/service/index)介绍控制台参数配置和重启服务。

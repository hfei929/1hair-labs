---
title: Lab 实验室 - 1HairLabs
description: 故障演练与技术验证实验室：23 篇 Kubernetes 真实实测，覆盖测试集群生产化改造、HA 故障演练、资源压力、网络与流量入口、Ceph 存储，所有结论均经过验证。
keywords:
  - Kubernetes 故障演练
  - 高可用
  - etcd 备份恢复
  - Prometheus 监控告警
  - Loki 日志
  - Mimir 长期存储
  - Ceph Rook
  - NetworkPolicy
  - Gateway API
  - MetalLB
hide:
  - comments
---

# Lab 实验室

所有结论都应经过验证。

这里记录各种实验环境中的故障演练、问题复现和技术验证过程。与教程不同，Lab 关注的不是"怎么安装"，而是"坏了之后会怎样"——通过主动注入故障，观察系统的真实反应，验证架构设计是否经得起考验。

已积累 23 篇实测，按五个主题组织。多数文章不是"照文档装一遍"，而是从一次审计或事故出发，把"看起来正常"的地方拆到源码和日志里对账。

| 主题 | 篇数 | 回答的问题 |
|---|---|---|
| 测试集群生产化改造 | 11 | 集群从"装好能用"到"坏了敢修"，中间还缺哪些账 |
| HA 故障演练 | 4 | 接入层、控制层、数据层逐层打挂，业务到底受不受影响 |
| 资源压力测试 | 2 | CPU 打满、内存超限时，内核和 K8s 如何反应 |
| 网络与流量入口 | 5 | DNS、MetalLB、NetworkPolicy、Gateway API 的真实行为 |
| 存储与数据 | 1 | 杀掉一块 Ceph OSD，数据要搬多久、用户痛多久 |

---

## 内容索引

### 测试集群生产化改造（11 篇）

这条主线从"120 天没有一份 etcd 备份"开始，依次补上监控、告警、控制面配置、指标口径、日志和长期存储。每一篇都从一个被忽视的"正常"现象切入，最后落到可复用的验收动作。

| 篇 | 文章 | 核心结论 |
|---|---|---|
| 1 | [K8s 1.36 etcd 备份与恢复：删掉一台 master 的数据后如何救回集群](etcd-backup-restore.md) | 跑了 120 天的集群零备份；43MB 快照 482ms 完成，但删掉 master03 的 etcd 后经历脑裂、四轮 join，2 小时 41 分才救回——备份最终变成每天凌晨 3 点的定时任务 |
| 2 | [K8s 监控装了 98 天：9 个 Prometheus target 从第一天就是红的](k8s-monitoring-red-from-day-one.md) | 9 个控制面 target 从部署第一天就 down；修 etcd 监控时把 apiserver 搞挂半小时，33 分钟事故被自家监控完整录下；Alertmanager receiver 是字面意义的 `"null"` |
| 3 | [Alertmanager 告警 25 天没人收到：从 null receiver 到飞书推送](k8s-alerts-ignored-for-25-days.md) | 25 天告警无人收到：null receiver、协议不兼容、HTTP 200 假成功层层叠加；最终用指标和飞书回执验收，而不是"看日志像成功了" |
| 4 | [Alertmanager SMTP 邮件告警实测：QQ 邮箱只慢 1.4 秒](k8s-alerts-email-channel-test.md) | 接入 QQ 邮箱 SMTP，邮件端到端只比飞书慢 1.4 秒；顺带校准 `send_resolved`、通知计时与 counter/nflog 语义 |
| 5 | [K8s bind-address 修复实录：sed 改对了没生效，凶手是自己的备份文件](k8s-bind-address-fix.md) | `sed -i.bak` 的备份文件落进 kubelet 监视目录，修复被旧配置静默覆盖；现场留下 34 张告警卡，leader lease 在节点间来回切换 |
| 6 | [Kubernetes 静态 Pod startTime 解析：kubelet 重启后为何重置](pod-starttime-stuck-for-a-month.md) | 静态 Pod 的 `status.startTime` 跨对象重建保持不变，却会在 kubelet 重启后重置；mirror Pod、状态缓存与 node sync 时序共同决定这个值 |
| 7 | [Prometheus P99 实测：apiserver 延迟 60 秒整的背后](p99-apiserver-latency-60s.md) | P99 顶在 60 秒不代表普通请求慢：WATCH 长连接把分位数推进最后一个有限桶，过滤 WATCH 后才看见真实延迟 |
| 8 | [apiserver 盲区：三台 master，Prometheus 只看得见一台](apiserver-blind-spot.md) | 三台 apiserver 只有一个 target，而且 `up=1`；149 天无人发现，根因是 kubeadm-config 的 `advertise-address` 写死单 master 地址 |
| 9 | [Grafana 第一次认真打开：盲区期间照样绿的 28 个仪表盘](grafana-first-open-blind-spot.md) | 盲区在仪表盘上不是红叉，只是实例下拉框少两行；28 个 Dashboard 从 ConfigMap 到 k8s-sidecar 再到 Provisioning 的链路，以及 SQLite 放 emptyDir 时改动会随 Pod 删除丢失 |
| 10 | [Loki 从零装机：日志的三层记忆，和一把熟悉的新刀](loki-from-zero.md) | Alloy 采集、LogQL 查询与 PVC 持久化；实测 ring 500、StatefulSet 自动删除 PVC 的风险，以及 Helm upgrade 引发的 NodePort 假掉线 |
| 11 | [Mimir 从零装机：114 天的 Prometheus 从来没有过硬盘](mimir-from-zero.md) | 未配 `storageSpec` 导致 114 天指标只活在 emptyDir；remote_write 双写断链的七层逐层排查，以及 MinIO、compactor 与 deletion-mark 的生死周期 |

> 系列结论：监控装好 ≠ 看得见；target up ≠ 采全；告警发出 ≠ 收到；有日志 ≠ 查得到。每个"应该正常"的地方，都要用第二个独立来源对账。

### HA 故障演练（EP.1–EP.4，4 篇）

基于 3 Master + 3 Worker + HAProxy + Keepalived 的生产级 HA 集群，逐层注入故障，验证高可用架构的真实表现。

| 文章 | 故障场景 | 核心验证 |
|---|---|---|
| [EP.1：一台 Master 宕机](failover-test-1.md) | 强制关闭一台 Master 节点 | kubectl 是否中断、etcd 多数派是否保持、业务是否受影响 |
| [EP.2：LB 节点整机宕机](failover-test-2.md) | 打挂 Keepalived + HAProxy 所在的负载均衡器 | VIP 能否自动漂移、漂移过程中 kubectl 是否中断 |
| [EP.3：etcd 多数派失效](failover-test-3.md) | 停掉 3 个 etcd 中的 2 个，破坏多数派 | 控制平面是否瘫痪、数据平面是否存活、能否恢复 |
| [EP.4：API Server 全挂](api-server-all-down.md) | 三台 apiserver 全部不可用 | Controller Manager、Scheduler、kubelet、kube-proxy 与已有 Pod 分别如何表现 |

> 系列结论：Master 宕机 → 集群无感知；LB 宕机 → VIP 2~3 秒漂移，kubectl 短暂卡顿后恢复；etcd 多数派失效 → 控制平面不可写，但已运行 Pod 不受影响；API Server 全挂 → 控制面冻结、自愈停摆，但已有 Pod 继续按本地状态运行。

### 资源压力测试

模拟生产环境中最常见的资源耗尽场景，观察 Kubernetes 和 Linux 内核如何响应，以及监控系统能否提前发现风险。

| 文章 | 故障场景 | 核心验证 |
|---|---|---|
| [CPU 打满故障演练](cpu-stress-test.md) | 对节点所有 CPU 核心施加满载压力 | Grafana 指标变化、Load Average 解读、Pod 是否受影响、告警是否触发 |
| [Pod OOM 故障模拟](pod-oom-test.md) | 创建持续申请内存的 Pod，触发 OOM Killer | OOMKilled 状态、Exit Code 137、CrashLoopBackOff 循环、Prometheus 提前预警 |

> 系列结论：CPU 打满 → 业务变慢但不挂；内存超限 → Pod 被内核直接杀死。资源限制不是可选项，是生产标配。

### 网络与流量入口（5 篇）

从名字解析、二层宣告、三层隔离一路走到七层入口，每一篇都先用抓包或对拍确认"流量实际走了哪条路"，再下结论。

| 文章 | 实验对象 | 核心结论 |
|---|---|---|
| [一个名字的三种答案：K8s DNS 记录着容器的生与死](k8s-dns-records.md) | ClusterIP、Headless Service、Pod DNS 记录与 CoreDNS | 同一个名字有三种答案；EndpointSlice 就绪状态决定有没有答案；`ndots:5` 每一笔外部查询都要先付搜索域税 |
| [MetalLB L2 拆机实录：LoadBalancer IP 如何应答与故障切换](metallb-l2-teardown.md) | MetalLB v0.16.1 L2 模式的 ARP、kube-proxy 与 ICMP | LoadBalancer IP 不在任何网卡上，由 speaker 代为应答；speaker 优雅退出与节点级 SIGKILL 的切换代价不同，节点级死亡税约 7.5 秒 |
| [NetworkPolicy 上锁实录：deny-all 总闸、白名单放行与 DNS 例外](networkpolicy-lockdown.md) | Calico 的 deny-all ingress/egress、namespace 白名单、DNS 例外 | 最短的 deny-all 最狠；出站上锁后连名字都查不到，必须给 DNS 留缝；锁认的是 DNAT 之后的 Pod IP，不是 Service IP |
| [NetworkPolicy 判断实录：三道筛、order 裁判权与第一把真锁](networkpolicy-judgement.md) | Calico GlobalNetworkPolicy 的评估顺序、Log 动作与隔离范围 | 先回答"该不该锁"：共享、合规、敏感三道筛；多条策略取并集，`order` 是唯一裁判；先开 Log 观测，再上真锁 |
| [Gateway API 装机实录：错的暗号沉默 90 分钟，换门只用了 1.3 秒](gateway-api-installation.md) | Envoy Gateway v1.9.2 与 ingress-nginx v1.15.1 双门同框 | `controllerName` 拼错 90 分钟零反应，拼对 1.3 秒完成收养——沉默不是慢，是不认识你；镜像 digest、`allowedRoutes`、`externalTrafficPolicy: Local` 各自埋着坑 |

### 存储与数据（1 篇）

| 文章 | 故障场景 | 核心验证 |
|---|---|---|
| [杀一块 Ceph OSD：600 秒静坐、1 分钟搬家、0 字节回迁](ceph-osd-600s-sit-1min-move-0bytes-back.md) | Rook 1.18.1 + Ceph 19.2.3 九 OSD 集群杀掉一块 OSD | mon 静坐 600 秒后 auto-out；backfill 不足 1 分钟补齐 33 个 PG；OSD 复活后 0 字节回迁；数据面用户感知约 11 分钟 |

---

## 实验环境

所有实验基于以下环境完成：

| 组件 | 配置 |
|---|---|
| 集群架构 | 3 Master + 3 Worker + 外置双机 LB（HAProxy + Keepalived） |
| K8s 版本 | v1.36.1（早期演练为 v1.34.0） |
| 系统与网络 | Debian 13 + Calico（IPIP） |
| 存储 | Rook 1.18.1 + Ceph 19.2.3（9 OSD） |
| 监控栈 | kube-prometheus-stack（Prometheus / Grafana / Alertmanager）+ Loki / Alloy + Mimir / MinIO |
| 入口与负载均衡 | MetalLB v0.16.1、Envoy Gateway v1.9.2、ingress-nginx v1.15.1 |
| 虚拟化 | VMware vSphere |

---

## 内容计划

已经写过的不再重复，剩下的是还没还的账：

| 方向 | 待验证内容 |
|---|---|
| K8s 调度 | 节点资源不足导致 Pod Pending、亲和性冲突、污点与驱逐 |
| 告警治理 | 告警风暴模拟、抑制与静默、Alertmanager 路由分发 |
| 备份常态化 | etcd 每日备份之外的定期恢复演练、Ceph 数据恢复 |
| 虚拟化 | vSAN 故障测试、存储恢复实验 |
| 自动化复现 | 把手工故障注入脚本化，形成可重复执行的演练集 |

---

## 实验原则

**1. 先建基线，再注入故障**

每次实验前，先记录集群的完整健康状态（节点 Ready、Pod Running、ETCD 健康、HAProxy 后端 UP）。没有基线，"正常"就缺乏说服力。

**2. 模拟真实故障，不要温和停止**

用 `shutdown -h now` 而不是 `systemctl stop kubelet`，用 vCenter 强制关机而不是优雅停止。生产环境的故障从来不优雅。

**3. 观察比操作更重要**

故障注入后，不要急着恢复。观察 kubectl 响应、Pod 状态、监控指标、ETCD 健康——这些数据才是实验的真正价值。

**4. 记录恢复过程**

故障能复现是第一步，能恢复才是完整实验。记录每一步恢复操作和对应的系统反应，形成"故障 → 影响 → 恢复"的完整闭环。

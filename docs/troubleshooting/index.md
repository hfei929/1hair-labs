---
title: 故障排查：Kubernetes、监控、网络与 Linux 的真实案例
description: 按故障域整理的排查案例库：控制面与 etcd、监控告警、网络与入口、Ceph 存储、应用交付与 Linux 系统，近 30 篇真实实测复盘。
keywords:
  - 故障排查
  - Kubernetes 排错
  - etcd 恢复
  - Prometheus 告警
  - NetworkPolicy
  - Ceph
  - Linux 故障
hide:
  - comments
---

# Troubleshooting

> 故障不可避免，但每一次故障都是一次深入理解系统的机会。

运维工作的价值，不仅在于搭建系统，更在于当系统出现异常时，能够快速定位问题、分析根因并恢复服务。

本专题把散落在 [Lab 实验室](../lab/index.md)、[应用交付](../delivery/index.md)、[Linux](../linux/index.md) 中的故障案例按"故障域"重新编排。每篇都尽量保留：为什么会发生、如何定位、如何验证、如何避免再次发生。

---

## 控制面与集群

| 故障现象 | 文章 | 结论 |
|---|---|---|
| etcd 数据丢失、集群不可用 | [删掉一台 master 的 etcd 数据，如何救回集群](../lab/etcd-backup-restore.md) | 120 天零备份；脑裂 + 四轮 join，2 小时 41 分恢复；备份固定到每天凌晨 3 点 |
| 三台 master 只见一个 apiserver target | [apiserver 盲区：Prometheus 只看得见一台](../lab/apiserver-blind-spot.md) | `up=1` 不等于采全；根因是 kubeadm `advertise-address` 的单 master 假设，潜伏 149 天 |
| API Server 全挂，集群还能活多久 | [API Server 全挂，集群还能活多久](../lab/api-server-all-down.md) | 控制面冻结、自愈停摆，但已有 Pod 继续按本地状态运行 |
| apiserver P99 卡在 60 秒 | [Prometheus P99 实测：延迟 60 秒整的背后](../lab/p99-apiserver-latency-60s.md) | WATCH 长连接把分位数推进最后一个有限桶，过滤 WATCH 才看见真实延迟 |
| 控制面组件地址改完没生效 | [bind-address 修复实录](../lab/k8s-bind-address-fix.md) | `sed -i.bak` 的备份文件落进 kubelet 监视目录，旧配置静默覆盖修复 |
| 静态 Pod startTime 停在一个月前 | [静态 Pod startTime 为何重置](../lab/pod-starttime-stuck-for-a-month.md) | 跨对象重建保持不变，kubelet 重启后重置；与 mirror Pod、状态缓存、node sync 有关 |

## 监控与告警

| 故障现象 | 文章 | 结论 |
|---|---|---|
| 9 个 Prometheus target 从第一天就是红的 | [K8s 监控装了 98 天](../lab/k8s-monitoring-red-from-day-one.md) | 监控装好 ≠ 看得见；修 etcd 监控还顺手搞挂了 apiserver 半小时 |
| 告警 25 天没人收到 | [从 null receiver 到飞书推送](../lab/k8s-alerts-ignored-for-25-days.md) | null receiver、协议不兼容、HTTP 200 假成功层层叠加 |
| 邮件告警到底慢多少 | [Alertmanager SMTP 邮件告警实测](../lab/k8s-alerts-email-channel-test.md) | QQ 邮箱端到端只比飞书慢 1.4 秒 |
| 仪表盘全绿但监控有盲区 | [Grafana 第一次认真打开](../lab/grafana-first-open-blind-spot.md) | 盲区的形状只是实例下拉框少两行 |
| Loki 查询报 ring 500 | [Loki 从零装机](../lab/loki-from-zero.md) | Alloy 采集、LogQL、PVC 持久化与 StatefulSet 删 PVC 风险 |
| Prometheus 没有历史指标 | [Mimir 从零装机](../lab/mimir-from-zero.md) | 114 天指标只活在 emptyDir；remote_write 双写断链要逐层排查 |

## 网络与入口

| 故障现象 | 文章 | 结论 |
|---|---|---|
| 同一个名字解析出不同结果 | [K8s DNS 记录着容器的生与死](../lab/k8s-dns-records.md) | ClusterIP / Headless / Pod DNS 三种答案；EndpointSlice 就绪状态决定有没有答案 |
| 不知道该不该上 NetworkPolicy | [NetworkPolicy 判断实录](../lab/networkpolicy-judgement.md) | 三道筛、GNP `order` 裁判权，先开 Log 再上锁 |
| deny-all 后 DNS 也断了 | [NetworkPolicy 上锁实录](../lab/networkpolicy-lockdown.md) | 出站上锁必须给 DNS 留缝；锁认 DNAT 后的 Pod IP |
| LoadBalancer IP 不通、切换慢 | [MetalLB L2 拆机实录](../lab/metallb-l2-teardown.md) | speaker 代为 ARP；节点级 SIGKILL 约 7.5 秒死亡税 |
| Gateway 一直 Accepted=Unknown | [Gateway API 装机实录](../lab/gateway-api-installation.md) | `controllerName` 拼错 90 分钟零反应，拼对 1.3 秒完成收养 |

## 存储与数据

| 故障现象 | 文章 | 结论 |
|---|---|---|
| 杀掉一块 Ceph OSD 会怎样 | [600 秒静坐、1 分钟搬家、0 字节回迁](../lab/ceph-osd-600s-sit-1min-move-0bytes-back.md) | mon 静坐 600 秒后 auto-out；backfill 不足 1 分钟；复活后零回迁 |
| PVC Pending、扩容失败、快照异常 | [Kubernetes Storage 专题](../kubernetes/architecture/storage/index.md) | 供应模式、回收、绑定时机、扩容、快照与克隆的 10 篇拆解 |

## 应用交付

| 故障现象 | 文章 | 结论 |
|---|---|---|
| Waline 起不来、SQLite 报错 | [Waline 开光三幕战](../delivery/waline-3acts.md) | `SQLITE_PATH` 被当目录、就绪门禁死锁、JWT 缺失、exit 137 |
| 滚动发布出现闪断 | [滚动发布第一课](../delivery/rolling-update-first-lesson.md) | 300 请求闪断 2/300 → 0/300；readiness + preStop 钉住 5.5 秒退场 |
| 评论写入要 3-5 秒，面板指向 Ceph | [哨兵报的警，凶手不在存储](../delivery/sentinel-alerts-but-culprit-not-in-storage.md) | 真凶是 Akismet 与 OAuth 两笔外网税；内网化后热态 GET 3-9ms |
| ArgoCD 显示 OutOfSync 却不动 | [影子站进 GitOps](../delivery/gitops-drift-20min.md) | automated ≠ selfHeal；开 selfHeal 后 1 秒拉平，GitOps 管不到 git 外的依赖 |

## Linux 系统

| 故障类型 | 入口 | 内容 |
|---|---|---|
| 系统启动、服务、磁盘、网络等综合故障 | [Linux 系统故障排除](../linux/base-system/troubleshooting.md) | 常见系统故障的定位方法 |
| 网络不通、DNS、路由、NAT | [Linux 网络概览](../linux/network/index.md) | 协议栈、路由、iptables / nftables、conntrack |
| 磁盘满、文件系统损坏、LVM 异常 | [Linux 存储概览](../linux/storage/index.md) | 磁盘、分区、文件系统、LVM 与 NFS |
| CPU 高、内存涨、IO 抖动 | [Linux 性能优化概览](../linux/performance/index.md) | USE / TSA 方法论与 CPU / 内存深度解析 |
| SSH 暴力破解、权限与审计 | [Linux 安全基础](../linux/security/index.md) | SSH 加固、Fail2Ban、SELinux、auditd |

---

## 排查方法论

在大多数情况下，故障排查遵循以下流程：

```text
现象发现
    ↓
信息收集
    ↓
问题定位
    ↓
根因分析
    ↓
解决方案
    ↓
复盘总结
```

几条来自实际事故的硬规则：

- **面板指认 ≠ 定罪**：归因必须过服务端时间线或源码，Ceph 就曾被慢写面板冤枉两次。
- **target up ≠ 采全**：`up=1` 只说明这一个 target 活着，不说明该采的实例都在。
- **告警发出 ≠ 收到**：HTTP 200 也可能是假成功，要用回执和指标验收。
- **看见日志 ≠ 查得到**：Loki 也会漏采，关键结论要过第二个独立来源。
- **修复生效 ≠ 配置正确**：备份文件、旧缓存和监视目录都可能让修复静默失效。

---

## 持续更新

故障案例会继续从 Lab 和交付实录中沉淀到这里。如果你正在排查类似问题，建议先读对应专栏的完整复盘，再看结论表——**过程比答案更值得复用**。

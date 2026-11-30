---
title: Kubernetes Control Plane 专题：API Server、Scheduler、Controller Manager 与 etcd
description: Kubernetes 控制平面 5 篇原理文章：API Server 请求链路、Scheduler 调度决策、Controller Manager 控制循环、etcd 一致性与为什么不能直接修改 etcd。
keywords:
  - Kubernetes 控制平面
  - API Server
  - Scheduler
  - Controller Manager
  - etcd
  - Raft
---

# Control Plane 专题

控制平面负责维护 Kubernetes 的“期望状态”，是集群的大脑。这里归档了 API Server、Scheduler、Controller Manager 与 etcd 的核心原理文章。

## 文章索引

| 文章 | 回答的问题 | 关键内容 |
|---|---|---|
| [API Server](api-server.md) | 所有请求为什么都要经过它？ | 认证、鉴权、准入控制、etcd 存储、Watch 机制、Pod 创建流程 |
| [Scheduler](scheduler.md) | Pod 是如何选择节点的？ | 调度流程、Filter / Score、NodeSelector、亲和性、Taint / Toleration、Pending |
| [Controller Manager](controller-manager.md) | 控制器如何把状态拉回期望值？ | Deployment / ReplicaSet / Node / Job Controller 与调谐循环 |
| [etcd](etcd.md) | 集群状态为什么必须放在这里？ | 数据模型、Raft、Leader 选举、备份恢复与生产实践 |
| [为什么不能直接修改 etcd？](why-not-directly-modify-etcd.md) | 绕过 API Server 会怎样？ | 一致性、Watch、Admission、缓存同步与控制器设计 |

## 推荐阅读顺序

1. 先读 [API Server](api-server.md)，建立"一切请求走同一个入口"的模型。
2. 再读 [etcd](etcd.md)，理解状态如何持久化、为什么不能绕过 API Server。
3. 接着读 [Scheduler](scheduler.md) 与 [Controller Manager](controller-manager.md)，看集群如何决策和自愈。
4. 最后读 [为什么不能直接修改 etcd？](why-not-directly-modify-etcd.md)，把前面的机制串起来。

## 实战与故障

- [K8s 1.36 etcd 备份与恢复](../../../lab/etcd-backup-restore.md)：删掉一台 master 的 etcd 数据，2 小时 41 分救回集群。
- [apiserver 盲区](../../../lab/apiserver-blind-spot.md)：三台 master 只有一个 target，149 天无人发现。
- [API Server 全挂，集群还能活多久](../../../lab/api-server-all-down.md)：控制面冻结后，已有 Pod 为什么继续运行。

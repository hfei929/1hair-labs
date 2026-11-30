---
title: Kubernetes - 1HairLabs
description: Kubernetes 知识库，涵盖集群架构、核心组件、网络与存储、高可用部署、资源管理与生产环境最佳实践，从实验环境到生产集群的完整实践记录。
hide:
  - comments
---

# Kubernetes

从实验环境到生产集群，记录 Kubernetes 的学习、实践与故障处理过程。

Kubernetes 是当前云原生领域最重要的基础设施平台之一，也是现代平台工程的核心。本专题涵盖集群部署、架构原理、高可用设计、资源管理、故障排查与生产环境实践。

---

## 快速入门

刚接触 Kubernetes？不确定从哪里开始？

👉 [K8s 从入门到上线完整路线](K8s-beginner-to-production.md) — 一篇讲清从"听说过 K8s"到"能独立上线项目"的完整路径，包含学习顺序、实战路线和避坑指南。

| 你的阶段 | 推荐阅读 |
|---|---|
| 新手（第 1~3 阶段） | Linux 基础 → Docker → K8s 核心对象（Pod / Deployment / Service） |
| 进阶（第 4~5 阶段） | ConfigMap / Ingress / HPA / Prometheus 监控 |
| 提升（第 6~7 阶段） | 生产实践 → 高可用架构 → [应用交付](../delivery/index.md) → 上线 |

---

## 内容索引

### 架构原理

理解架构是理解 Kubernetes 一切行为的前提。先读 [架构原理总览](architecture/index.md)，再按五个子专题展开，目前共 36 篇正文。

| 子专题 | 篇数 | 内容 | 入口 |
|---|---|---|---|
| Control Plane | 5 | API Server、Scheduler、Controller Manager、etcd，以及"为什么不能直接改 etcd" | [进入](architecture/control-plane/index.md) |
| Node & Runtime | 7 | Worker Node、Pod 生命周期、kubelet SyncLoop、CRI、containerd 到 runc | [进入](architecture/node/index.md) |
| Network | 9 | CNI、Service、Ingress、Calico BGP、ClusterIP 链路、CoreDNS、SNAT | [进入](architecture/network/index.md) |
| Storage | 10 | PV/PVC/StorageClass、CSI、供应模式、回收、扩容、快照与克隆 | [进入](architecture/storage/index.md) |
| API 资源 | 5 | [工作负载](architecture/resources/workloads.md) · [API 资源](architecture/resources/api-resources.md) · [安全资源](architecture/resources/security.md) · [服务资源](architecture/resources/server-resources.md) · [其他资源](architecture/resources/other-resources.md) | [资源总览](architecture/resources/workloads.md) |

重点文章：

| 文章 | 说明 |
|---|---|
| [API Server](architecture/control-plane/api-server.md) | 集群统一入口：认证、鉴权、准入与 Watch |
| [etcd](architecture/control-plane/etcd.md) | Raft、Leader 选举与集群状态存储 |
| [Pod 生命周期源码解析](architecture/node/pod-lifecycle.md) | 从 kubectl create 到容器真正运行 |
| [Kubelet SyncLoop](architecture/node/kubelet-syncloop.md) | Reflector、PodWorkers 与 SyncPod 调谐循环 |
| [一行 curl 的完整旅程](architecture/network/curl-full-link.md) | DNS → iptables → conntrack → Calico 全链路 |
| [PV、PVC、StorageClass](architecture/storage/pv-pvc-storageclass.md) | 三个对象到底谁管谁 |

### 部署实战

| 文章 | 说明 |
|---|---|
| [Docker 与 Docker Compose](practice/docker.md) | 容器运行时基础 |
| [单 Master 集群部署](practice/single-master-deployment.md) | 从零搭建第一套 K8s 集群（撰写中） |
| [从单 Master 到 HA](practice/single-master-to-ha.md) | 一次架构演进的完整思考 |
| [HA 集群实践](practice/ha-cluster.md) | HAProxy + Keepalived + 3 Master 落地 |
| [集群升级实战](practice/cluster-upgrade.md) | 1.34 → 1.36 零停机升级与回滚 |

### 最佳实践

| 文章 | 说明 |
|---|---|
| [从入门到生产](K8s-beginner-to-production.md) | 学习顺序、实战路线与避坑指南 |
| [Requests vs Limits](practice/requests-vs-limits.md) | 调度信号与运行时限制的区别，含 1.36 新特性 |
| [计算资源优化](practice/resource-optimization.md) | 用 Prometheus + Grafana 定位限流、OOM 与浪费 |
| [kubectl drain 到底做了什么](practice/kubectl-drain.md) | Eviction API、PDB 与节点维护 |
| [完整部署私有云经验总结](practice/10-takeaways.md) | 生产环境踩坑总结 |

### 工具生态

| 文章 | 说明 |
|---|---|
| [K9s](tools/k9s.md) | 终端 K8s 管理工具 |
| [Headlamp](tools/headlamp.md) | Web UI 集群管理工具 |
| [KYAML](tools/kyaml.md) | K8s 1.36 的 YAML 约束与格式化实测 |

### 故障与实战

架构文章讲"应该怎样"，实验和交付文章讲"实际会怎样"：

| 专栏 | 内容 |
|---|---|
| [Lab 实验室](../lab/index.md) | 23 篇实测：etcd 备份恢复、监控盲区、告警失联、滚动发布、Ceph OSD、NetworkPolicy、Gateway API |
| [应用交付](../delivery/index.md) | 5 篇影子站实录：CI 构建、Waline 落地、滚动发布、慢写排查、ArgoCD GitOps |
| [可观测性](../observability/index.md) | Prometheus / Grafana / Alertmanager / Loki / Tempo / SLO |
| [故障排查](../troubleshooting/index.md) | 按故障域整理的案例库：控制面、监控告警、网络入口、存储、交付与 Linux |

---

## 学习顺序

```mermaid
flowchart TD
    A[集群架构<br>API Server · ETCD · Scheduler] --> B[核心对象<br>Pod · Deployment · Service]
    B --> C[网络<br>CNI · Ingress · Kube Proxy]
    C --> D[存储<br>PV · PVC · CSI]
    D --> E[安全<br>RBAC · SecurityContext]
    E --> F[部署实践<br>单 Master → HA]
    F --> G[资源管理<br>Requests · Limits · 调优]
    G --> H[发布与运维<br>CI/CD · GitOps · 故障排查]

    style A fill:#e0e7ff,stroke:#4f46e5
    style B fill:#dbeafe,stroke:#2563eb
    style C fill:#fef3c7,stroke:#d97706
    style D fill:#fce7f3,stroke:#db2777
    style E fill:#fee2e2,stroke:#dc2626
    style F fill:#d1fae5,stroke:#059669
    style G fill:#fef3c7,stroke:#d97706
    style H fill:#f3f4f6,stroke:#64748b
```

详细的分阶段学习路线 → [Kubernetes 学习路线](roadmap.md)

---

## 后续计划

已经写过的不再重复，剩余方向：

| 方向 | 规划内容 |
|---|---|
| 网络 | Service Mesh、Gateway API 生产化、Ingress 迁移 |
| 存储 | Ceph / Rook 生产化、备份与灾备、存储性能测试 |
| 调度 | Pod Pending、亲和性冲突、QoS 与驱逐 |
| 安全 | Pod Security Standards、镜像扫描、OPA Gatekeeper |
| 多集群 | Cluster API、集群灾备与联邦管理 |

---
title: Kubernetes Storage 专题：PV、PVC、CSI、快照与卷克隆
description: Kubernetes 存储 10 篇系列文章：从 PV / PVC / StorageClass 三个对象，到静态与动态供应、回收策略、VolumeBindingMode、扩容、VolumeSnapshot 与卷克隆，再到 NFS CSI 组件拆解。
keywords:
  - Kubernetes 存储
  - PV PVC
  - StorageClass
  - CSI
  - VolumeSnapshot
  - 卷克隆
  - NFS
---

# Storage 专题

存储是 Kubernetes 让容器应用「可持续运行」的关键能力：Pod 是临时的，删除重建后容器内的数据就没了，持久化数据必须落到 Pod 之外。

本专题按「**先搞懂对象 → 再动手验证 → 最后拆开 CSI**」组织，读完既能上手，也能讲清每一步为什么。

## 系列文章

| 篇 | 文章 | 定位 | 读完你能收获 |
|---|---|---|---|
| 1 | [Kubernetes 存储资源](storage.md) | 概念总览 | PV / PVC / StorageClass / VolumeSnapshot 各自是什么、什么关系 |
| 2 | [PV、PVC、StorageClass 三对象](pv-pvc-storageclass.md) | 动手实战 | local-path 动态供给、WaitForFirstConsumer、Delete vs Retain |
| 3 | [CSI 到底拆了什么？](csi-nfs-components.md) | 深度拆解 | 部署 NFS CSI，数清容器与 sidecar，attachRequired 为什么缺席 |
| 4 | [动态供应 vs 静态供应](static-vs-dynamic-provisioning.md) | 机制对比 | volumeHandle、reclaimPolicy 与 NFS 数据回收，写错寻址信息会怎样 |
| 5 | [reclaimPolicy 与 onDelete](ondelete-two-layer-reclaim.md) | 两层回收 | retain / delete / archive 对 PVC、PV 和 NFS 子目录的影响 |
| 6 | [VolumeBindingMode](volume-binding-mode.md) | 绑定时机 | Immediate vs WaitForFirstConsumer，PVC Pending 不一定是错的 |
| 7 | [allowVolumeExpansion](allow-volume-expansion.md) | 在线扩容 | API Server、external-resizer、kubelet 三关如何协同 |
| 8 | [VolumeSnapshot](volume-snapshot-nfs.md) | 快照 | NFS 驱动如何把快照做成 tar.gz，恢复时的内存与 OOM 风险 |
| 9 | [卷克隆](volume-clone.md) | 数据复制 | dataSource 与 copyFromVolume，kind 写错会静默 Bound 出空卷 |
| 10 | [PVC 毫秒级时间线拆解](pvc-timeline-ms-breakdown.md) | 性能实测 | 一个 PVC 从创建、绑定、挂载到删除的 563ms 全链路 |

## 推荐阅读顺序

```mermaid
flowchart LR
    A["概念<br/>存储资源总览"] --> B["动手<br/>PV/PVC/StorageClass"]
    C["环境准备<br/>Linux NFS 服务"] --> D["机制<br/>供应模式与回收"]
    B --> D
    D --> E["细节<br/>绑定 · 扩容 · 快照 · 克隆"]
    E --> F["实测<br/>毫秒级时间线"]
```

- 第一次接触，从 [Kubernetes 存储资源](storage.md) 开始理清概念。
- 想动手验证绑定流程，读 [PV、PVC、StorageClass 三对象](pv-pvc-storageclass.md)。
- 要跑 CSI 实战，先按 [Linux NFS 服务安装（Debian 13）](../../../linux/storage/nfs-server-debian13.md) 搭好 NFS 服务端，再读 [CSI 到底拆了什么？](csi-nfs-components.md)。
- 按 4 → 9 的顺序读完供应、回收、绑定、扩容、快照与克隆，最后用毫秒级时间线收口。

## 前置知识

- [Linux 存储基础概览](../../../linux/storage/index.md) — 磁盘、分区、文件系统、LVM
- [Linux 磁盘挂载与 LVM 配置实战](../../../linux/storage/disk-mount-lvm.md) — 数据盘分区与格式化

## 实战与故障

- [杀一块 Ceph OSD](../../../lab/ceph-osd-600s-sit-1min-move-0bytes-back.md)：600 秒 auto-out、1 分钟回填、0 字节回迁。
- [影子站第一位居民：Waline 开光三幕战](../../../delivery/waline-3acts.md)：Ceph RBD PVC 第一次承接真实业务数据。

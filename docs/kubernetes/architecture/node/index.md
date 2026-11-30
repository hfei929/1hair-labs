---
title: Kubernetes Node 与运行时专题：kubelet、CRI、containerd 与 Pod 生命周期
description: Kubernetes 节点层 7 篇原理文章：Worker Node 架构、Pod 生命周期、kubelet 与 SyncLoop、CRI、CRI gRPC 调用、containerd 到 runc 的完整执行链路。
keywords:
  - Kubernetes Node
  - kubelet
  - CRI
  - containerd
  - runc
  - Pod 生命周期
---

# Node 与运行时专题

Node 与运行时是 Kubernetes 最接近“实际执行层”的部分。这里的文章聚焦“容器到底是怎样在节点上被创建、管理和销毁的”。

## 文章索引

| 文章 | 回答的问题 | 关键内容 |
|---|---|---|
| [Worker Node 架构](worker-node.md) | Pod 到底是谁创建的？ | 节点职责、kubelet / CRI / Runtime 的分工与完整执行链路 |
| [Pod 生命周期源码解析](pod-lifecycle.md) | Pending 到 Running 经历了什么？ | API Server、Scheduler、kubelet、CRI、containerd 的协作 |
| [Kubelet](kubelet.md) | 节点上的核心管家在做什么？ | Pod 创建、节点注册、状态上报、健康检查、生命周期管理 |
| [Kubelet SyncLoop](kubelet-syncloop.md) | kubelet 如何持续调谐？ | Reflector List+Watch、PodWorkers、SyncPod、PLEG |
| [CRI](cri.md) | kubelet 如何创建容器？ | CRI 接口、Docker / containerd / CRI-O、OCI 与 runc 的关系 |
| [CRI gRPC 调用详解](cri-grpc-deep.md) | 一次 CRI 调用包含什么？ | RunPodSandbox、CreateContainer、StartContainer 的请求与返回 |
| [containerd 创建容器全过程](containerd-from-cri-to-runc.md) | CRI 之后发生了什么？ | CRI Plugin、Container、Task、Snapshotter 到 runc 启动 |

## 推荐阅读顺序

1. [Worker Node 架构](worker-node.md) 建立节点层全景。
2. [Pod 生命周期源码解析](pod-lifecycle.md) 把控制面与节点层串起来。
3. [Kubelet](kubelet.md) → [Kubelet SyncLoop](kubelet-syncloop.md)，理解持续调谐。
4. [CRI](cri.md) → [CRI gRPC 调用详解](cri-grpc-deep.md) → [containerd 创建容器全过程](containerd-from-cri-to-runc.md)，一路走到 runc。

## 实战与故障

- [Kubernetes 静态 Pod startTime 解析](../../../lab/pod-starttime-stuck-for-a-month.md)：为什么跨对象重建不变，却会在 kubelet 重启后重置。
- [API Server 全挂，集群还能活多久](../../../lab/api-server-all-down.md)：kubelet 在控制面失联后如何继续管理已有 Pod。

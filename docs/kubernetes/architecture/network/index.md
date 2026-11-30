---
title: Kubernetes Network 专题：CNI、Service、Ingress 与全链路拆解
description: Kubernetes 网络 9 篇原理文章：CNI 与 Pod 网络创建、kube-proxy、ClusterIP、CoreDNS、Calico BGP、SNAT 三种场景、一行 curl 的完整旅程与 Ingress。
keywords:
  - Kubernetes 网络
  - CNI
  - Service
  - ClusterIP
  - kube-proxy
  - CoreDNS
  - Calico BGP
  - Ingress
---

# Network 专题

网络是 Kubernetes 里最容易让人“看起来懂、实际又绕”的部分。这里聚焦 Pod 网络、Service 网络、Ingress 入口以及 CNI 插件的原理。

## 文章索引

| 文章 | 回答的问题 | 关键内容 |
|---|---|---|
| [CNI](cni.md) | Pod 网络如何接入？ | CNI 规范、插件执行机制、Overlay（VXLAN）与 Underlay（BGP） |
| [Pod 网络创建全过程](pod-network-creation.md) | 从 RunPodSandbox 到 veth pair | kubelet → CRI → containerd → CNI 的调用链 |
| [Kube Proxy](kube-proxy.md) | Service 流量如何转发？ | Service / EndpointSlice 控制面与 iptables / IPVS 数据面 |
| [ClusterIP 链路拆解](clusterip-link-deep.md) | ClusterIP 为什么 ping 不通？ | KUBE-SERVICES 到 KUBE-SVC 的 iptables 链路 |
| [CoreDNS：Service 域名如何解析](service-dns-to-clusterip.md) | 名字如何变成 ClusterIP？ | resolv.conf、ndots:5、CoreDNS 与 kube-dns Service |
| [一行 curl 的完整旅程](curl-full-link.md) | 一个请求实际走了哪条路？ | DNS → iptables → conntrack → Calico，cold 192ms vs warm 3ms |
| [Calico BGP 跨节点通信](calico-bgp.md) | 跨节点 Pod 如何互通？ | BGP、BIRD、confd、Felix 与 IPIP 封包解包 |
| [SNAT 三种场景](snat-three-scenarios.md) | 哪些流量会被改写源地址？ | Pod hairpin、节点访问 Service、NodePort 外部流量 |
| [Ingress](ingress.md) | 七层入口如何工作？ | Ingress Controller、域名、HTTPS 证书与反向代理 |

## 推荐阅读顺序

1. 先读 [CNI](cni.md) 与 [Pod 网络创建全过程](pod-network-creation.md)，理解 Pod 如何拿到网络。
2. 再读 [Kube Proxy](kube-proxy.md) → [ClusterIP 链路拆解](clusterip-link-deep.md) → [CoreDNS](service-dns-to-clusterip.md)，理解 Service。
3. 然后读 [Calico BGP](calico-bgp.md) 与 [SNAT 三种场景](snat-three-scenarios.md)，补齐跨节点与地址改写。
4. 最后用 [一行 curl 的完整旅程](curl-full-link.md) 把所有环节串起来，再读 [Ingress](ingress.md) 进入七层。

## 实战与故障

- [一个名字的三种答案：K8s DNS 记录](../../../lab/k8s-dns-records.md)：ClusterIP、Headless、Pod DNS 与 ndots:5 的税。
- [NetworkPolicy 上锁实录](../../../lab/networkpolicy-lockdown.md) 与 [判断实录](../../../lab/networkpolicy-judgement.md)：deny-all、白名单、DNS 例外与 GNP order。
- [MetalLB L2 拆机实录](../../../lab/metallb-l2-teardown.md)：LoadBalancer IP 的 ARP 应答与故障切换。
- [Gateway API 装机实录](../../../lab/gateway-api-installation.md)：controllerName 沉默 90 分钟，换门只用 1.3 秒。

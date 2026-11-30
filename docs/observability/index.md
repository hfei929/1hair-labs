---
title: 可观测性（Observability）：Metrics · Logs · Traces | 1Hair Labs
description: 以 Prometheus + Grafana + Loki + Tempo + OpenTelemetry 为核心的可观测性体系建设，涵盖三支柱架构、SLO/SLI 可靠性工程、Kubernetes 集群监控与告警设计。
keywords:
  - 可观测性
  - Observability
  - Metrics
  - Logs
  - Traces
  - SLO
  - Prometheus
  - Grafana
---

# 可观测性：Metrics · Logs · Traces

## 前言

没有可观测性的系统，等于在黑暗中驾驶。

传统「监控」告诉你 CPU 高了、内存满了。但**可观测性**回答更高阶的问题：**用户正在经历什么？是什么导致了这个异常？如何在不看代码的情况下定位根因？**

本栏目基于 Grafana LGTM 技术栈（Loki + Grafana + Tempo + Mimir/Prometheus），结合 OpenTelemetry 统一采集标准，覆盖从 Metrics 到 Logs 到 Traces 的完整可观测性体系。

---

## 三支柱架构

```mermaid
flowchart TB
    subgraph 采集层
        OTel[OpenTelemetry Collector<br>统一数据采集]
    end

    subgraph 存储层
        PROM[(Prometheus / Mimir<br>Metrics 时序)]
        LOKI[(Loki<br>Logs 日志)]
        TEMPO[(Tempo<br>Traces 链路)]
    end

    subgraph 展示层
        GRAF[Grafana<br>统一可视化与告警]
    end

    OTel -->|Metrics| PROM
    OTel -->|Logs| LOKI
    OTel -->|Traces| TEMPO

    PROM & LOKI & TEMPO --> GRAF

    style OTel fill:#fef3c7,stroke:#d97706
    style GRAF fill:#e0e7ff,stroke:#4f46e5
```

| 支柱 | 解决的问题 | 核心工具 | 本栏目 |
| :---: | --- | --- | :---: |
| **Metrics** | 系统现在状态如何？是否异常？ | Prometheus + Grafana | ✅ |
| **Logs** | 发生了什么事件？为什么出错？ | Loki + Alloy / Promtail | ✅ |
| **Traces** | 请求在哪一步卡住了？ | Tempo / Jaeger | ✅ |

---

## 栏目导航

### Metrics 支柱

| 文章 | 说明 |
| --- | --- |
| [Prometheus 监控体系](prometheus.md) | 架构、PromQL、Service Discovery、Recording Rules |
| [Grafana 可视化](grafana.md) | Dashboard 设计、多数据源、Provisioning |
| [Alertmanager 告警](alertmanager.md) | 路由树、分组抑制、告警分级、噪音治理 |
| [K8s 集群健康检查](k8s-cluster-health-check.md) | 控制平面 → 节点 → Pod 三层核心指标指南 |

### Logs 支柱

| 文章 | 说明 |
| --- | --- |
| [Loki 日志聚合](loki.md) | 架构、Promtail 采集、LogQL 查询、Grafana 集成；生产实测使用 Alloy，见下方 Lab 文章 |

### Traces 支柱

| 文章 | 说明 |
| --- | --- |
| [分布式追踪](tracing.md) | Span/Trace/Context Propagation、Tempo、Jaeger |

### 统一可观测性

| 文章 | 说明 |
| --- | --- |
| [OpenTelemetry](opentelemetry.md) | 统一采集标准、Collector、自动埋点 |
| [SLO / SLI / Error Budget](slo-sli.md) | 可靠性工程、错误预算、发布决策 |

---

## 实战与故障复盘

原理之外，Lab 实验室记录了一整套真实装机与翻案过程。想先看"监控是怎么骗人的"，从这几篇开始：

| 文章 | 现象 | 核心结论 |
|---|---|---|
| [K8s 监控装了 98 天：9 个 target 从第一天就是红的](../lab/k8s-monitoring-red-from-day-one.md) | 控制面 target 长期 down，Alertmanager receiver 是 `"null"` | 监控装好 ≠ 看得见；58 个 up 也可能藏着假象 |
| [Alertmanager 告警 25 天没人收到](../lab/k8s-alerts-ignored-for-25-days.md) | null receiver、协议不兼容、HTTP 200 假成功 | 告警发出 ≠ 收到，要用回执验收 |
| [Alertmanager SMTP 邮件告警实测](../lab/k8s-alerts-email-channel-test.md) | QQ 邮箱通道 | 邮件端到端只比飞书慢 1.4 秒 |
| [Prometheus P99 实测：apiserver 延迟 60 秒整](../lab/p99-apiserver-latency-60s.md) | P99 顶在 60 秒 | WATCH 长连接把分位数推进最后一个有限桶 |
| [apiserver 盲区：三台 master 只看得见一台](../lab/apiserver-blind-spot.md) | 一个 target 且 `up=1`，持续 149 天 | Endpoints 缺失 + kubeadm `advertise-address` 单 master 假设 |
| [Grafana 第一次认真打开](../lab/grafana-first-open-blind-spot.md) | 28 个仪表盘盲区期间照样绿 | 盲区的形状只是实例下拉框少两行 |
| [Loki 从零装机](../lab/loki-from-zero.md) | Alloy 采集、ring 500、PVC 持久化 | 日志的三层记忆与 StatefulSet 删 PVC 风险 |
| [Mimir 从零装机](../lab/mimir-from-zero.md) | 114 天指标只活在 emptyDir | remote_write 七层断链与 compactor / deletion-mark 生命周期 |

---

## Grafana LGTM 技术栈

LGTM 是 Grafana Labs 提出的全套可观测性方案：

| 组件 | 角色 | 类比 |
| --- | --- | --- |
| **L**oki | 日志聚合 | 轻量版 Elasticsearch |
| **G**rafana | 统一可视化 | — |
| **T**empo | 分布式追踪 | 轻量版 Jaeger |
| **M**imir / Prometheus | Metrics 存储 | 水平扩展的 Prometheus |

四者共享 Grafana 作为统一前端，通过 `traceID` 等关联字段实现 Metrics → Logs → Traces 一键跳转。

---

## 排障联动流程

```mermaid
flowchart LR
    DASH[Grafana Dashboard<br>P99 延迟告警] -->|点击异常时间| LOG[Loki 日志<br>查看错误日志]
    LOG -->|traceID 跳转| TRACE[Tempo Trace<br>定位慢 Span]
    TRACE -->|定位到| FIX[具体服务/方法]

    style DASH fill:#fee2e2,stroke:#dc2626
    style FIX fill:#d1fae5,stroke:#059669
```

---

## 小结

| 问题 | 看什么 |
| --- | :---: |
| 系统健康吗？ | Metrics（Prometheus） |
| 为什么 500？ | Logs（Loki） |
| 为什么慢？ | Traces（Tempo） |
| 怎么采集？ | OpenTelemetry |
| 多可靠够用？ | SLO / Error Budget |

> 监控告诉你「有病」，可观测性告诉你「病在哪、多严重、怎么治」。
> —— 1HairLabs


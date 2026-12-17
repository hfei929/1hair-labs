---
title: 应用交付（CI/CD）：从源码构建到 GitOps 自动化发布
description: 应用交付（CI/CD）实践栏目：以 1hairlabs.cn 为蓝本，在 Kubernetes 1.36.1 集群里构建同构影子站，六篇实测串起 GitHub Actions 构建、自托管 runner 内网构建、GHCR 与 Harbor 双仓搬运、StatefulSet 部署、滚动发布、慢写排查，直到 ArgoCD GitOps 收官。
keywords:
  - 应用交付
  - CI/CD
  - GitHub Actions
  - self-hosted runner
  - Gitea
  - Harbor 镜像仓库
  - Kubernetes 部署
  - StatefulSet
  - 滚动发布
  - 零闪断
  - GitOps
  - ArgoCD
  - selfHeal
hide:
  - comments
---

# 应用交付：从源码构建到 GitOps 自动化发布

生产站 1hairlabs.cn 永久跑在 Cloudflare Pages 上，不动它。练兵的场地在集群里：同一个仓库、同一份构建，在 worker03 上跑一套完全同构的「影子站」——改一处，两边拿到的是同一个版本。

这样安排的理由很实际：**发布要有真实的消费方**。没有第二套环境接着镜像，就练不到"源码变了之后镜像怎么出去、新版本怎么上、出问题怎么退"。

主线五篇从 CI 一路走到 GitOps 收官（原计划的 Harbor 复活记拆进了滚动发布与慢写排查两篇）；D 线从第六篇开始补生产化装备：第一篇把构建厂搬进机房，第二篇把镜像漏洞门禁接进流水线：

```mermaid
flowchart LR
    A["源码<br/>GitHub"] --> B["自托管 runner<br/>k8s-harbor VM"]
    A -. "mirror" .-> E["gitea<br/>图纸镜像"]
    E -->|"内网 checkout"| B
    B -->|"Trivy gate 3s"| C["镜像安检<br/>CRITICAL/HIGH"]
    C -->|"localhost push"| D["Harbor<br/>内网 192.168.114.136"]
    E --> F["ArgoCD<br/>automated + selfHeal"]
    D --> F
    F --> G["影子站<br/>worker03"]
```

图纸链和成品链各管各的，在人身上只交汇一次：那次 `git push`。现在连构建本身也不出机房了。

## 影子站现在有什么

| 居民 | 形态 | 位置 |
|---|---|---|
| 静态站点 | Deployment ×2（`imagePullPolicy: Always`）+ NodePort 30002 | worker03，已 GitOps 接管 |
| Waline 评论系统 | StatefulSet ×1 + Ceph RBD PVC（`data-waline-0`，2Gi）+ NodePort 30001 | worker03 |
| user-sim | Deployment，每 20 秒 GET 首页、每 360 秒发一条评论 | worker03 |
| ArgoCD | v3.6.2 非 HA，NodePort 30003 / 30004 | 集群内，盯着 gitea 里的 `deploy/` |

## 链路走到哪了

按 CI/CD 五阶段记账，只记实测通过的：

| 阶段 | 状态 | 说明 |
|---|---|---|
| 源码管理 | ✅ | GitHub 仓库是唯一真相；gitea 内网 mirror 同时供 ArgoCD 图纸与 runner checkout |
| CI 构建 | ✅ | 自托管 runner（k8s-harbor VM）41 秒跑绿：gitea 内网 checkout → `mkdocs build` → `docker build` → push localhost Harbor 7 秒 |
| 制品库 | ✅ | Harbor（内网 `192.168.114.136`）为主；GHCR 保留为历史版本与外网备份 |
| CD 部署 | ✅ | ArgoCD `automated` + `selfHeal`：改 manifest → push → 集群自动拉平 |
| 运行时运维 | ✅ | 监控、日志、告警三件套 + Ceph 存储 + user-sim 常驻流量 |

至此五格全绿。剩下的不是"能不能发布"，而是发布治理：什么该进 git、漂移谁来管、依赖关系怎么显式化。

## 系列文章

| 篇 | 文章 | 事故与结论 |
|---|---|---|
| 1 | [从零点亮 CI：GitHub Actions 构建站点镜像，和两个半小时的海关仓](ci-lightup.md) | 空 requirements.txt、`content digest not found`（provenance 套娃）用 `--provenance=false` 破案、GHCR → Harbor 跨境搬运两小时二十七分——镜像第一次有了流水线出身 |
| 2 | [影子站第一位居民：Waline 开光三幕战](waline-3acts.md) | `SQLITE_PATH` 被当成目录、StatefulSet 就绪门禁死锁、SQLite 分支不兜底 `JWT_TOKEN`、exit 137 与探针超时——有状态应用入住 K8s，细节全在探针、卷和滚动门禁上 |
| 3 | [滚动发布第一课：进度条说只传了 14.7KB，Harbor 磁盘躺着 147MB](rolling-update-first-lesson.md) | 300 个请求打点下闪断 2/300 → 1/300 → 0/300；`kubectl rollout undo` 的 revision 语义、readiness 与 preStop 钉住的 5.5 秒退场时序——"无状态"也不是免检的 |
| 4 | [哨兵报的警，凶手不在存储：一场持续 20 小时的慢写冤案](sentinel-alerts-but-culprit-not-in-storage.md) | 面板咬定 Ceph RBD，逐层排除后真凶是 Akismet 默认 key（约 1.7 秒/笔）与 OAuth middleware（约 0.3-0.55 秒/请求）两笔外网税；内网化后热态 GET 3-9ms、POST 71-75ms——面板指认 ≠ 定罪，默认联网是隐形雷区 |
| 5 | [影子站进 GitOps：漂移挂了 20 分钟没人管，开关一开 1 秒拉回](gitops-drift-20min.md) | ArgoCD 接管后 `automated` 只响应 git 变更，纯运行时漂移挂了 20 分钟；开 `selfHeal` 后 1 秒拉平。彩蛋是回滚旧镜像拆掉 Waline 的 OAuth 路由，21 次重启——GitOps 管不到 git 外的依赖 |
| 6 | [把构建厂搬进机房：self-hosted runner 落地记，两个半小时的搬运税归零](self-hosted-runner.md) | GHCR 跨境慢腿 8841.8 秒 → 自托管 runner 41 秒构建、localhost 推送 7 秒；exit 128（删自己脚下的目录）、exit 127（没有 trixie 产物 / PEP 668 / user PATH），以及 job Queued 不丢的 systemd 实验 |
| 7 | [K8s 镜像上架前的安检门：Trivy 扫描进流水线，第一个拦下的是自家镜像](trivy-gate.md) | 140MB 漏洞库与 962MB Java DB 在断外网机房里的供血、超时、tmpfs 与代理源实测；自家镜像 114 个洞、nginx 1.20.0 422 个洞，CRITICAL/HIGH gate 在 39 秒流水线里拦住 bad image |
| 8 | [影子站镜像锁定：docs 没改一个字，digest 却换了两次](image-locking.md) | 底座镜像 pin digest、requirements.txt 锁定 Python 渲染依赖、Gitea mirror 与 GitHub Actions 的双时空同步；把 digest 变化从环境漂移重新收束为可归因的内容变化 |
| 9 | [镜像瘦身实录：每次发文 147MB 变 26MB，中间还翻了一次车](image-slimming.md) | 按栏目拆出稳定图片层、保留动态站点内容层；第二次发文验证增量传输从 147,335,579B 降到 26,548,473B，下降 5.6 倍，并记录首次分层翻车与跨构建复用结果 |

> 一句话串起来：①让代码自己变成镜像，②让带记忆的应用住进集群，③让新版本换得无感，④让性能归因回到源码，⑤让 git 决定集群的状态，⑥让构建不再出国，⑦让坏产物在进仓前被拦下。

## 挂账与下一程

- **waline / user-sim git 化**：GitOps 目前只做了 site 最小闭环，Waline 陪葬案就是"没进 git 的东西连死活都没人管"的代价
- **开 prune**：资源删除仍是手工，等两个 manifest 进 git 后做一次"删掉 manifest 集群里跟着消失"的演示
- **镜像标签锁定 / Image Updater**：锁定依赖与基础镜像 digest；让经过 gate 的新 image tag 自动回写 git
- **构建环境版本锁定**：内网 runner 没有"每次全新容器"的隔离，docs 没改也可能构建出不同 digest
- **灰度发布**：读者会不会看见 404，滚动之外的第二种发布姿势

## 相关栏目

- [Lab 实验室](../lab/index.md)：故障演练与测试集群生产化改造的全部家底
- [可观测性](../observability/index.md)：影子站的取证工具（Prometheus / Loki / Grafana）
- [Kubernetes 架构](../kubernetes/index.md)：Deployment、StatefulSet、Service 的机制背景

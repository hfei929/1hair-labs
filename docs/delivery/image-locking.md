---
title: 影子站镜像锁定实战：docs 没改一个字，digest 却换了两次
description: 实测为什么影子站的 MkDocs 镜像会在 docs 未变化时 digest 漂移：用 manifest digest 区分 index、manifest 与 image ID，通过 nginx 基础镜像 pin digest 和 requirements.txt 锁定 Python 依赖，实现确定性构建，并排查 Gitea mirror 与 GitHub Actions 两个时空的同步问题。
keywords:
  - 镜像锁定
  - Docker digest pin
  - manifest digest
  - requirements.txt
  - MkDocs 构建
  - K8s 镜像版本
  - 确定性构建
  - Gitea mirror
  - GitHub Actions
  - Harbor
  - ArgoCD
tags:
  - Docker
  - 镜像锁定
  - CI/CD
  - GitOps
  - Harbor
  - 应用交付
series: 应用交付
series_order: 8
---

# 影子站镜像锁定记：docs 没改一个字，digest 却换了两次

> **实测声明**：本文全部数据来自 2026-12-10 ~ 12-11 在 1hairlabs 影子站 CI/CD 链上的真实操作（K8s 1.36.1，3 Master + 3 Worker，Harbor 2.13.5，gitea 1.25.4，GitHub Actions [self-hosted runner](self-hosted-runner.md)）。所有 sha256、构建耗时、日志引用均逐字取自当天终端输出与构建日志。

这是「应用交付系列」D 线的第三篇，承接[把构建厂搬进机房](self-hosted-runner.md)和[K8s 镜像上架前的安检门](trivy-gate.md)：前两篇解决了构建不出机房、坏镜像进仓前拦截，这一篇解决更基础的问题——同一份源码每次构建出来的镜像，是否始终是同一个制品。

它不是另一套容器安全工具，而是把[Trivy 镜像扫描门禁](trivy-gate.md)的对象钉死：只有环境和依赖可复现，今天绿灯通过的镜像才有确定的明天。

## 先看两对指纹

影子站的站点镜像存在 Harbor 里，每个版本一个 tag。我翻仓库时把四个 artifact 的 digest 抄了下来：

```
sha256:f5282aaec5122145   ← tags: 5a8f7a2, 66cd420, latest
sha256:2769bb6d9d4cb408   ← tags: 86824a5
sha256:403d487cf84e96a7   ← tags: b5158fe, e5eee94
sha256:954db2e5640df359   ← tags: 02fd78a
```

其中，12-01 和 12-02 两天，`docs/` 目录一个字没改，构建出来的镜像 digest 却从 `954db2e5` 变成了 `403d487c`。当时我在台账里记了一句"疑似 pip 安装阶段有变动，未深挖"——证据不够，不敢定罪。

12-11 又出现一对：`2769bb6d`（86824a5，前一天的版本）和 `f5282aae`（当天版本）。这次我把这一对当靶子，打了一整天，最后顺手把 12-02 那个疑似观察也升级成了实证。

这篇文章记录的就是这场追凶：指纹为什么会漂、漂移源藏在哪、两把锁怎么落地，以及中间抓到的一个比预想精彩得多的插曲——**流水线其实活在两个时空里**。

## digest 是指纹，但要先分清三把尺子

动手之前先补了一课：镜像的 sha256 其实不止一种，混着用会闹笑话。

第一课是现学的。想用 digest 精确拉取底座镜像做行为验证，第一次拿了个 digest 去拉：

```
$ docker pull 192.168.114.136/hairlabs/nginx@sha256:f0727776f9401cbf...
Error response from daemon: unknown: artifact hairlabs/nginx@sha256:f0727776... not found

$ docker pull 192.168.114.136/hairlabs/nginx@sha256:b1a81ddc9e4cf2f1...
Digest: sha256:b1a81ddc9e4cf2f1...
Status: Image is up to date
```

同一个仓库，一个 digest 报 not found，一个"Image is up to date"。区别在于：`f0727776` 是 **index digest**（多架构 manifest list 的指纹），`b1a81ddc` 是**单架构 manifest digest**（amd64 那份的指纹）。`docker pull @sha256:...` 认的是后者。Harbor 页面上最显眼的那个 digest 未必是拉取认的那个。

第二课发生在当天下午。worker03 上的 pod 显示镜像层是 `sha256:f5282aae...`，而构建日志里 docker 打出的 image ID 是 `sha256:09557318f721...`——两个对不上。一开始我以为这是"彩蛋"（指纹意外一致），对着对不上还怀疑过搬运环节。后来想明白了：**image ID 是镜像 config 的 sha，manifest digest 是分发层 manifest 的 sha**，两个不同的东西，本来就不同。config 在构建机本地生成，manifest 在 push 进 registry 时封装——一个描述"容器怎么跑"，一个描述"分发时给 registry 什么"。

所以这篇文章里说"digest 变了"，指的都是 manifest digest——它是 `docker pull`、ArgoCD 滚动、节点拉取共同认的那把尺子。

## 指纹为什么会漂：两个没上锁的入口

影子站的构建链是：GitHub Actions 触发 → runner 从内网 gitea clone 源码 → mkdocs build 出静态页面 → 打进 nginx 底座镜像 → push Harbor。镜像内容就是"静态 HTML + nginx"。

清单上能改变 digest 的入口有三个：

1. **docs 内容变化**——正常变化，digest 该变；
2. **底座镜像**——Dockerfile 里写的是 `FROM nginx:stable-alpine`，浮动 tag，nginx 上游哪天推了新版本，底座层就悄悄换了；
3. **pip 依赖**——workflow 里裸包名安装：`pip install mkdocs-material mkdocs-minify-plugin mkdocs-glightbox`，mkdocs-material 出个新版，渲染出来的 HTML 结构就变了，整个 site/ 层全变。

后两个入口平时完全隐形。构建永远绿，`Build site` 步骤 17 秒——runner 的 Python 环境里依赖早已装好，全部 already satisfied。**不锁的病不是每天都发作，而是"偶尔神秘变慢或变坏，平时看不出病"的躺平态**。12-02 那对 digest 变化就是它发病的实录。

关键认识是：pip 依赖本身并不进镜像（镜像里只有静态文件和 nginx），但依赖版本决定了 `mkdocs build` 渲染出的 HTML 长什么样——版本一漂，字节就漂，指纹就漂。**锁依赖锁的不是镜像里的包，是渲染产物的确定性。**

## 第一把锁：底座 digest pin

锁底座之前，先用刚才学的方式验证目标 digest 在 Harbor 里确实拉得到（就是上面 not found / up to date 那一幕）。确认 `b1a81ddc` 是 amd64 的 manifest digest 后，把 workflow 里生成 Dockerfile 的 FROM 行从：

```dockerfile
FROM nginx:stable-alpine
```

换成：

```dockerfile
FROM 192.168.114.136/hairlabs/nginx:stable-alpine@sha256:b1a81ddc9e4cf2f1f96a818d9b0fb91c68465bd1ee0f49c7795955c904eb63e1
```

顺手把底座从 Docker Hub 换成了内网 Harbor（runner 上有本地缓存，构建零下载）。tag 留着做注释，digest 才是判据——以后 nginx 上游再怎么发新版，这一行纹丝不动。

## 第二把锁：requirements.txt 诞生记

pip 侧的锁分三步。

第一步，在 runner VM 上抓基线。CI 用的就是 runner 所在 VM 的系统 Python，所以本机 `pip freeze` 就是唯一真话源，抓出来 45 行。

第二步，提审。45 行里有 8 行是 Debian 系统自带的包（pip freeze 会把 `/usr/lib/python3/dist-packages` 下的东西也扫进来），这些不该进清单，剔掉。剩 37 行，落成 `requirements.txt` 进仓库。

第三步，把 workflow 的裸包名换掉：

```yaml
# 之前
run: python3 -m pip install --break-system-packages mkdocs-material mkdocs-minify-plugin mkdocs-glightbox
# 之后
run: python3 -m pip install --break-system-packages -r requirements.txt
```

这里有个当时没意识到的坑，先按下不表——37 行清单落了仓库，不等于它真的被构建消费了。

有个细节值得记：**你以为锁的是 PyPI，实际锁的是"系统包+用户包"的混合体**。后面看构建日志，satisfied 的来源分两家——`/usr/lib/python3/dist-packages`（certifi、chardet、urllib3 这些 Debian 系统包）和 `/home/xgj/.local/`（mkdocs 全家桶）。pip 的 satisfied 判定横跨两个路径。剔 8 个 Debian 包的提审动作，防的就是这种混居环境里系统包被清单误锁。

## 两个时空的插曲

提交链走到 `5a8f7a2`（wire requirements.txt into CI），push 触发的构建 #34 全绿 41 秒，Install 步骤 2 秒。看起来双锁已经闭环——直到我在日志里看到一行不该存在的东西：

```
Collecting mkdocs-dracula-theme (from -r requirements.txt (line 4))
  Downloading mkdocs_dracula_theme-1.1.0-py3-none-any.whl (466 kB)
Successfully installed mkdocs-dracula-theme-1.1.0
```

dracula？Mac 仓库里的 `requirements.txt` 我记得没有这个东西。三个事实开始打架：

- 本地清单（记忆中）没有 dracula；
- 构建日志明确说 line 4 就是 dracula，还从 PyPI 公网下载了 466 kB；
- 构建却是绿的——如果消费的是新版 37 行清单，怎么会有下载动作？

我顺着第一个直觉走，觉得是"Mac venv 里的历史残留被 freeze 全量捕获了"，写了个 sed 打算删掉它。结果：

```
$ sed -i '' '/^mkdocs-dracula-theme==/d' requirements.txt && grep -c '' requirements.txt
37
nothing to commit, working tree clean
```

grep 出来还是 37 行，git 说没有任何变化——**本地文件里根本就没有 dracula，sed 一行都没删到**。这下三个事实变成三个更硬的事实：本地清单干净、构建日志有 dracula、构建还绿着。

真正的定案来自把 workflow 读了全。这条流水线的 checkout 步骤是 `git clone --depth 1 http://192.168.114.136:3000/hfei/1hair-labs.git`——**源码不是从 GitHub 拿的，是从内网 gitea mirror 拿的**。而 mirror 有自己的同步周期，那天它停在了 `66cd420`——比我的 commit 链落后三个提交。

于是真相是：这条流水线活在两个时空。

- **workflow 本体活在 GitHub 时空**：Actions 执行的是 GitHub 仓库里的 workflow 文件，所以我刚配的 `-r requirements.txt`、刚锁的 FROM digest 都生效了；
- **源码活在 gitea 时空**：clone 下来的源码停在 66cd420，那个时代仓库里躺着的还是**6 行的老 requirements.txt**——考古确认，它的 line 4 正是 `mkdocs-dracula-theme`（站点的主题配置用的从来都是 material，这个包在配置里没有任何引用，纯遗物）。

#34 消费的是 6 行老清单：36 个包 satisfied + 1 个 dracula 从公网拉——因为 runner 上从来没装过它。我那 37 行新清单，从头到尾没被任何一次构建消费过。

三个症状一根病因：镜像 tag 打错（tag 是在 gitea workspace 里 `git rev-parse` 取的，跟着 mirror 走）、僵尸依赖误装、**连镜像里的站点内容都是旧的**——全是 mirror 落后三个 commit 的连带。gitea 的同步按钮（就是之前 GitOps 那篇里玩过"主页时间戳彩蛋"的那个）点下去，mirror 追平到 5a8f7a2，三个症状同时消失。

这个插曲的教训比锁本身还值钱：**清单锁得再严，构建消费的如果不是你以为的那份文件，一切确定性都是幻觉**。验证"锁生效"不能只看构建绿不绿，得看它吃进去的到底是什么。

## 37 行清单首秀

mirror 追平后手动触发 #35，四条预注册全中：

| 预注册 | 实测 |
|---|---|
| mirror 追平，两个时空 SHA 首次一致 | gitea head = 5a8f7a2207，checkout 日志 `gitea HEAD: 5a8f7a2` ✓ |
| 37 行首秀零下载 | line 4 = `chardet==5.2.0`（与本地逐字咬合），37 行全 already satisfied，零 Collecting/Downloading |
| 镜像 tag = 5a8f7a2 | `naming to ...:5a8f7a2` ✓ |
| 站点内容追平 | `COPY site/ CACHED`——66cd420 到 5a8f7a2 三个 commit 只动了 workflow 和 requirements，site/ 没变 |

全绿 40 秒。还有一个漂亮的副产品：**#35 的 image ID 与 #34 完全相同**（`sha256:09557318f721...`）——site/ 内容没变、底座没变，两次构建产物逐字节一致，只有 tag 不同。这就是确定性构建的样子：**同一输入滚多少次，都汇到同一个指纹**。

## 指纹复验：回到开头那两对数字

现在可以回答开头的问题了。

第二对（`2769bb6d` vs `f5282aae`）：锁依赖之后构建的镜像，与锁之前、同一个 66cd420 源码时代的 `66cd420` tag 镜像，manifest digest 完全相同——依赖清单换了（6 行老的 vs 37 行新的）、装没装僵尸包都变了，镜像指纹却纹丝不动。这反过来钉死了机制认知：**pip 装的东西不进镜像，它影响的是 mkdocs 渲染什么**。依赖锁的意义在"明天渲染的和今天一样"，而不在"镜像里少几个包"。

第一对（`954db2e5` vs `403d487c`）：docs 无差、digest 变——这是漂移铁证，漂移源就是那两个没上锁的入口（底座或依赖版本引起的渲染差异，具体是哪一个没有做层解剖，两把锁落下后两个都被焊死，追踪的必要性也一并消失了）。

锁定的目标从来不是让 digest 永不变——docs 变了 digest 就该变。目标是把关系变成确定性的：**digest 变，当且仅当 docs 变了**。从今往后看到指纹变了，我知道是内容变了，而不是环境偷偷动过。

## 上架：把 pin 推进 GitOps，顺便把全链计时

镜像有了 `5a8f7a2` tag，剩下的就是老链上架：Mac 改 `deploy/site.yaml` 的 pin → push → gitea 同步 → [ArgoCD](gitops-drift-20min.md) 自动滚。这次我掐了全链的表，11 分 28 秒，逐秒分解之后发现两头是两种东西：

| 阶段 | 耗时 | 性质 |
|---|---|---|
| push → 手动点 gitea 同步 | 6 分 09 秒 | 人的操作间隔，可归零 |
| head 到位 → ArgoCD 发现漂移 | 5 分 18 秒 | 系统固有：reconcile 节奏 2~4 分/轮 + repo-server 缓存晚一拍 |
| sync 执行 | 966 ms | 系统固有 |
| pod 出生 | ~7 秒 | kubelet 层缓存命中 |

5 分 18 秒那段有实锤：ArgoCD 的 repo-server 日志显示，自动 sync 之前它对 `e40e9e7`（pin 那个 commit）零接触——中间那轮 reconcile 拿的是本地缓存的旧 head，判 Synced 是"诚实的误判"。直到 comparison 缓存过期触发强刷，才去 gitea fetch（45.8 ms）拿到新 head。

所以发布纪律就一句话：**push 完立刻点同步按钮**。人肉间隔归零后，理论最短 3~4 分钟——这次 11 分半里有 6 分钟是我在干别的。

## 收尾

回头看这一天：两对 digest 悬案 → 三层 digest 课（index / manifest / image ID）→ 两把锁（底座 digest pin + 37 行 requirements）→ 两个时空插曲（mirror 落后连坐三个症状）→ 37 行首秀四预注册全中 → 指纹复验闭环 → GitOps 全链对账。

留两条边界，免得把"锁定"吹成万能：

- 锁住的只是"环境不漂"。**docs 内容、mkdocs 渲染产物的正常演进，digest 该变还是变**——锁定的价值是把"变了"从模糊的焦虑变成可归因的信号；
- 两个时空的坑不止存在于 mirror 这一条链上。凡是"构建脚本和构建输入分开走"的流水线（GitHub 存脚本、gitea 存源码就是典型形态），都要问一句：**这次构建吃进去的，真的是我以为的那份输入吗？**

下一篇预告：镜像指纹稳了，但体积的旧账也该算了——GHCR 慢腿时代 140 MB 单层内容层的教训还在，镜像瘦身 + 层设计，锁定篇之后正好接得上。

## 推荐阅读

- [把构建厂搬进机房：self-hosted runner 落地记，两个半小时的搬运税归零](self-hosted-runner.md)：本文所在流水线的完整构建起点，理解源码、Gitea mirror、runner 与 Harbor 如何在内网同机协作。
- [K8s 镜像上架前的安检门：Trivy 扫描进流水线，第一个拦下的是自家镜像](trivy-gate.md)：镜像锁定解决构建确定性，[Trivy 门禁](trivy-gate.md)解决已知漏洞治理，两者组成完整的镜像准入纪律。
- [从零点亮 CI：GitHub Actions 构建站点镜像，和两个半小时的海关仓](ci-lightup.md)：回看最初的 Actions 构建、GHCR 与 Harbor 原始链路，以及 provenance 对镜像搬运的影响。
- [影子站进 GitOps：漂移 20 分钟不自愈，开关一开 1 秒拉回](gitops-drift-20min.md)：digest pin 回写部署文件后，ArgoCD 如何根据 git 声明发现和拉平集群漂移。
- [滚动发布第一课：进度条说只传了 14.7KB，Harbor 磁盘躺着 147MB](rolling-update-first-lesson.md)：锁定后的新镜像上架时，如何用 readiness、preStop 与回滚时序控制发布故障。
- [应用交付总览](index.md)：从源码构建到制品库、滚动发布、GitOps 与镜像治理的完整系列索引。

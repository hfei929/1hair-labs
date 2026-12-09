---
title: Trivy 镜像漏洞扫描实战：在 K8s 上架前拦下 CRITICAL/HIGH
description: 在 Debian 13 与 Harbor 自建环境落地 Trivy 镜像扫描门禁：实测自家镜像 114 个漏洞、nginx 1.20.0 422 个漏洞，处理 140MB 漏洞库与 962MB Java DB 的限速、超时和 tmpfs 限制，最后把 CRITICAL/HIGH gate 接入 GitHub Actions，在 39 秒流水线中以 3 秒拦下坏镜像。
keywords:
  - Trivy 镜像扫描
  - K8s 镜像安全
  - CI 漏洞门禁
  - CRITICAL HIGH
  - Harbor 镜像仓库
  - self-hosted runner
  - GitHub Actions
  - trivy-db
  - trivy-java-db
tags:
  - Trivy
  - 镜像安全
  - CI/CD
  - Harbor
  - GitHub Actions
  - 应用交付
series: 应用交付
series_order: 7
---

# K8s 镜像上架前的安检门：Trivy 扫描进流水线，第一个拦下的是自家镜像

> **实测声明**：本文全部命令与输出在真实环境实测，时间窗 2026-12-02 至 12-09。环境为一台 Debian 13 虚拟机（k8s-harbor，CI runner 与 Harbor 同机），流水线 GitHub Actions（[self-hosted runner](self-hosted-runner.md)）→ Harbor → [ArgoCD](gitops-drift-20min.md) → 影子站。这是「应用交付系列」D 线的第二篇，接上一篇文末的钩子：构建出来的镜像，凭什么信它能安全上架。

## Push 0 秒的另一面：没人看货

上一篇[把构建厂搬进机房](self-hosted-runner.md)，流水线跑到了这样的终态：源码一推，dispatch 一点，33 秒后镜像落进 [Harbor](ci-lightup.md)，Push 这一步耗时 0 秒。快是真快，但我盯着那行 `Push 7s`（第一次）和后来的 `Push 0s` 看了一会儿，意识到一个问题：**从 docker build 完成到镜像进仓，中间没有任何一个环节打开看了一眼里面装了什么**。

构建出来的镜像里有什么？一个停更的操作系统底座、一堆用不上的库、没人统计过的漏洞——不管多少，Push 0 秒直进 Harbor，ArgoCD auto-sync 一开，影子站自动滚上 newest。管子是通的，但没有阀门。

这篇装的就是这个阀门：Trivy 扫描进流水线，带 CRITICAL/HIGH 门禁。预想中这是个半小时的活——装个扫描器、加一行 gate、看它把坏镜像拦下来。装机撞一次墙，威胁库下载打了五枪，Java 数据库连埋四颗雷，最后门禁确实拦下了一个镜像——**我自己家的**。

## 为什么是 Trivy

选型一句话带过：Trivy 是 Aqua Security 开源的容器镜像扫描器，单二进制、无依赖、CI 集成度高，Harbor 自己的内置扫描就是它。这篇文章不评测横向对比，只记录把它装进这条内网流水线的真实过程——选型不是重点，**重点是"装一个扫描器"这件事在断外网的机房里到底有多难**。

先说结论，整个过程最大的收获不是扫描本身，而是一个此前没想过的结构性矛盾：**安检门自己的威胁库，也要过海关**。Trivy 的工作依赖两个持续更新的数据库——漏洞库（trivy-db）和 Java 制品库（trivy-java-db）——默认都从境外拉。构建厂刚搬进机房躲开了限速，扫描器一装，同一个墙原样立在面前，而且这次要过两次。

## 装机：53MB 的 deb 爬了 32 分钟

Trivy 不在 Debian 官方仓，要加 Aqua 的 apt 源。沙箱侧先探过路：源索引活着、最新版 0.77.0 在架，源域名 aquasecurity.github.io 和上次撞限速的 github.com 不同子域——限不限速，装一次见分晓。

加源、update 一路正常，然后 `apt-get install trivy` 开始下载。53.1MB 的 deb 包，最终耗时 **32 分 39 秒，27.1 kB/s**。

这个数字一出来我就笑了。把它和此前的实测摆在一起：

- git clone github.com：29 KiB/s（D1 实测）
- 强制 HTTP/1.1 换指纹：32 KiB/s（D1 实测）
- apt 从 github.io 拉包：27.1 kB/s（本次）

三个不同域名、三种不同协议，速度钉在同一个量级。至此可以定案：**限速不是某个域的事，是全网恒定形态，换子域换协议都无效**。这也是"HEAD 探测通≠大流量可用"的第二个实例——源索引 3KB 秒过，53MB 的包爬半小时。

好消息是 deb 包已经完整落盘在 master01 的 apt 缓存里。scp 搬到 Harbor VM，`dpkg -i` 秒装。`trivy --version` 报 **0.77.0**，与沙箱预探测的版本号逐字一致。装机关，过。

## 安检门自己的威胁库要过海关

装完第一件事当然是试扫。第一发扫的是 Harbor 里现成的自家镜像 `1hair-site:latest`，命令还没跑几秒，屏幕上出现了熟悉的进度条——Trivy 在下载漏洞库，默认源 `mirror.gcr.io`。

进度条爬了 5 分钟，8.05MB，然后进程自杀了。算一下实速：**27.3 KiB/s**。和 apt 的 27.1 kB/s 又是同族。Trivy 内置 5 分钟超时，到点自己放弃，日志里 WARN 写得明白。而这个库的完整大小是多少？三个源的数据对了一下：mirror.gcr.io 进度条显示 140.95MiB，南大镜像 manifest 140.7MiB，daocloud manifest 141.0MiB——**140MB 上下**。按 27 KiB/s 爬完要 87 分钟，而且超时参数救不了带宽。

我预注册时估这个库 50MB，实际 140MB，膨胀近三倍——CVE 库这几年的体量，超出我的旧印象。

于是开始了漏洞库供血的五枪战。五个源，五种死法，按试的顺序：

**第一枪，默认源 mirror.gcr.io**。就是上面的 27.3 KiB/s + 5 分钟超时自杀。官方默认，不可用。

**第二枪，南大镜像 ghcr.nju.edu.cn**。这个源有 2026 年的实测背书，manifest 请求秒回，看着很有希望。实际跑起来：

```text
7.50 MiB / 140.70 MiB [------>___________________________________] 5.33% 4.90 KiB p/s ETA 7h43m57s
2026-12-02T16:41:00+08:00       FATAL   Fatal error     run error: init error: DB error: failed to download vulnerability DB: OCI artifact error: failed to download vulnerability DB: failed to download artifact from ghcr.nju.edu.cn/aquasecurity/trivy-db:2: oci download error: copy error: unexpected EOF
```

14 分钟爬到 5.33%，速度在 4.90 到 9.05 KiB/s 之间晃，然后 `unexpected EOF` 断死。这个死法比"连不上"更有欺骗性：**元数据层（manifest）完全正常，探测全绿，死在内容层**——用 curl 探 /v2/ 端点根本发现不了问题。

**第三枪，daocloud（m.daocloud.io）**。沙箱侧探测 blob 返回 403——风控，此前腾讯云机器上撞过同款。但沙箱测不了不等于现场不通，先记着，回头再试。

**第四枪，渡渡鸟（华源 ddn-k8s）**。就是拉 nginx 很稳的那个源。报错很客气："You may not login yet"。但同一个 registry 拉匿名 nginx 明明是通的——**不需要登录的仓库告诉你"你还没登录"，这是未收录的委婉说法**。网页提交收录，一小时起步，远水。

**第五枪，ghcr.io 直连**。速度 2 到 4 KiB/s，进度条 ETA 摆在 9 到 23 小时之间。Fastly 的 CDN 段，和此前 user-sim 镜像断腿案同一个源头。掐到 KiB 级，等于死路。

商业加速站也看了一眼：1ms.run 返回 503（免费通道关闭或未收录），轩辕镜像明牌按量计费。给开源工具的数据库付订阅费，不符合这个项目的性格——免费路线还没走完，先不掏钱。

五枪打完，回到第三枪。daocloud 在沙箱里 403，但**沙箱的 IP 被风控不代表我的机房被风控**——10 月底 daocloud 腾讯云 403 案的教训就是两边要分开测。Harbor VM 上指定源重跑，日志里 repo 行确认走的是代理：

```text
2026-12-02T17:00:59+08:00       INFO    [db] Downloading artifact...       repo="m.daocloud.io/ghcr.io/aquasecurity/trivy-db:2"
```

**140.95MiB，1 分 7 秒，完事**，速度在 1.27 到 2.23 MiB/s 之间波动。对 ghcr.io 直连的 2-4 KiB/s，这是 500 倍的差距；对默认源 27 KiB/s 的 87 分钟预期，快了 80 倍。同一个库、同一个 OCI 制品，活路不在官方默认配置里，在一个国产代理的缓存里。

整场供血战画成决策树：

```mermaid
flowchart TD
    A["trivy-db 140MB：安检门的威胁库要过海关"] --> B["mirror.gcr.io（官方默认）"]
    A --> C["ghcr.nju.edu.cn（南大）"]
    A --> D["ghcr.io 直连"]
    A --> E["商业加速站"]
    A --> F["m.daocloud.io"]
    B -->|"27.3KiB/s + 5min 超时"| B2["❌ 阵亡"]
    C -->|"blob 4.9KiB/s 后 EOF"| C2["❌ 阵亡"]
    D -->|"2-4KiB/s ETA 9-23h"| D2["❌ 阵亡"]
    E -->|"503 / 按量计费"| E2["❌ 出局"]
    F -->|"140.95MiB / 67s"| F2["✅ 封神"]
    style A fill:#326ce5,color:#fff
    style B2 fill:#e5534b,color:#fff
    style C2 fill:#e5534b,color:#fff
    style D2 fill:#e5534b,color:#fff
    style E2 fill:#e5534b,color:#fff
    style F2 fill:#3fb950
```

!!! tip "沙箱探测≠现场可达，两边分开算"
    这场五枪战里，沙箱对 daocloud 报 403、现场实测 67 秒封神；反过来南大源沙箱 manifest 通、现场 blob 死。**探测结论只能当"源活着"的参考，哪个源能用，只有跑一次全量下载才算数**——小包握手全过只证明"通"，限速是掐的另一种形态。

数据库进缓存后，扫描本体是秒级的。供血问题解决，接下来看门禁到底能拦什么——第一个扫描对象，我选了自家镜像。这个决定让文章多了一章。

## 基线扫描：自家镜像 114 个洞

```bash
trivy image --skip-db-update --scanners vuln 192.168.114.136/hairlabs/1hair-site:latest
```

预注册写的是：alpine 底座 + 纯静态文件，预期 0 CRITICAL、少量 LOW/MEDIUM。实测报告出来：

```text
Total: 114 (LOW: 35, MEDIUM: 39, HIGH: 37, CRITICAL: 3)
```

114 个洞，37 个 HIGH，3 个 CRITICAL。扫描本体只用了 4 秒——数据库本地命中，扫描从来不是瓶颈。

三个 CRITICAL 逐个看：两个是 openssl 的堆溢出（CVE-2026-31789，libcrypto3/libssl3，3.3.2-r0 升 3.3.7-r0 可修），一个是 libxml2 的 UAF（CVE-2024-56171，2.12.7-r0 升 r1 可修）。openssl 那个 CVE 在两个库里各报一次——对账时注意，同一 CVE 双库报会重复计数。

更值得注意的是报告里那几行 WARN：**这个镜像的底座 alpine 3.20.3，已经 EOL 了**。"no longer supported"，安全更新断供。也就是说，这 114 个洞里有一部分永远等不到官方补丁——openssl 3.3.2 那个版本，在这个底座上是永无修复的，唯一的修法是换新底座重新构建。

还有一个顺手的发现：一个纯静态站的底座里躺着 curl 8.9.1（13 个 CVE）、libpng、libexpat、libxml2——nginx 官方镜像为了通用性塞进去的库，对我的场景一个都用不上。**用不上的库就是白送的攻击面**。

预注册全线翻车，但翻得很有价值："安检门拦下自家镜像"的反转剧情成立——门禁还没进流水线，先给我自己上了一课。和[滚动发布第一课](rolling-update-first-lesson.md)里门禁镜像变化的下游现象不同，这一轮先把坏产物的来源拦在 Harbor 门前。

## 拿老镜像试门禁：422 个洞和 156 的门禁档

自家镜像证明门禁会咬人，但"拿已知带洞的样本做对照"的实验设计还是要走一遍——顺便看看 Trivy 对一个真正的老古董是什么反应。样本选 nginx:1.20.0：华源实锤在架，pull 下来 133MB、23.9 秒（约 5.5MB/s，内网 CDN 的速度），镜像信息一行字很有年代感：

```text
created: 5 years ago
```

2021 年的镜像，debian buster 底座。扫它：

```bash
NGX=swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/library/nginx:1.20.0; time trivy image --skip-db-update --skip-java-db-update --timeout 30m --scanners vuln --image-src docker $NGX | tee ~/d2-logs/e3-nginx120-full.txt | grep -E 'Detected OS|Total:'
```

```text
2026-12-09T10:38:44+08:00       INFO    Detected OS     family="debian" version="10.9"
2026-12-09T10:38:44+08:00       INFO    [debian] Detecting vulnerabilities...   os_version="10" pkg_num=130
2026-12-09T10:38:46+08:00       WARN    This OS version is no longer supported by the distribution      family="debian" version="10.9"
2026-12-09T10:38:46+08:00       WARN    The vulnerability detection may be insufficient because security updates are not provided
Total: 422 (UNKNOWN: 9, LOW: 45, MEDIUM: 179, HIGH: 147, CRITICAL: 42)

real    0m4.202s
```

**422 个洞**，其中 CRITICAL 42、HIGH 147。debian 10（buster）2024 年 6 月就停更了，两行 WARN 说得直白：检测可能不充分，因为安全更新根本不再提供。和自家镜像的 alpine 3.20 是同一族病——**停更的底座上，漏洞数字只会单调上涨，修复路径已经关闭**。扫描 4.2 秒，两个数据点（114 洞 4 秒、422 洞 4.2 秒）说明扫描耗时和洞的数量基本无关，瓶颈永远在数据面。

然后是门禁单发——`--exit-code 1` 让"发现高危"变成非零退出码，`--severity CRITICAL,HIGH` 定门槛，`--ignore-unfixed` 豁免没有修复版的：

```bash
NGX=swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/library/nginx:1.20.0; trivy image --skip-db-update --skip-java-db-update --timeout 30m --scanners vuln --image-src docker --exit-code 1 --severity CRITICAL,HIGH --ignore-unfixed $NGX > ~/d2-logs/e3-gate-nginx120.txt 2>&1; echo GATE_EXIT=$?; grep -E 'Total:' ~/d2-logs/e3-gate-nginx120.txt
```

```text
GATE_EXIT=1
Total: 156 (HIGH: 116, CRITICAL: 40)
```

对账：全量报告的高危是 189 个（42+147），`--ignore-unfixed` 过滤后剩 156（40+116）——33 个 CVE 在 EOL 底座上没有修复版，被豁免；156 个有药可治的，门禁照拦不误，退出码 1。

门禁三参数的语义到这里就齐了：`--exit-code 1` 是机关（把结果翻译成 CI 能听懂的退出码）、`--severity CRITICAL,HIGH` 是门槛（定哪级算违法）、`--ignore-unfixed` 是恕道（没药可治的不判死刑——判了也修不了，只会让流水线永远红）。

!!! note "EOL 底座上的陷阱"
    `--ignore-unfixed` 在 EOL 底座上会豁免大量漏洞（本案 189 豁免 33 个）。极端情况下，一个底座所有高危都没有修复版，门禁会被完全架空——退出码 0，全绿放行。**门禁放行不等于镜像安全，只等于"可修的都修了"**。真正的修复路径是换新底座，那是下一篇的事。

## Java 数据库四连坑：为 0 个 Java 文件付 962MB

如果说漏洞库供血是明枪，Java 数据库就是埋在管线里的暗雷。这一段占了整个实验一半以上的时间，四个坑连环，每个都值得记。

**第一坑：偷拉 962MB**。上面那条 nginx 1.20 的扫描命令，最初版本没有 `--skip-java-db-update`。跑起来后进度条出现了一个和 140MB 对不上数字——962.91 MiB。漏洞库明明已经 `--skip-db-update` 了，这是什么？查了才知道：**Trivy 的 Java 制品库（trivy-java-db）是独立数据库，`--skip-db-update` 只管漏洞库，管不到它**。镜像扫描一旦进入层分析，Trivy 就会初始化 Java DB，从 mirror.gcr.io 拉 962MB——这次连速度都只有 63KiB/s，ETA 3 小时。40 分钟爬到 27%，Ctrl+C 掐掉。

**第二坑：跳过被拒**。既然用不上 Java 库，跳过行不行？加 `--skip-java-db-update` 再跑，1.4 秒失败：

```text
2026-12-03T12:42:44+08:00       ERROR   [javadb] The first run cannot skip downloading Java DB
2026-12-03T12:42:44+08:00       FATAL   Fatal error     ...
```

Trivy 的 fail-closed 设计：**本地没有 Java DB 缓存时，不允许跳过下载**。逻辑是防止静默漏报——宁可 FATAL，也不在缺库的状态下给出"没发现 Java 漏洞"的假结论。和 rook 装机时 CRD strict decoding 是同一族哲学。但这构成一个断网死锁：不跳过，962MB 拉不动；跳过，被首跑门禁拒。

**第三坑：下载成功，炸在 tmpfs**。死锁的解法是给 Java DB 单独指源——五枪战的胜者 daocloud 有同款制品：`--java-db-repository m.daocloud.io/ghcr.io/aquasecurity/trivy-java-db:1`。指定后下载确实通了，8 分 39 秒爬完 962MB，然后在最后一步倒下：

```text
FATAL   Fatal error     ... write /tmp/getter1219017865/archive: no space left on device
```

下载全程成功，解压的中间产物写 /tmp 时"盘满"。可这台机器盘还剩 53G——满的不是盘，是 /tmp 这个"盘"：

```text
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           2.0G  451M  1.5G  23% /tmp
```

**/tmp 是 tmpfs，内存盘，上限 2G**。962MB 的压缩包加解压中间产物，超过 2G 上限。修法是给下载的中间产物换地方——Go 程序尊重 TMPDIR 环境变量，指到真盘目录即可。

**第四坑：缓存建成，撞上超时**。TMPDIR 改道后重跑，下载段全通：

```text
965.78 MiB / 965.78 MiB [---------------] 100.00% 2.27 MiB p/s 7m5s
2026-12-09T10:33:26+08:00       INFO    [javadb] Artifact successfully downloaded       repo="m.daocloud.io/ghcr.io/aquasecurity/trivy-java-db:1"
2026-12-09T10:33:26+08:00       WARN    Provide a higher timeout value, see https://trivy.dev/docs/...
2026-12-09T10:33:26+08:00       FATAL   Fatal error     ... walk dir error: walk error: context deadline exceeded
```

下载完成、缓存建成的同一秒，FATAL。原因是 Trivy 的默认超时 5 分钟，而这次光下载就花了 7 分 05 秒——**deadline 从扫描开始就起算，下载完成的那一刻去遍历缓存目录，一检查已经超时**。WARN 行官方自己指了路：给个更高的 timeout。加上 `--timeout 30m` 重跑，4.2 秒出全量报告（就是上一节那个 422）。

四连坑全通之后，最讽刺的一个数字出现在扫描报告里：

```text
2026-12-09T10:38:44+08:00       INFO    Number of language-specific files       num=0
```

**这个镜像里一个 Java 文件都没有**。962MB 的下载、四颗雷、八分多钟的等待，全部是为 0 个 Java 制品付的过路税——Trivy 的 Java DB 初始化是无差别的，不管镜像里有没有 jar。这也是最终形态里 CI gate 必须带 `--skip-java-db-update` 的原因：缓存就位后跳过是合法的，没理由每次构建都赌一把 962MB。

## 判读课：退出码单独没有语义

这一节是整场实验里我犯错最多的地方，单独记。

做门禁实验时我建立了一条判读纪律的雏形：**GATE_EXIT=1 不等于门禁生效**。三次翻车连起来看：

第一次，扫描命令里镜像名写了裸名 `nginx:1.20.0`——Docker 本地存的是华源全名，裸名匹配不到，Trivy 开始四路 fallback（docker → containerd → podman → remote），前三路秒败，第四路直连 index.docker.io 被 GFW 掐住，**6 分 47 秒全花在等死上**。最后退出码 1。我当场判读"门禁验证通过"——错的，那个 1 是"镜像不存在"的报错码。

第二次，修好镜像名再跑，6 分 48 秒后又 FATAL——这次是 Java DB 的 dial timeout（就是第一坑）。**两个完全不同的死因，时长几乎相同**（6m47s 对 6m48s），因为 dial timeout 的重试间隔是恒定的——纯时长对账根本区分不出死因，必须看 FATAL 原文。

第三次，`--skip-java-db-update` 首跑秒拒，1.4 秒退出码 1——又是 1，但这次连扫描都没开始。

三次教训合成一条纪律：**退出码必须配对"动作确实发生"的效果证据才能判读**。GATE_EXIT=1 既可能是门禁拦截（好事），也可能是 FATAL 崩溃（坏事），在 Total 行或报告文件出现之前，退出码一律不作数。回头看 E4 的 CI 日志，漏洞表格+`exit code 1`+Login/Push 双 skipped 的组合才是门禁生效的完整证据链。

## gate 进流水线：39 秒被 3 秒拦下

手工验证齐了，把 gate 写进 workflow。位置在 Build image 之后、Login Harbor 之前——**拦下的镜像不允许摸到仓库的门**：

```yaml
      - name: Trivy gate
        run: |
          trivy image --skip-db-update --skip-java-db-update --timeout 30m --scanners vuln --exit-code 1 --severity CRITICAL,HIGH --ignore-unfixed 192.168.114.136/hairlabs/1hair-site:latest
```

dispatch。这次的目标不是全绿——自家镜像那 114 个洞还在，门禁照拦不误，**预期就是红的，但必须是"门禁的绿"意义上的红**。Actions 页面上步骤列表的耗时：

- Build image：正常完成
- **Trivy gate：✗，3s**
- Login Harbor：skipped，0s
- Push：skipped，0s

整条流水线 failed in 39s。

39 秒的流水线，死在 3 秒的 gate 上，后面两步 skipped——Harbor 里的 latest 纹丝不动，影子站继续跑旧镜像。**这就是门禁的全部意义：坏镜像的污染路径在 push 之前被切断**。gate 日志里点名的常客：musl CVE-2026-40200（libc 层任意代码执行）、xz-libs CVE-2025-31115、zlib CVE-2026-22184——和手工扫描的 114 洞对得上。

八天后补上 `--skip-java-db-update --timeout 30m` 两个参数再 dispatch 一次终态验证：gate 依旧 3 秒、依旧 exit code 1、依旧双 skipped——**死法没变（门禁拦截），但 CI 里的定时炸弹拆掉了**（那两个参数不补，runner 一旦缓存失效就会重演 962MB 的四连坑）。两次 dispatch 构建段耗时 39s 和 59s 有波动，gate 段稳定 3 秒——门禁自身的成本，每次构建 3 秒。

```mermaid
flowchart LR
    A["docker build"] --> B["Trivy gate 3s"]
    B -->|"exit 0"| C["Login + Push"]
    B -->|"exit 1"| D["🔴 流水线终止"]
    C --> E["Harbor latest 更新"]
    D --> F["Harbor 不动 影子站跑旧版"]
    style B fill:#e5534b,color:#fff
    style D fill:#e5534b,color:#fff
    style E fill:#3fb950
    style F fill:#f6c177
```

## 阈值取舍：为什么 CRITICAL+HIGH 全拦

门禁阈值是个真实的决策点，我的选择是 **CRITICAL+HIGH 全拦**，理由有三：

个人项目，误杀的代价是"多点一次 dispatch 修底座"，漏放的代价是"带洞镜像上生产"——宁可误杀。LOW/MEDIUM 放行，是因为大量 LOW 级 CVE 在静态站场景里没有实际攻击面（13 个 CVE 的 curl，我的站点根本不发 outbound 请求），全拦会让门禁永远红，然后所有人学会无视它——**一个永远红的门禁等于没有门禁**。

`--ignore-unfixed` 必须开，理由在上一节说了：没药可治的判死刑只会制造死锁。但它有代价（EOL 底座上的架空风险），所以阈值策略要和数据面策略配合——门禁管"可修的修没修"，底座更新管"让更多漏洞变得可修"。

## 扫描管漏洞，锁定管漂移

这篇最初的范围只有扫描，写到一半把上一篇埋的另一个雷也纳入了：**digest 漂移案**。[D1 self-hosted runner 实测](self-hosted-runner.md)结尾记录过：docs 一个字没改，两次构建出的镜像 digest 不同（403d487c 对 954db2e5）——pip 装的包版本漂了，差异渗进了产物。

这两个问题是一对：**扫描管的是"镜像里有没有已知的坏东西"，锁定管的是"每次构建出来的东西是不是同一个"**。扫描是事后审计，锁定是事前预防；只有扫描没有锁定，你每次扫的都是一个"新的随机镜像"，今天绿了不代表明天构建的还是今天这个。完整的供应链纪律是两件套：`pip install` 锁版本（或 requirements.txt 带 hash）、基础镜像 pin digest 而不是 tag，然后才是扫描兜底。

本文范围只落地了扫描这一半，锁定那半留到 D 线后面的篇目——但这两件事在脑子里的位置应该摆在一起，它们本来就是同一个问题的两面。

## 边界：扫描 ≠ 安全

最后把话说全：装了这道门，不等于镜像"安全"了。

Trivy 做的是**已知漏洞匹配**——拿镜像里的包版本对 CVE 数据库。它不知道：你代码里的逻辑漏洞、依赖的依赖在运行时干的事、镜像里那个 curl 明天会不会爆出新的 0day。数据库本身是有保质期的（Trivy 自己的日志里就写着缓存有效期），今天的绿灯只对当时那份数据库有效。

还有覆盖边界：本文的 gate 只扫了漏洞（`--scanners vuln`），Trivy 还有密钥泄漏扫描、SBOM 生成、配置扫描，都没开。密钥扫描其实值得下一个装——"构建时把 AWS key 打进镜像层"这种事故，比 CVE 更常见。

门禁的定位是**供应链 hygiene 的地板，不是天花板**：它保证明显的坏东西进不了仓库，仅此而已。仓库之后，[ArgoCD 的 selfHeal](gitops-drift-20min.md)负责把集群拉回 git 声明的状态，但它无法替 CI 判断镜像制品是否值得进入这条声明式链路。

## 这一篇学到的

- **安检门自己的威胁库也要过海关**：官方默认源全灭的处境下，活路是国产代理（daocloud 140MB/67s 对默认源 27KiB/s 的 80 倍差）——这类问题的通用形状是"数据面不在你控制的网段里"
- **元数据通≠内容可用**：南大源 manifest 秒回、blob KiB 级然后 EOF；探测只配当参考，全量下载实测才算数
- **`--skip-db-update` 管不到 Java DB**：两个独立数据库、两个独立开关，而 Java DB 的初始化是无差别的——0 个 Java 文件也付 962MB
- **fail-closed 是双刃剑**：首跑不许跳过下载的设计防了静默漏报，也制造了断网死锁——解法不是绕过它，是单独给那个库指一条能走通的源
- **/tmp 可能是内存盘**：大文件中间产物默认落 /tmp 的程序，在 tmpfs 机器上会"盘满"——TMPDIR 环境变量是标准出口
- **退出码单独没有语义**：GATE_EXIT=1 可能是门禁拦截也可能是 FATAL，判读必须配对 Total 行、报告文件这类"动作确实发生"的证据；两个不同死因时长几乎相同时（dial timeout 恒定），纯时长对账会骗人
- **门禁放行≠镜像安全**：`--ignore-unfixed` 在 EOL 底座上会豁免大量漏洞，极端时完全架空门禁——放行只等于"可修的都修了"

下一篇让这道门真正放行一次：换新底座重新构建 1hair-site，把 114 个洞修到门禁以下，走一遍"绿灯通过"的完整路径——那才是这道安检门的最终形态。

## 推荐阅读

- [把构建厂搬进机房：self-hosted runner 落地记，两个半小时的搬运税归零](self-hosted-runner.md)：本文 Trivy gate 所处的完整流水线起点，理解 runner、Gitea mirror 与 Harbor 为什么同机。
- [从零点亮 CI：GitHub Actions 构建站点镜像，和两个半小时的海关仓](ci-lightup.md)：应用交付链的起点，回看 GHCR、Harbor 与站点镜像的原始出身。
- [影子站进 GitOps：漂移 20 分钟不自愈，开关一开 1 秒拉回](gitops-drift-20min.md)：镜像进入 Harbor 后，ArgoCD 如何通过 git 声明控制影子站发布。
- [滚动发布第一课：进度条说只传了 14.7KB，Harbor 磁盘躺着 147MB](rolling-update-first-lesson.md)：坏镜像或新镜像上架后，Deployment readiness 与回滚时序如何限制故障扩散。
- [哨兵报的警，凶手不在存储：一场持续 20 小时的慢写冤案](sentinel-alerts-but-culprit-not-in-storage.md)：图表、告警与表象证据为何不能代替逐层取证，也适合作为镜像门禁判读的背景。
- [完整部署私有云经验总结](../kubernetes/practice/10-takeaways.md)：Gitea、Harbor、ArgoCD 与 Kubernetes 组成的完整交付链，以及私有化环境里的常见边界。

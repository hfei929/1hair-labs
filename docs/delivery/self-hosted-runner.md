---
title: GitHub Actions self-hosted runner 实战：构建搬进机房，两个半小时搬运税归零
description: 在 Debian 13 虚拟机上落地 GitHub Actions self-hosted runner：GHCR 跨境搬运 8841.8 秒的慢腿，变成 41 秒从源码到上架；实测 gitea 内网 checkout、PEP 668、exit 128/127、systemd 服务化与 job 排队不丢。
keywords:
  - self-hosted runner
  - GitHub Actions
  - CI/CD
  - Harbor 镜像仓库
  - Gitea
  - systemd
  - Debian 13
  - 跨境限速
  - 构建流水线
tags:
  - GitHub Actions
  - self-hosted runner
  - CI/CD
  - Harbor
  - Gitea
  - systemd
  - 应用交付
series: 应用交付
series_order: 6
---

# 把构建厂搬进机房：self-hosted runner 落地记，两个半小时的搬运税归零

> **实测声明**：本文全部命令与输出在真实环境实测，时间窗 2026-12-01 至 12-02。构建机为一台 Debian 13 虚拟机（k8s-harbor，与 Harbor 同机），流水线 GitHub Actions（self-hosted runner）→ Harbor（192.168.114.136）→ 集群。终端输出逐字存档，除注明省略外未改一字。这是「应用交付系列」D 线的第一篇——[系列第一篇《从零点亮 CI》](ci-lightup.md)结尾留了个问题：镜像为什么要爬两个半小时的海关仓。这一篇来回答它。

## 两个数字，同一条流水线

8841.8 秒。这是[「CI 点亮记」](ci-lightup.md)里最重的一笔税：GHCR 构建完的 140MB 镜像，我用 ctr 从 ghcr.io 往 master01 搬，实测搬运时长——两个半小时，约 15 KiB/s。同一趟路在[滚动发布第一课](rolling-update-first-lesson.md)里又验过一次，3647.6 秒、39.4 KiB/s。两个数据点量级相同——慢腿不是偶发，是跨境限速的恒定形态。

33 秒。这是 2026-12-02 上午一次 dispatch 从收单到全绿的耗时——同样的 mkdocs build 加 docker build，构建完直接落进内网 Harbor，Push 这一步耗时 0 秒。从"源码改动"到"影子站吃上新镜像"，不再有任何一个环节需要出机房。

中间发生了什么？一句话：**构建厂搬了家**。Actions 还是那个 Actions，workflow 还是那份 workflow，变的只有一件事——job 不再跑到微软云的临时容器里，而是落到我自己机房的一台虚拟机上。这篇写的就是这次搬家：怎么装、装完第一次跑怎么死的、以及最后那个"工人下班了活会不会丢"的实验。

## 慢腿账本：三段搬运税

先把旧账摊开。自托管之前的镜像之旅是这样的：

- **构建完推 GHCR**：镜像出机房，跨海上传，快慢看运气
- **ctr 从 GHCR 拉回 master01**：跨境慢腿，全量搬运一小时起步（实测 3647.6 秒）
- **master01 retag 后推 Harbor**：内网，秒级

三段里只有最后一段是顺的。每发一版镜像，前两段税都要重交一次——层缓存能省一点，但内容层（代码改一行，那一层就得全量重下）永远全价。Dex 镜像在 [GitOps 收官](gitops-drift-20min.md)里实测 603.9 秒、80.4 KiB/s，还是靠 GHCR 那边排队慢慢磨。

税的名义征收入是 GFW，但真正的漏洞在架构：**构建机和运行时集群隔着一片外网，制品却明明要落在同一个内网**。[CI 点亮记](ci-lightup.md)里搭的 Harbor（192.168.114.136）就跑在一台 Debian 13 虚拟机上，上面还躺着 [GitOps 收官](gitops-drift-20min.md)里复活的 gitea。既然仓库、镜像仓都在这台机器上，那把构建厂也搬过来，流水线就再不用出机房了。站内[私有云部署经验总结](../kubernetes/practice/10-takeaways.md)也记录过 Gitea、Harbor、ArgoCD 组成的这条交付链路。

## 选址与装机：四步走完，坑埋了三处

宿主没什么好犹豫的——就是 Harbor VM 自己。构建产物 push 的目的地是 localhost，这一步省掉的网络是整条链上最贵的那段。先探一下这台 VM 到 GitHub 三个端点的路：

```bash
curl -sS -I https://api.github.com | head -1 ; curl -sS -I https://objects.githubusercontent.com | head -1 ; curl -sS -I https://codeload.github.com | head -1
```

```
HTTP/2 200 
HTTP/2 404 
HTTP/2 301 
```

三个握手全通（404 也算通——TLS 握手完成了，被墙是超时或 reset，不是状态码）。控制面无障碍。事后证明这个判断只对了一半：控制面是通的，**数据面是限速的**，这个伏笔在第一次构建就爆了。

装机按 GitHub 页面给的命令走四步。下载 runner 压缩包时撞了第一个坑：curl 直连下载慢得没法用，最后是从别的机器下载再传上去的——这台 VM 的外网出口什么水平，装个包就领教了。

第二个坑在依赖检查。runner 本体是 .NET 程序，缺 libicu 直接 FailFast。我先按报错文案里的名字 `icu-libs` 去装，装不上——后来才反应过来那是 SUSE 的包名，Debian 的包名带版本后缀。其实不用猜版本号，runner 包里自带官方依赖脚本，它会自己 apt 装对版本：

```bash
sudo bash ~/actions-runner/bin/installdependencies.sh
```

输出里先报了 80、79、78、77 一串 E: unable to locate——这不是失败，是脚本的标准兜底枚举，试遍高版本最后落在 trixie 仓库里实际存在的 libicu76 上，krb5、lttng、openssl 一并补齐，`Finish Install Dependencies` 收尾。

第三个坑最隐蔽，也最好玩：装完依赖跑 `./svc.sh`，报 No such file。翻了一圈才明白——**svc.sh 是 config.sh 成功之后才生成的**。我只完成了下载和装依赖，注册（config）这步压根没跑过，svc.sh 只存在于它的生成逻辑里。补上注册就顺了：

```bash
cd ~/actions-runner && ./config.sh --url https://github.com/hfei929/1hair-labs --token <页面token> --labels harbor-vm && ./svc.sh install && sudo ./svc.sh start && ./svc.sh status
```

!!! tip "命令从页面照抄，不抄别人的"
    config 命令里的 token 是一次性的、一小时过期，版本号也随版本变。GitHub 页面上 **Settings → Actions → Runners → New self-hosted runner** 给的命令自带这两个活参数——照抄页面，别抄文章里的（包括这篇）。注册时追加 `--labels harbor-vm`，这个标签是后面 workflow 路由的依据。

status 显示 `active (running)`，GitHub 页面上 runner 变 **Idle**，装机收工。

## Runner 到底是什么：一个长轮询客户端

装机过程简单，但有几个概念值得掰开，因为我一开始也没想清楚。

`Listening for Jobs` 这个进程，本质是一个**长轮询客户端**：每隔几十秒向 api.github.com 发一次 HTTPS 请求，问"有没有我的活"。方向是它主动出去问——所以它不需要公网 IP、不需要开入站端口，GFW 影响的是快慢，不影响可用性。job 从哪来？workflow 里那行 `runs-on:`。写 `ubuntu-latest`，调度器把 job 派到微软云的临时容器；改成 `runs-on: [self-hosted, harbor-vm]`，调度器就只找带 harbor-vm 标签的 runner。没有 runner 在线，job 排队挂着，不会丢——这个特性后面有专门的实验。

job 派下来之后，runner 在本地 shell 里逐个 step 执行。关键分界在这：**workflow 的"怎么干"存在 GitHub，"在哪干"和"产物去哪"归 runner 侧**。以前两样都在微软那边，现在数据面全在我机房——checkout 从内网 gitea 拉，push 到 localhost 的 Harbor，只有日志实时推回 GitHub，页面上照常看绿勾。

还有一个必须关的安全阀：repo 是公开的，自托管 runner 加公开仓库是个已知的风险组合——陌生人的 PR 默认可能触发到 runner 上执行代码，而 runner 上有 docker 权限。Settings → Actions → General → Fork pull request workflows 里确认选的是 **Require approval for all external contributors**。

## 第一次构建：checkout 步烧了十二分钟

workflow 改三处：`runs-on` 换标签，push 目的地 GHCR 改 Harbor（`docker login` 带 `--plain-http`，push 地址 localhost），GHCR 双 tag 步骤退役。镜像 tag 用 `$(git rev-parse --short HEAD)`，和 commit 严格对齐。另外把 `push:` 触发删了，只留 `workflow_dispatch`——原因后面说。

基础镜像先备货。nginx:stable-alpine 从 Docker Hub 直拉是断的，华源七层全下再 retag，老套路：

```bash
if docker pull swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/library/nginx:stable-alpine ; then docker tag swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/library/nginx:stable-alpine nginx:stable-alpine && echo TAGGED ; else echo PULL_FAILED ; fi
```

```
stable-alpine: Pulling from ddn-k8s/docker.io/library/nginx
43c4264eed91: Pull complete 
...
6592d833752c: Pull complete 
f4cab7bcfad1b: Pull complete 
Digest: sha256:fe1e49f651f17d76125ec615ec04c5121cefeef6864cb7e394ceab3b65e28152
Status: Downloaded newer image for swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/library/nginx:stable-alpine
TAGGED
```

dispatch。runner 日志显示接单了：

```
2026-12-01 08:08:42Z: Running job: build
2026-12-01 08:20:34Z: Job build completed with result: Failed
```

十二分钟，Failed。点开 log，死在 Checkout 步——根本没走到 mkdocs：

```text
Failed to connect to github.com port 443 after 133936 ms
GnuTLS recv error (-110): The TLS connection was non-properly terminated.
fatal: early EOF
```

这很讽刺：我特意把构建厂搬进了机房，就是为了让数据面不出外网——结果 checkout 还在直连 github.com。actions/checkout 这个 action 的默认行为是从 workflow 所在的 GitHub 仓库拉源码，runner 在哪它不关心。

但在改方案之前，先做一组对照实验。之前的判断是"这台 VM 连 GitHub 被 GFW 掐死"，可 [gitea mirror](gitops-drift-20min.md) 从同一台机器同步 GitHub 成功过，说明不是彻底黑洞。两个 clone 各跑 90 秒，一个默认 HTTP/2，一个强制 HTTP/1.1 换指纹：

```bash
timeout 90 git clone --depth 1 https://github.com/hfei929/1hair-labs.git /tmp/gt1 ; echo "EXIT1=$?" ; rm -rf /tmp/gt1
```

```text
remote: Enumerating objects: 560, done.
remote: Counting objects: 100% (560/560), done.
EXIT1=124 objects:   3% (21/560), 2.85 MiB | 29.00 KiB/s  
```

```bash
timeout 90 git -c http.version=HTTP/1.1 clone --depth 1 https://github.com/hfei929/1hair-labs.git /tmp/gt2 ; echo "EXIT2=$?" ; rm -rf /tmp/gt2
```

```text
EXIT2=124 objects:   3% (20/560), 2.76 MiB | 32.00 KiB/s  
```

两条同死，但死相改变了认知：**不是被掐死，是被限速**。两次连接都成功了，握手、Enumerating、Counting 全过，还实收了 2.8 MiB 数据——速度钉死在 29 到 32 KiB/s，90 秒爬完 3%。仓库全量 134 MiB（后来那次内网 clone 的实数），按 30 KiB/s 爬要一个多小时。HTTP/1.1 换指纹没用，因为 GFW 对 github.com 的打法根本不是断，是限。

这个对照实验还顺手解了两桩历史悬案：11-27 push 撞黑洞两次第三次过，是因为小流量挤得过限速的水漏；gitea mirror 能同步成功，是因为后台任务有无限时间慢慢爬——30 KiB/s 爬一个多小时也能爬完，我的 CI job 没有这个预算可烧。

所以 checkout 改走内网：gitea 里已有全量仓库，clone URL 直接用 ArgoCD 正在用的那个（真话源是 `kubectl -n argocd get application site -o jsonpath='{.spec.source.repoURL}'` 的输出，不是记忆）：

```text
http://192.168.114.136:3000/hfei/1hair-labs.git
```

同一个 commit，从 gitea 拉：

```text
Cloning into '/tmp/gt3'...
remote: Enumerating objects: 560, done.
Receiving objects: 100% (560/560), 134.10 MiB | 59.81 MiB/s, done.
```

59.81 MiB/s 对 29 KiB/s——两千倍的差距，就是内网和外网限速的差距。同一段代码，从哪儿拉决定了流水线的死活。

!!! warning "push 触发与 mirror 滞后是时序对头"
    checkout 改走 gitea 后，`push:` 自动触发就必须删掉：push 之后 gitea mirror 还没同步到新 commit，runner 从内网拉出来的是旧版，会**静默构建出旧版镜像**——不报错，只是错。发布流程变成：push GitHub → gitea 点同步 → 手动 dispatch。慢一步，但每一步都看得见。

## 四十秒的 exit 128：在自己脚下的目录里删自己

checkout 换了源，新一轮 dispatch，四十秒死掉，exit code 128——git 家族的错码，不是网络也不是权限。真凶在 workflow 自己写的清理逻辑里：

```yaml
- name: Checkout from gitea
  run: |
    rm -rf "$GITHUB_WORKSPACE"
    git clone --depth 1 http://192.168.114.136:3000/hfei/1hair-labs.git "$GITHUB_WORKSPACE"
```

问题是 **run 步骤的 shell 就站在 workspace 里**。第一行把它脚下的目录连根删掉，shell 的 PWD 变成悬空 inode；第二行 mkdir 重建的是同名新目录，但 shell 还站在旧的坟上；`git clone ... "$GITHUB_WORKSPACE"` 一解析路径就 fatal。手动测试时 clone 到 /tmp/gt3 没暴露这个差异——因为那不是"在要删的目录里删自己"。

修法是先撤离再动手：

```yaml
- name: Checkout from gitea
  run: |
    cd /tmp
    rm -rf "$GITHUB_WORKSPACE"
    git clone --depth 1 http://192.168.114.136:3000/hfei/1hair-labs.git "$GITHUB_WORKSPACE"
    cd "$GITHUB_WORKSPACE"
    git log -1 --format='gitea HEAD: %h %s'
    echo "GitHub trigger SHA: $GITHUB_SHA"
```

多出来的最后两行不是装饰。Checkout 改走 gitea 之后，源码有两个来源（gitea HEAD 和 GitHub trigger SHA），mirror 滞后时两者会不一致——事后真撞上过一次：gitea HEAD 停在 02fd78a，trigger SHA 是 e5eee948，落后两个 commit。那次没出事纯属运气：落后的两个 commit 改的都是 workflow 文件本身（job 执行的流程定义走 GitHub 版），构建内容 docs/ 两版完全一样。**但如果改的是文章，打出来的就是旧站镜像**。这两行打印就是双 sha 对照哨，每次 dispatch 后扫一眼，不一致就去 gitea 点同步。

## exit 127 与 Debian 13 的三连：云上脚本到内网水土不服

悬空雷排掉，死点后移，接下来三连败全是同一类病：**为 GitHub 托管 runner 写的步骤，在 Debian 13 上水土不服**。

第一刀是 actions/setup-python。报错很直白：

```text
The version '3.12' with architecture 'x64' was not found for Debian 13
```

这个 action 的工作方式是为托管 runner（Ubuntu）下载微软预编译的 Python——云端没有 trixie 的产物。修法是整步删掉，用 VM 自己的 Python 3。

第二刀在 pip 装包的门口。Debian 12 起系统 Python 被 PEP 668 标记为 externally-managed，pip 裸装直接被拒。构建环境是一次性的，无所谓污染，`--break-system-packages` 放行。

第三刀最刁：包"装成功了"，下一步 `mkdocs build` 却报 exit 127，command not found。exit 127 不是网络不是权限，是 PATH 上找不到人——pip 装包时因为无 root 权限自动降级成 user 安装，mkdocs 落在了 `~/.local/bin`，runner 的 PATH 不含这个目录。

三刀一个修法：全部改走 `python3 -m` 调用，模块导入不依赖脚本在不在 PATH：

```yaml
- name: Install MkDocs
  run: python3 -m pip install --break-system-packages mkdocs-material mkdocs-minify-plugin mkdocs-glightbox
- name: Build site
  run: python3 -m mkdocs build
```

## 四十一秒的绿勾，和 0 秒的 Install

又 dispatch。这次全绿：

```text
2026-12-01 09:25:03Z: Running job: build
2026-12-01 09:25:44Z: Job build completed with result: Succeeded
```

41 秒。步骤拆开看：

- Checkout from gitea：4s
- Install MkDocs：**0s**
- Build site：17s
- Build image：5s
- Login Harbor：0s
- Push：7s

Install 0s 不是骗人——上一轮失败时 pip 已经把三个包装进了 user site，这一轮 `python3 -m` 直接吃现成。Push 7 秒，是 localhost 的 7 秒。GHCR 时代光搬运一段就要 8841.8 秒，现在从源码到上架 41 秒。

## 服务化：run.sh 关窗口就死

41 秒绿勾之后，runner 还是前台 `./run.sh` 跑着——SSH 会话一断它就下线，job 会排队等一个已经消失的工人。svc.sh 把它装成 [systemd 服务](../linux/base-system/systemd-explained.md)：

```bash
sudo ./svc.sh install && sudo ./svc.sh start && sudo ./svc.sh status
```

systemd 接管后第一次接单是第二天早上（#28，39 秒绿）。服务态的硬底子是一次顺手的 stop 看出来的——systemd 停服务时给了它一份账单：

```text
Dec 02 09:47:40 k8s-harbor systemd[1]: actions.runner.hfei929-1hair-labs.k8s-harbor.service: Deactivated successfully.
Dec 02 09:47:40 k8s-harbor systemd[1]: actions.runner.hfei929-1hair-labs.k8s-harbor.service: Consumed 33.728s CPU time, 695.4M memory peak.
```

`Duration: 16h 7min 42.568s`——16 个小时的常驻，总共只花了 33.7 秒 CPU 时间，内存峰值 695M。一个常驻 CI 工人的运行成本，比一条 kubectl 命令的输出还便宜。`systemctl is-enabled` 确认 enabled，VM 重启它自己回来，这台 VM 重启后 CI 不需要任何人碰。

## 工人下班，活会丢吗：一个五分钟的实验

服务态最大的卖点其实是容错——但"job 排队不丢"这句我此前只是照文档说的，没验过。顺手设计了一个实验，全程五分钟：

第一步，把服务停掉：

```bash
systemctl is-enabled actions.runner.hfei929-1hair-labs.k8s-harbor && sudo systemctl stop actions.runner.hfei929-1hair-labs.k8s-harbor && systemctl status actions.runner.hfei929-1hair-labs.k8s-harbor --no-pager | head -6
```

```text
enabled
○ actions.runner.hfei929-1hair-labs.k8s-harbor.service - GitHub Actions Runner (hfei929-1hair-labs.k8s-harbor)
     Loaded: loaded (/etc/systemd/system/actions.runner.hfei929-1hair-labs.k8s-harbor.service; enabled; preset: enabled)
     Active: inactive (dead) since Wed 2026-12-02 09:47:40 CST; 11ms ago
```

GitHub 页面上 runner 立刻变 **Offline**。这时 dispatch 一次，job 的状态停在 **Queued**——黄点挂着，一分钟、两分钟，不动。队列在 GitHub 手里，工人不在就没人干活，但活也不丢。

第二步，把服务拉起来，15 秒后看日志：

```bash
sudo systemctl start actions.runner.hfei929-1hair-labs.k8s-harbor && sleep 15 && sudo journalctl -u actions.runner.hfei929-1hair-labs.k8s-harbor.service -n 12 --no-pager
```

```text
Dec 02 10:04:40 k8s-harbor systemd[1]: Started actions.runner.hfei929-1hair-labs.k8s-harbor.service ...
Dec 02 10:04:46 k8s-harbor runsvc.sh[1155486]: √ Connected to GitHub
Dec 02 10:04:48 k8s-harbor runsvc.sh[1155486]: 2026-12-02 02:04:48Z: Listening for Jobs
Dec 02 10:04:54 k8s-harbor runsvc.sh[1155486]: 2026-12-02 02:04:54Z: Running job: build
```

从 start 到接单 14 秒：6 秒重连，6 秒派发——不是轮询周期的等待，listener 长连接重连即派发。Queued 里的 job 原样跑完，33 秒全绿。这轮 Push 步骤直接显示 0s：docs 没变，所有层在 Harbor 里都有，只传了 manifest。层缓存的终局形态，就是发布一次只付 manifest 的成本。

## 收官：pin 追平，全链只剩 git 和一个按钮

新镜像落进 Harbor 之后，最后一件事是让[影子站](waline-3acts.md)吃上它。[GitOps 收官](gitops-drift-20min.md)里 pin 住的 `deploy/site.yaml`，image 字段从旧仓旧 tag 改成新地址，commit push，gitea 同步，ArgoCD 自动滚——这一次连 dispatch 都不用点：

```bash
kubectl -n hairlabs-site rollout status deploy/site && kubectl -n hairlabs-site get deploy site -o jsonpath='{.spec.template.spec.containers[0].image}' ; echo
```

```text
deployment "site" successfully rolled out
192.168.114.136/hairlabs/1hair-site:e5eee94
```

三方 sha 对账：GitHub 主页的 commit 短码（7 位）、gitea HEAD（10 位）、Harbor 的镜像 tag，同一个 commit 的三种位宽写法，逐字一致。ArgoCD 树上 Synced + Healthy。

现在这条链的完整形态：

```mermaid
flowchart TD
    A["Mac 改 markdown"] -->|"git push"| B["GitHub 仓库"]
    B -->|"手动 dispatch"| C["自托管 runner（k8s-harbor VM）"]
    C -->|"内网 clone 59.81 MiB/s"| D["gitea mirror"]
    C -->|"mkdocs build + docker build"| E["docker build 产物"]
    E -->|"localhost push 7s"| F["Harbor 192.168.114.136"]
    D -.->|"mirror 同步"| B
    F -->|"ArgoCD auto-sync 自动滚动"| G["worker03 影子站"]
    style A fill:#f6c177
    style B fill:#326ce5,color:#fff
    style C fill:#3fb950
    style D fill:#326ce5,color:#fff
    style E fill:#f6c177
    style F fill:#326ce5,color:#fff
    style G fill:#3fb950
```

构建机、镜像仓、git mirror 同住一台 VM，整条数据面没有一个包需要出国。人碰的东西只剩两样：git 和一个 dispatch 按钮。

## 边界与代价

这套形态不是没有代价，有三处要知道自己在用什么换什么：

**runner 是单点**。k8s-harbor 这台 VM 挂了，CI 就停——job 会 Queued 排队，VM 修好起来后自动续跑（上面实验验过的机制），但期间没人构建。对个人项目这完全够用；企业场景会养多个 runner 挂同一个标签分流。

**dispatch-only 是用实时换正确**。push 不自动触发，每版镜像多一步"点 gitea 同步 + 手动 dispatch"。换来的是 mirror 滞后不可能静默吃掉你的构建内容——对影子站，慢一步比对错一版便宜。自动化的做法是 gitea API 感知同步完成后触发 dispatch，留作下一步。

**构建环境的漂移无声无息**。docs 一个字没改，两次构建出的镜像 digest 却不同（403d487c 对 954db2e5）——pip 装的包版本变了，差异进了 site 内容或镜像 config。内网构建机没有"每次全新容器"的隔离，宿主机环境会渗进产物。下一个值得装的设备就是构建机上的版本锁定和镜像扫描——那是下一篇的事。

## 这一篇学到的

- **限速和断墙是两种故障**：连接成功、握手全过、速度 30 KiB/s——被掐的另一种形态是慢慢放。判据不是"连不连得上"，是"全量数据要多久"
- **服务态不只是"后台跑"**：systemd 给的是开机自启、崩溃重启、16 小时 33.7 秒 CPU 的成本账单，和"工人下班活不丢"的队列语义
- **run 步骤的 cwd 就是 workspace**：rm -rf 删自己脚下的目录，shell 会站在悬空 inode 上把接下来的每一步都带进沟里
- **云上 workflow 搬内网，预设环境全是雷**：setup-python 没有 trixie 产物、PEP 668 拦 pip、user 安装掉进 PATH 盲区——`python3 -m` 一个修法盖住后两个，第一个只能删
- **双源必有滞后**：checkout 改走 mirror 的那一刻起，源就有两个版本，双 sha 打印是必须的哨兵

下一篇接着这条链往下补装备：构建出来的镜像，凭什么信它能安全上架？Trivy 扫描进流水线，是 D 线的下一个设备。

## 推荐阅读

- [从零点亮 CI：GitHub Actions 构建站点镜像，和两个半小时的海关仓](ci-lightup.md)：本文要还的第一笔税，8841.8 秒与 GHCR → Harbor 的原始记录。
- [滚动发布第一课：进度条说只传了 14.7KB，Harbor 磁盘躺着 147MB](rolling-update-first-lesson.md)：3647.6 秒慢腿的第二次实测，以及镜像追平、滚动发布与回滚的前置。
- [影子站进 GitOps：漂移挂了 20 分钟没人管，开关一开 1 秒拉回](gitops-drift-20min.md)：gitea mirror、ArgoCD 接管与 `deploy/site.yaml` pin sha 的由来。
- [影子站第一位居民：Waline 开光三幕战](waline-3acts.md)：Harbor 内网拉镜像的运行时一侧——八次实测 68-90ms，以及有状态应用入住的坑。
- [systemd 服务管理：现代 Linux 的 init 系统与服务管理](../linux/base-system/systemd-explained.md)：`svc.sh` 装出来的 Unit、开机自启与 journal 查询。
- [完整部署私有云经验总结](../kubernetes/practice/10-takeaways.md)：Gitea → Harbor → ArgoCD → Kubernetes 的整条私有云交付链。

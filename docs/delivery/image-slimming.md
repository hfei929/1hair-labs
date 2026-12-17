---
title: 镜像瘦身实战：147MB 内容层拆成稳定图片层与动态站点层
description: 实测影子站 Docker 镜像瘦身：把 MkDocs 站点的图片目录按栏目拆成六个稳定镜像层，动态 HTML 与正文保留独立内容层，将单次构建传输字节从 147,335,579B 降到 45,318,290B，并记录首次分层翻车、mtime 猜想和 buildkit 缓存差异。
keywords:
  - Docker 镜像瘦身
  - Docker 多层镜像
  - MkDocs 镜像优化
  - COPY 分层
  - Harbor registry.log
  - 镜像增量传输
  - 内容层
  - blob digest
  - BuildKit 缓存
  - GitHub Actions
tags:
  - Docker
  - 镜像优化
  - Harbor
  - CI/CD
  - BuildKit
  - 应用交付
series: 应用交付
series_order: 9
---

# 镜像瘦身实录：147,335,579 字节变 45,318,290 字节，中间还翻了一次车

> **实测声明**：本文所有数字来自 2026-12-15 在 runner VM（136）上的 layerlab 实验和当天 11:22 的 workflow 正式构建，Harbor 端字节数取自 registry 日志（UTC 03:22 = 本地 11:22）。站点内容当天没变，所以这是同一批文件在两种 Dockerfile 下的对账。本文承接[影子站镜像锁定篇](image-locking.md)，继续优化镜像体积与增量传输。

我的站点镜像有个老毛病：每次发文 push 一版，[Harbor](rolling-update-first-lesson.md) 里的层积岩就厚一圈。底座是锁死的（[镜像锁定篇](image-locking.md) 已做 digest pin），配置层 222 字节——真正每次都在动的，是那个把整站一把梭的 `COPY site/`：一个 147MB 的巨型 blob，每次发文全量重传、全量落盘。

这次把它拆了。但过程比预想曲折——第一版方案翻车，改出来的镜像比原方案还肥一倍；真凶藏在一个大家平时根本不会看一眼的地方：文件的修改时间。最后靠最笨的物理隔离收的场，Harbor 端字节对账：**147,335,579B → 45,318,290B，降 3.25 倍**。

这篇文章把整个弯路原样记下来——包括翻车那一段，因为翻车的原因比方案本身有意思。

## 每次发文，Harbor 都胖一圈

先看案发现场。Harbor 里 1hair-site 的 artifact 列表，改造前长这样：

| artifact | 大小 | 说明 |
|---|---|---|
| e1b63959 | 167.92MiB | 当时的 latest |
| f5282aae | 167.92MiB | |
| 2769bb6d | 167.92MiB | |
| 403d487c | 158.38MiB | |
| 954db2e5 | 158.38MiB | |

一个版本 ~168MiB，全往磁盘上摞。11-18 那次更狠：GHCR 时代遗留的慢腿数据是 3647.6 秒爬完 140.5MB——9 层缓存都命中了，就因为内容层是一整块，那块永远全量重下。

（11-18 GHCR 慢腿细节在[滚动发布第一课](rolling-update-first-lesson.md)里讲过，这里不展开。）

问题不在底座、不在配置，在 Dockerfile 的结构。当时的写法简单粗暴：

```dockerfile
FROM 192.168.114.136/hairlabs/nginx:stable-alpine@sha256:b1a81ddc9e4cf2f1f96a818d9b0fb91c68465bd1ee0f49c7795955c904eb63e1
COPY site/ /usr/share/nginx/html/
COPY nginx-site.conf /etc/nginx/conf.d/default.conf
```

两条 COPY。第二条 222 字节雷打不动；第一条把整个站点——html、js、css、图片、字体——打成一个层。层没有内部结构，对缓存和传输来说它就是一个原子：改一个标点符号，147MB 重新来一遍。

## 给 155MB 的站点做解剖

拆层之前得先知道拆什么。在 Mac 上对构建产物做了个 CT：

```bash
du -sh site/assets/* | sort -rh | head -20
```

```text
124M    site/assets/images
2.3M    site/assets/javascripts
2.0M    site/assets/1hairlabs-favicon-old.png
1.5M    site/assets/index-banner.png
1.1M    site/assets/1hairlabs-logo-v1.png
244K    site/assets/1hairlabs-logo-v2.png
224K    site/assets/stylesheets
104K    site/assets/1hairlabs-logo.png
8.0K    site/assets/1hairlabs-favicon.png
```

一大半是图片。再往里钻一层：

```bash
du -sh site/assets/images/* | sort -rh | head -25
```

```text
 65M    site/assets/images/lab
 45M    site/assets/images/kubernetes
5.1M    site/assets/images/deployment
4.5M    site/assets/images/wechat-public
2.8M    site/assets/images/linux
1.8M    site/assets/images/monitoring
4.0K    site/assets/images/favicon.png
```

好消息：图片是按栏目分目录的。坏消息：每个栏目都是庞然大物——lab 65M 里，光故障演练系列的单张 png 就有 2-4.8M：

```text
4.8M    site/assets/images/lab/ha故障演练-pod负载稳定.png
3.4M    site/assets/images/lab/pod依然正常运行.png
2.5M    site/assets/images/lab/ha故障演练3pod状态.png
2.5M    site/assets/images/lab/ha故障演练3封面.png
```

这个画像决定了优化路线：**png 已经是压缩格式，gzip 再过一遍几乎不缩水，动图片本身是另一个战场**（后面还会看到 registry 日志里的字节印证这一点）。眼下能做的是动结构——把图片从"每次发文都在变的那个层"里挪出去。

正好图片按栏目分目录，一个栏目一层，新文章带哪个栏目的新图，就只击穿哪个层。

## 第一版方案：先把稳定层拆出来

思路很直接：六个 images 目录先行 COPY（它们是稳定层），最后 `COPY site/` 收尾。当时心里预期 buildkit 会"聪明地"发现重复——images 已经在前面层里了，最后层里应该只剩 html 正文。

先说清楚实验环境：不动 git、不动 workflow，直接在 runner VM 上开个"层实验室"，5 分钟出判决：

```bash
cd /tmp && rm -rf layerlab && git clone --depth 1 http://192.168.114.136:3000/hfei/1hair-labs.git layerlab && cd layerlab && python3 -m mkdocs build && printf '...' > nginx-site.conf && printf '...' > Dockerfile && cat Dockerfile
```

clone 134.14 MiB，mkdocs build 16.89 秒。改造版 Dockerfile 长这样：

```dockerfile
FROM 192.168.114.136/hairlabs/nginx:stable-alpine@sha256:b1a81ddc9e4cf2f1f96a818d9b0fb91c68465bd1ee0f49c7795955c904eb63e1
COPY nginx-site.conf /etc/nginx/conf.d/default.conf
COPY site/assets/images/lab/ /usr/share/nginx/html/assets/images/lab/
COPY site/assets/images/kubernetes/ /usr/share/nginx/html/assets/images/kubernetes/
COPY site/assets/images/deployment/ /usr/share/nginx/html/assets/images/deployment/
COPY site/assets/images/wechat-public/ /usr/share/nginx/html/assets/images/wechat-public/
COPY site/assets/images/linux/ /usr/share/nginx/html/assets/images/linux/
COPY site/assets/images/monitoring/ /usr/share/nginx/html/assets/images/monitoring/
COPY site/ /usr/share/nginx/html/
```

注意 COPY 的目标路径没变——images 还是写到 `/usr/share/nginx/html/assets/images/` 下面，只是提前单独 COPY 了一遍。然后构建：

```bash
docker build --provenance=false -t layerlab:test . && docker history layerlab:test | head -15
```

## 翻车：比原来还肥

```text
[+] Building 4.8s (14/14) FINISHED                                               docker:default
 => [internal] load build context                                               1.0s
 => => transferring context: 172.90MB                                          1.0s
 => CACHED [1/9] FROM ...nginx:stable-alpine@sha256:b1a81ddc...                 0.0s
 => [2/9] COPY nginx-site.conf /etc/nginx/conf.d/default.conf                   0.5s
 => [3/9] COPY site/assets/images/lab/ ...                                      0.4s
 => [4/9] COPY site/assets/images/kubernetes/ ...                               0.3s
 ...
 => [9/9] COPY site/ /usr/share/nginx/html/                                     1.0s
```

`docker history` 是判决书：

```text
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
fdf200bd4358   1 second ago    COPY site/ /usr/share/nginx/html/ # buildkit    173MB     buildkit.dockerfile.v0
<missing>      2 seconds ago   COPY site/assets/images/monitoring/ /usr/sha…   1.85MB    buildkit.dockerfile.v0
<missing>      2 seconds ago   COPY site/assets/images/linux/ /usr/share/ng…   2.92MB    buildkit.dockerfile.v0
<missing>      2 seconds ago   COPY site/assets/images/wechat-public/ /usr/…   4.71MB    buildkit.dockerfile.v0
<missing>      3 seconds ago   COPY site/assets/images/deployment/ /usr/sha…   5.13MB    buildkit.dockerfile.v0
<missing>      3 seconds ago   COPY site/assets/images/kubernetes/ /usr/sha…   47MB      buildkit.dockerfile.v0
<missing>      3 seconds ago   COPY site/assets/images/lab/ /usr/share/ngin…   67.6MB    buildkit.dockerfile.v0
<missing>      3 seconds ago   COPY nginx-site.conf /etc/nginx/conf.d/defau…   222B      buildkit.dockerfile.v0
<missing>      5 days ago      RUN /bin/sh -c set -x     && apkArch="$(cat …   49.6MB    buildkit.dockerfile.v0
<missing>      5 days ago      ENV ACME_VERSION=0.4.2                          0B        buildkit.dockerfile.v0
<missing>      5 days ago      ENV NJS_RELEASE=1                               0B        buildkit.dockerfile.v0
<missing>      5 days ago      ENV NJS_VERSION=1.0.2                           0B        buildkit.dockerfile.v0
<missing>      5 days ago      CMD ["nginx" "-g" "daemon off;"]                0B        buildkit.dockerfile.v0
<missing>      5 days ago      STOPSIGNAL SIGQUIT                              0B        buildkit.dockerfile.v0
```

最后一层 173MB。前面六个 images 层一个都没少写——全部照付，然后 `COPY site/` 又把它们原封不动再写一遍。层总和约 302MB，比原方案那个 147MB 内容层还肥了一倍。

我以为的"层去重"根本不存在。这两版方案之间隔着的，是 buildkit 对层 diff 的一条铁律。

## buildkit 的层 diff 不认"内容相同"

翻车的原因，说破就一句话：**buildkit 判定"文件变没变"，看的不只是内容，还有 mtime（修改时间）**。而 `COPY site/` 里面的 images 文件，和前面六层里的 images 文件，内容一模一样——但 mtime 不一样。

为什么会不一样？看实验的操作链：`git clone` 出来的文件，mtime 全部是 clone 那一刻；mkdocs build 再把 `site/` 全量重生一遍，mtime 又是 build 那一刻。等到最后一层 `COPY site/` 执行时，虽然 images 的字节和第三层到第八层完全相同，但在 buildkit 眼里这是一批"新文件"——整个重写进层，一个都不少。

也就是说，"同一个路径被两个 COPY 写两次"这个结构本身就是死路：后面那次 COPY 永远是全量覆盖，前面那次除了占地方什么都没换来。想当然的"先小后大"，在层 diff 的语义面前就是叠罗汉。

!!! warning "这条机制的适用边界"

    这里只下了实测撑得住的结论：覆盖式 COPY + mtime 全新 = 全量重写（173MB 是铁证）。buildkit 内部的 diff 算法细节没有展开源码考古，不猜。

## 第二版：最笨的物理隔离

想通死路在哪之后，解法反而土得掉渣：**让最后那层 site 里根本没有 images**。没有覆盖，就没有重复：

```bash
cd /tmp/layerlab && rm -rf site-images && mv site/assets/images site-images && printf '...' > Dockerfile && docker build --provenance=false -t layerlab:v2 . && docker history layerlab:v2 | head -12
```

把 images 从 site 里 mv 出来（mv 不改文件内容，也不改 mtime），Dockerfile 改成从新位置 COPY，六个目标路径保持不变（站点 URL 不能变，html 里引用的还是 `/assets/images/...`）：

```dockerfile
FROM 192.168.114.136/hairlabs/nginx:stable-alpine@sha256:b1a81ddc9e4cf2f1f96a818d9b0fb91c68465bd1ee0f49c7795955c904eb63e1
COPY nginx-site.conf /etc/nginx/conf.d/default.conf
COPY site-images/lab/ /usr/share/nginx/html/assets/images/lab/
COPY site-images/kubernetes/ /usr/share/nginx/html/assets/images/kubernetes/
COPY site-images/deployment/ /usr/share/nginx/html/assets/images/deployment/
COPY site-images/wechat-public/ /usr/share/nginx/html/assets/images/wechat-public/
COPY site-images/linux/ /usr/share/nginx/html/assets/images/linux/
COPY site-images/monitoring/ /usr/share/nginx/html/assets/images/monitoring/
COPY site/ /usr/share/nginx/html/
```

这次没有 mtime 的戏份——没有任何一个路径被写两次，覆盖压根不存在。判决：

```text
[+] Building 1.8s (14/14) FINISHED                                               docker:default
 => [internal] load build context                                               0.8s
 => => transferring context: 129.36MB                                          0.8s
 => CACHED [3/9] COPY site-images/lab/ ...                                      0.0s
 => CACHED [4/9] COPY site-images/kubernetes/ ...                               0.0s
 => CACHED [5/9] COPY site-images/deployment/ ...                               0.0s
 => CACHED [6/9] COPY site-images/wechat-public/ ...                            0.0s
 => CACHED [7/9] COPY site-images/linux/ ...                                    0.0s
 => CACHED [8/9] COPY site-images/monitoring/ ...                               0.0s
 => [9/9] COPY site/ /usr/share/nginx/html/                                     0.6s
```

```text
IMAGE          CREATED                  CREATED BY                                      SIZE      COMMENT
46b0865dec3c   Less than a second ago   COPY site/ /usr/share/nginx/html/ # buildkit    43.5MB    buildkit.dockerfile.v0
<missing>      29 minutes ago           COPY site-images/monitoring/ /usr/share/ngin…   1.85MB    buildkit.dockerfile.v0
<missing>      29 minutes ago           COPY site-images/linux/ /usr/share/nginx/htm…   2.92MB    buildkit.dockerfile.v0
<missing>      29 minutes ago           COPY site-images/wechat-public/ /usr/share/n…   4.71MB    buildkit.dockerfile.v0
<missing>      29 minutes ago           COPY site-images/deployment/ /usr/share/ngin…   5.13MB    buildkit.dockerfile.v0
<missing>      29 minutes ago           COPY site-images/kubernetes/ /usr/share/ngin…   47MB      buildkit.dockerfile.v0
<missing>      29 minutes ago           COPY site-images/lab/ /usr/share/nginx/html/…   67.6MB    buildkit.dockerfile.v0
<missing>      29 minutes ago           COPY nginx-site.conf /etc/nginx/conf.d/defau…   222B      buildkit.dockerfile.v0
<missing>      5 days ago               RUN /bin/sh -c set -x     && apkArch="$(cat …   49.6MB    buildkit.dockerfile.v0
<missing>      5 days ago               ENV ACME_VERSION=0.4.2                          0B        buildkit.dockerfile.v0
<missing>      5 days ago               ENV NJS_RELEASE=1                               0B        buildkit.dockerfile.v0
```

最后一层 43.5MB。而且六层 images 全部 `CACHED`——直接复用了 25 分钟前第一版实验刚 COPY 过的同批文件。这顺带演示了层缓存的正确打开方式：文件字节不变，层就白嫖。

一个口径细节：动手前用 du 估的预测是 ~33M（du 报 MiB），实测 43.5MB（docker 报十进制 MB），量级对得上但差着两套单位。写预测值和实测值的时候别混着比，这是同一次实验里自己就撞上的口径坑。

## 层结构的两版对比

```mermaid
flowchart TD
    subgraph V1["第一版 - 覆盖式 COPY"]
        A1["nginx 底座<br/>digest pin b1a81ddc"] --> B1["conf 层 222B"]
        B1 --> C1["images 六层<br/>67.6 + 47 + 5.1 + 4.7 + 2.9 + 1.9 MB"]
        C1 --> D1["COPY site/ = 173MB<br/>images 全量重写一遍"]
    end
    subgraph V2["第二版 - 物理隔离"]
        A2["nginx 底座<br/>digest pin b1a81ddc"] --> B2["conf 层 222B"]
        B2 --> C2["site-images 六层<br/>字节不变 - digest 不变"]
        C2 --> D2["COPY site/ = 43.5MB<br/>只剩正文 html"]
    end
    style D1 fill:#f85149,color:#0d1117
    style D2 fill:#3fb950,color:#0d1117
    style C1 fill:#d29922,color:#0d1117
    style C2 fill:#3fb950,color:#0d1117
```

## 落进 workflow

实验过关，改正式 workflow。改动只有两处——Build site 步补一行 mv，Build image 步的 Dockerfile 换成 v2 版：

```yaml
      - name: Build site
        run: |
          python3 -m mkdocs build
          mv site/assets/images site-images
```

Dockerfile 部分（printf 单行版，结构和上面 cat 出来的逐字一致）：

```yaml
      - name: Build image
        run: |
          printf 'server {\n  listen 80;\n  server_name _;\n  root /usr/share/nginx/html;\n  index index.html;\n  error_page 404 /404.html;\n\n  location /oauth-services {\n    default_type application/json;\n    return 200 \x27{"services":[]}\x27;\n  }\n}\n' > nginx-site.conf
          printf 'FROM 192.168.114.136/hairlabs/nginx:stable-alpine@sha256:b1a81ddc9e4cf2f1f96a818d9b0fb91c68465bd1ee0f49c7795955c904eb63e1\nCOPY nginx-site.conf /etc/nginx/conf.d/default.conf\nCOPY site-images/lab/ /usr/share/nginx/html/assets/images/lab/\nCOPY site-images/kubernetes/ /usr/share/nginx/html/assets/images/kubernetes/\nCOPY site-images/deployment/ /usr/share/nginx/html/assets/images/deployment/\nCOPY site-images/wechat-public/ /usr/share/nginx/html/assets/images/wechat-public/\nCOPY site-images/linux/ /usr/share/nginx/html/assets/images/linux/\nCOPY site-images/monitoring/ /usr/share/nginx/html/assets/images/monitoring/\nCOPY site/ /usr/share/nginx/html/\n' > Dockerfile
          docker build --provenance=false -t 192.168.114.136/hairlabs/1hair-site:latest -t 192.168.114.136/hairlabs/1hair-site:$(git rev-parse --short HEAD) .
```

[Trivy 门禁](trivy-gate.md)、Harbor 登录、push 四步一字没动——D 线装的闸门继续在岗。

commit push，11:22 构建触发，43 秒全绿，`8c66226` 双 tag（latest + sha）上架 Harbor，artifact 变成 11 层。

先泼一盆冷水，因为我自己差点掉进去：Harbor 列表里新 artifact 显示 167.94MiB，旧的显示 167.92MiB——**总大小几乎没变**。这不是方案失灵：Harbor 显示的是整个镜像压缩后的全量，站点内容当天没变，全量当然一样。这个方案降的是"每次发文新增的存储和传输"，不是镜像全量。证据不在列表页，在 push 过程里。

## registry.log 的字节对账

Harbor 端真正收到了多少字节，registry 日志说了算。翻出上次发文 push 的记录做对照组：`PUT 0c631fc4 ... 147,335,579B`，耗时 1.31 秒——那个 147MB 大 blob 就是当时的内容层。

这次 push 的日志里，`_state` 里的 Offset 字段就是 blob 收到的完整字节数（和上次 147,335,579B 同口径，直接对账）：

| blob | 字节数 | 耗时 | 身份 |
|---|---|---|---|
| 7dc2d0c0 | 45,318,290 | PATCH 2.57s | **新 site 内容层** |
| 64fcf184 | 66,559,836 | PATCH 3.94s | lab images 层 |
| 5a1f848d | 26,533,788 | PATCH 3.44s | kubernetes images 层 |
| 9b109f2d | 329 | 18ms | config 元数据 |
| 77ca9e78 | 14,311 | 12ms | 小 blob |

主判决就是第一行：**45,318,290B 对 147,335,579B，降 3.25 倍**。两个数字同口径同实验，中间隔着一次翻车和一个 mv。

images 六层这次是全量上传的——这**不是**方案失灵，而是一次性建仓成本：Harbor 此前只有旧的 3 层 blob，这些新 blob 头一回上船。lab 层 66.6MB 对未压缩的 67.6MB 几乎没缩（png 压不动，解剖章埋的伏笔在这里兑现），kubernetes 层 47MB 压到 26.5MB（里面掺着 svg 和 html）。

建完仓之后才是这套结构的真正收益，机制在 blob 的定址规则里：**blob 按 sha256(内容) 命名，字节不变名字不变**。images 六个 blob 的字节不会因为发文而变，下次 push 时 docker 先 HEAD 问一句"这个 digest 有吗"，Harbor 说有，零字节传输；真正要传的只剩一个 45M 级的新 site 层。

还有一个口径细节照实记：docker history 显示新 site 层 43.5MB（未压缩），registry 收到 45,318,290B（压缩后传输字节），差了大约 4%。这个差值我还没定案，存疑挂着——两个数字来自不同环节，硬凑一个解释只会是编的。

## 下次发文见分晓

上面"blob 复用"目前还是机制推断，实锤要等下次发文 push。预注册判据写死在这里，到时候直接对：

1. push 日志里 6 个 images digest 只有 HEAD 200，没有对应的 PATCH/PUT
2. 唯一的大 PATCH 在 45M 量级（新 site 层）
3. 六个 images 层的 digest 和本次上架的值逐字一致

第 3 条不是废话，是这次复盘时新冒出来的隐患：**层 tar 包的文件头里带着 mtime**。workflow 每次构建都是 fresh clone，文件 mtime 全是 checkout 那一刻——如果 buildkit 打包时把源文件的 mtime 原样封进 tar，那么每次 clone 打出来的 images 层 tar 字节都会不同，digest 跟着变，6 个 blob 照样重传，复用被击穿。如果 buildkit 打包时规范化了 mtime，digest 才稳定。

这个隐患和构建速度那边的一个怪现象大概率是同一个案子：layerlab 实验里六层全 CACHED，正式 workflow 的 fresh clone 首构建六层全不 CACHED。两个症状，一个根因——mtime 到底进没进层 tar 的字节。下次发文构建，一锤定两案。

!!! note "判决怎么读"

    digest 一致 → 复用闭环成立，45M 稳态兑现。digest 不一致 → mtime 击穿复用，方案加一道规范化（构建后统一 touch，或找 buildkit 的确定性选项）再战——那就是方案 v3，翻车过程照例写文章。不管哪个结果，已兑现的 3.25 倍判决不受影响：那是对真实字节对出来的账，不靠机制推演。

## 还没解的账

- **mtime 双悬案**：上文那个。下次发文构建定案。
- **lab 大图治理**：65M 里最大的十张全是 2M 以上的 png，故障演练系列单张 4.8M。这是内容战场（压缩、转 webp、按需加载），和层结构是两笔账，另篇算。
- **Harbor retention**：sha tag 无限堆积，拟保留最近 5-10 个。动手前先算 blob 去重后的真实占用——列表页那个 167MiB 是压缩全量，实际磁盘增量比看着的小得多。
- **仓库卫生**：mkdocs 构建日志里躺着三个 Mac 同步盘冲突副本文件（`kubectl-drain - xxxx.local 的冲突副本 1 - 2026-09-24 03-03-36.md` 这种），顺手清。

147,335,579 → 45,318,290，中间是一次翻车和一个 mv。下次发文 push，见分晓。

## 推荐阅读

- [影子站镜像锁定：docs 没改一个字，digest 却换了两次](image-locking.md)：本文优化前的前置问题，理解为什么要 pin nginx 底座 digest、锁定 requirements.txt，并区分 manifest digest 与 image ID。
- [K8s 镜像上架前的安检门：Trivy 扫描进流水线，第一个拦下的是自家镜像](trivy-gate.md)：瘦身重构 Dockerfile 后仍应保留的镜像准入门禁，阅读本文的 Trivy gate 与镜像分层关系。
- [滚动发布第一课：进度条说只传了 14.7KB，Harbor 磁盘躺着 147MB](rolling-update-first-lesson.md)：本文引用的 Harbor 传输与磁盘数字由来，理解 ctr 进度条、registry 日志和镜像全量大小的口径差异。
- [影子站进 GitOps：漂移 20 分钟不自愈，开关一开 1 秒拉回](gitops-drift-20min.md)：镜像瘦身完成后，ArgoCD 如何发现部署漂移，并把影子站拉回更小、更确定的新镜像。
- [把构建厂搬进机房：self-hosted runner 落地记，两个半小时的搬运税归零](self-hosted-runner.md)：本篇实验运行的构建与推送链路，了解 Gitea mirror、self-hosted runner、Harbor 和影子站之间的关系。
- [应用交付总览](index.md)：查看镜像构建、锁定、扫描、分层瘦身与 GitOps 发布的完整系列脉络。

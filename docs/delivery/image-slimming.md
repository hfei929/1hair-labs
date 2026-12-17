---
title: 镜像瘦身实战：每次发文传输从 147MB 降到 26MB
description: 实测影子站 Docker 镜像瘦身：按栏目拆出稳定图片层，将动态站点内容与静态资源物理隔离，用 manifest digest 验证跨构建复用，并把首次发文增量传输从 147,335,579B 降到 26,548,473B，下降 5.6 倍。
keywords:
  - Docker 镜像瘦身
  - 镜像分层优化
  - MkDocs 镜像
  - Docker COPY 分层
  - Harbor 增量传输
  - manifest digest
  - BuildKit 缓存
  - registry 日志
  - 静态站点
  - CI/CD
tags:
  - Docker
  - 镜像优化
  - Harbor
  - BuildKit
  - CI/CD
  - 应用交付
series: 应用交付
series_order: 9
---

# 镜像瘦身实录：每次发文 147MB 变 26MB，中间还翻了一次车

> **实测声明**：本文所有数字来自 2026-12-15 在 runner VM（136）上的 layerlab 实验和当天 11:22 的 workflow 正式构建，Harbor 端字节数取自 registry 日志（UTC 03:22 = 本地 11:22）；12-17 发文 push（UTC 06:21 = 本地 14:21）的复用验证是写完这篇文章当天补上的。层身份全部对过 manifest（layers[].size + digest），不是按大小猜的。

我的站点镜像有个老毛病：每次发文 push 一版，[Harbor](rolling-update-first-lesson.md) 里的层积岩就厚一圈。底座是锁死的（[镜像锁定篇](image-locking.md) 已做 digest pin），配置层 222 字节——真正每次都在动的，是那个把整站一把梭的 `COPY site/`：一个 147MB 的巨型 blob，每次发文全量重传、全量落盘。

这次把它拆了。但过程比预想曲折——第一版方案翻车，改出来的镜像比原方案还肥一倍；真凶藏在一个大家平时根本不会看一眼的地方：文件的修改时间。最后靠最笨的物理隔离收的场，Harbor 端字节对账：**每次发文增量 147,335,579B → 26,548,473B，降 5.6 倍**（第二次发文实测）。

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

commit push，11:22 构建触发，43 秒全绿，`8c66226` 双 tag（latest + sha）上架 Harbor。Dockerfile 从 2 条 COPY 变 8 条，images 六层各自独立成层。

先泼一盆冷水，因为我自己差点掉进去：Harbor 列表里新 artifact 显示 167.94MiB，旧的显示 167.92MiB——**总大小几乎没变**。这不是方案失灵：Harbor 显示的是整个镜像压缩后的全量，站点内容当天没变，全量当然一样。这个方案降的是"每次发文新增的存储和传输"，不是镜像全量。证据不在列表页，在 push 过程里。

## registry.log 的字节对账

Harbor 端真正收到了多少字节，registry 日志说了算。翻出上次发文 push 的记录做对照组：`PUT 0c631fc4 ... 147,335,579B`，耗时 1.31 秒——那个 147MB 大 blob 就是当时的内容层。

这次 push 的日志里，`_state` 里的 Offset 字段就是 blob 收到的完整字节数（和上次 147,335,579B 同口径，直接对账）。这次 push 实际上传了 **9 个 blob**——底座 8 层 HEAD 命中（digest pin 的作用），新上的船是这 9 个：

| blob | 字节数 | 耗时 | 身份 |
|---|---|---|---|
| 9b109f2d | 329 | 18ms | conf 层（nginx-site.conf） |
| 77ca9e78 | 14,311 | 12ms | config JSON（构建历史，每次必变） |
| 23704333 | 1,745,252 | — | monitoring images 层 |
| ed4d3d68 | 2,662,828 | — | linux images 层 |
| 8db836a5 | 144,007 | — | wechat images 层（见下文，反常） |
| b14dfd6f | 4,609,577 | — | deployment images 层 |
| 5a1f848d | 26,533,788 | PATCH 3.44s | **site 内容层** |
| 7dc2d0c0 | 45,318,290 | PATCH 2.57s | kubernetes images 层 |
| 64fcf184 | 66,559,836 | PATCH 3.94s | lab images 层 |

建仓总量 147,588,218 字节——和旧结构单 blob 的 147MB 巧合地几乎一样，但构成完全不同：旧的是"一个层装全站，每次发文都重付"；新的是"一次建仓，此后每次发文只付增量"。增量是多少，马上见分晓。

先说三个压账时抓到的细节，都是对出来的，不是猜的：

**png 压不动的伏笔兑现了。** lab 层 67.6MB 压到 66.6MB，几乎没缩。

**site 层压得动。** site 层未压缩 43.5MB（docker history 口径），blob 实收 26,533,788B——html/css/js 文本为主，压缩率 1.64 倍。这层以后就是每次发文的常客：文章正文都在里面。

**wechat 层压得离谱。** 4.71MB 未压缩，blob 实收 144,007B——只剩 3%。我一开始不敢认这个数（gzip 对 png 一般只能再压 1-3%，这是把 4.71MB 压掉 97%）。用 tar 实测了一把：`tar czf` 打包 wechat-public 目录，4,710,400B 压到 139,748B——实锤。原因查到了：这层只有一张图，公众号的"扫码搜索联合传播样式"二维码 png，4.7MB——这张图本身就是**无压缩 deflate 存储的 png**（png 标准允许 level 0 存储块，某些生成器就这么导出），gzip 二次压缩直接 33 倍。一张图的压缩空间大到这个程度，图片治理那笔账又厚了一页。

## 12-17 发文 push：分晓当天就到了

"blob 复用"当时还是机制推断，预注册的判据写死在这篇文章里：push 日志里 6 个 images digest 只有 HEAD 没有 PUT，唯一的大 PUT 在 26M 量级（新 site 层），images 层 digest 逐字一致。

结果**写文章的 commit 本身就把答案送上门了**——这篇就是 12-17 14:21 push 的那次发文。当天 14:38 在 registry 日志里对账：

- 16 层 manifest 里，**14 层 digest 和 12-15 上架的值逐字相同**——底座 8 层、conf 层、images 六层，全部 HEAD 命中，零字节传输；
- 真正上传的只有 2 个 blob：新 site 层 `0bf5de794441`，26,534,162B；新 config `0c10f90a7ed1`，14,311B；
- 判决：**26,548,473B 对 147,335,579B，每次发文增量降 5.6 倍**。

更漂亮的是 site 层那 374 字节的差：26,534,162 对 26,533,788——新文章的 html 就是这么点字节。images 六层纹丝没动，层结构的隔离效果精确到了单篇文章的粒度。

预注册里还埋过一个隐患：层 tar 的文件头带着 mtime，workflow 每次构建都是 fresh clone——如果 buildkit 把源文件 mtime 原样封进 tar，每次 clone 打出来的 images 层字节都会不同，digest 跟着变，复用照样被击穿。实测结案：**images 六层 digest 跨两次构建逐字一致**，mtime 没有击穿复用。连同另一个怪现象一起销案——实验里六层全 CACHED 和正式构建首建不 CACHED，本来就是缓存温度的正常表现，不是同一个案子的两个症状。

还有一个自我纠错照实记：12-15 当天判读时我把 45,318,290B 标成了"新 site 内容层"，还留下一个"43.5MB 未压缩对 45.3MB 压缩反而大 4%"的存疑。写这篇文章前的 manifest 对账把身份全翻了：45,318,290B 是 kubernetes images 层（47MB 未压缩，png 为主压不动），site 层是那个 26.5MB 的 blob——存疑销案，根本不是同一层的两个口径。教训写在这里当反面教材：**blob 身份必须对 manifest 的 layers[].size + digest，大小接近不是证据**。

## 还没解的账

- **lab 大图治理**：65M 里最大的十张全是 2M 以上的 png，故障演练系列单张 4.8M。这层连那张 4.7MB 的微信二维码 png 都是无压缩 deflate 存储（wechat 层实测），压缩、转 webp、按需加载，空间比想象的大——内容战场另篇算。
- **Harbor retention**：sha tag 无限堆积，拟保留最近 5-10 个。动手前先算 blob 去重后的真实占用——列表页那个 167MiB 是压缩全量，实际磁盘增量比看着的小得多。
- **仓库卫生**：mkdocs 构建日志里躺着三个 Mac 同步盘冲突副本文件（`kubectl-drain - hfeideMacBook-Air.local 的冲突副本 1 - 2026-09-24 03-03-36.md` 这种），顺手清。

147,335,579 → 26,548,473，中间是一次翻车、一个 mv，和一次写完文章当天自己送上门的验证。

## 推荐阅读

- [影子站镜像锁定：docs 没改一个字，digest 却换了两次](image-locking.md)：本文优化前的前置问题，理解 nginx 底座 digest pin、requirements.txt 锁定与 manifest、config、image ID 的区别。
- [K8s 镜像上架前的安检门：Trivy 扫描进流水线，第一个拦下的是自家镜像](trivy-gate.md)：镜像瘦身重构 Dockerfile 后仍保留的 CRITICAL/HIGH 门禁，阅读本文与镜像准入的完整关系。
- [滚动发布第一课：进度条说只传了 14.7KB，Harbor 磁盘躺着 147MB](rolling-update-first-lesson.md)：本文多次引用的 Harbor 传输、镜像压缩与磁盘占用口径，理解镜像全量大小与增量传输的差异。
- [影子站进 GitOps：漂移 20 分钟不自愈，开关一开 1 秒拉回](gitops-drift-20min.md)：镜像分层瘦身后，ArgoCD 如何根据 git 声明发现和拉平影子站部署漂移。
- [把构建厂搬进机房：self-hosted runner 落地记，两个半小时的搬运税归零](self-hosted-runner.md)：本文实验所在的内网构建链，了解 Gitea mirror、runner、Harbor 与影子站的协作关系。
- [应用交付总览](index.md)：查看镜像构建、锁定、扫描、分层瘦身与 GitOps 发布的完整系列脉络。

---
title: Linux - 1HairLabs
description: Linux 系统知识库：系统化文章覆盖系统基础、进程与 systemd、网络、存储与 LVM、安全加固、性能优化与 Shell 自动化，结合实际运维经验帮助你从「会使用」走向「理解」。
keywords:
  - Linux
  - Linux 运维
  - systemd
  - iptables
  - LVM
  - SSH 安全
  - 性能优化
  - Shell
---

# Linux · 现代基础设施的底座

Linux 不只是一个操作系统，它是现代基础设施的底座。

无论是 Kubernetes、Docker、数据库、中间件、虚拟化平台还是云计算环境，底层几乎都运行在 Linux 之上。理解 Linux，才能真正理解现代基础设施。

本专题记录工作与实验中涉及的 Linux 知识、运维经验以及故障实践，帮助你从「会使用 Linux」逐步走向「理解 Linux」。

---

## 为什么学习 Linux？

今天的大部分基础设施都建立在 Linux 之上：

- Kubernetes 节点运行 Linux
- Docker 基于 Linux 内核能力实现
- 云服务器绝大多数采用 Linux
- 数据库、中间件广泛部署于 Linux
- Prometheus、Grafana 等监控系统运行于 Linux
- OpenStack、Ceph 等基础设施依赖 Linux

如果说：

```text
Kubernetes 是云原生的大脑，
那么 Linux 就是整个基础设施的地基。
```

---
## 内容索引

### 系统基础（15 篇）

Linux 日常运维的核心技能。完整目录见 [Linux 基础主页](base-system/index.md)。

| 文章 | 说明 |
|---|---|
| [Linux 目录结构说明](base-system/linux-directory-structure.md) | FHS 标准、各目录用途与设计逻辑 |
| [Linux 常用命令](base-system/common-commands.md) | 日常运维高频命令速查 |
| [Linux 完整命令参考](base-system/all-commands.md) | 按文件、文本、进程、网络、磁盘、权限、系统信息分类 |
| [进程管理](base-system/process-management.md) | 进程生命周期、信号、nice、cgroup、僵尸进程 |
| [systemd 服务管理](base-system/systemd-explained.md) | Unit、systemctl、journal、Timer、Target 与故障排查 |
| [定时任务](base-system/scheduled-tasks.md) | Cron、Anacron 补执行与 Systemd Timer |
| [软件包管理](base-system/package-management.md) | apt / yum / dnf / dpkg / rpm 与仓库配置 |
| [系统监控](base-system/system-monitoring.md) | top / htop / iostat / vmstat 与指标解读 |
| [系统日志管理](base-system/log-management.md) | journald / rsyslog / 日志轮转 |
| [NTP 时间同步原理](base-system/ntp-explained.md) | 时钟层级、四时间戳、偏移与 Chrony |
| [启动流程](base-system/boot-process.md) | BIOS/UEFI、GRUB2、initramfs、systemd target |
| [内核模块管理](base-system/kernel-modules.md) | lsmod / modprobe、sysctl、DKMS 与驱动排查 |
| [备份与恢复](base-system/backup-strategies.md) | rsync、tar、dd、LVM 快照与裸机恢复 |
| [容器底层原理](base-system/container-internals.md) | Namespace 六种隔离 + Cgroup v2 动手实验 |
| [系统故障排除](base-system/troubleshooting.md) | 常见系统故障的定位方法 |

### 网络（5 篇）

很多 Kubernetes 问题本质是网络问题，而网络问题的根因往往在 Linux 层。入口见 [网络概览](network/index.md)。

| 文章 | 说明 |
|---|---|
| [网络基础概览](network/index.md) | TCP/IP 协议栈、接口、路由、DNS 与排障框架 |
| [Linux 网络管理](network/network.md) | IP 配置、接口管理、路由与网络排障命令 |
| [隧道与覆盖网络](network/vxlan-and-tunnel.md) | VXLAN、GRE、WireGuard 与网络命名空间 |
| [iptables / nftables 深度实战](network/iptables-nftables-deep.md) | 五链四表、NAT、连接追踪与 K8s Service 实现 |
| [conntrack 命令详解](network/conntrack-command-guide.md) | 连接追踪表、ORIGINAL/REPLY、NAT 与容量调优 |

### 存储（6 篇）

从一块新硬盘到 LVM、文件系统与 NFS。入口见 [存储概览](storage/index.md)。

| 文章 | 说明 |
|---|---|
| [存储基础概览](storage/index.md) | 存储五层体系、分区表、文件系统与 LVM 概念 |
| [存储管理](storage/storage.md) | 磁盘、分区、文件系统与挂载 |
| [磁盘挂载与 LVM 配置](storage/disk-mount-lvm.md) | 新盘 → 分区 → 格式化 → 挂载 → LVM 在线扩容 |
| [文件系统原理](storage/filesystem-internals.md) | inode、ext4 / XFS、日志机制、COW 与快照 |
| [LVM 进阶实战](storage/lvm-practice.md) | 快照、缩容、换盘、条带化与灾难恢复 |
| [NFS 服务安装（Debian 13）](storage/nfs-server-debian13.md) | exports、NFSv3/v4、防火墙、autofs 与 K8s 前置准备 |

### 安全（9 篇）

安全不是独立于运维之外的工作，很多安全问题本质上是系统管理问题。入口见 [安全基础](security/index.md)。

| 文章 | 说明 |
|---|---|
| [安全基础](security/index.md) | 账户、权限、防火墙、SELinux 与纵深防御 |
| [用户和权限管理](security/user-and-permission.md) | 用户 / 组 / ACL / 文件权限 |
| [sudo 权限管理](security/sudo-best-practices.md) | sudoers 语法、命令别名与最小权限 |
| [SSH 安全加固](security/ssh-hardening.md) | 密钥认证、禁密码登录、端口与访问限制 |
| [Fail2Ban 防暴力破解](security/fail2ban.md) | SSH / HTTP / MySQL 防护与自定义 Jail |
| [LUKS 磁盘加密](security/luks-encryption.md) | LUKS2、keyfile / TPM / Clevis、扩容与恢复 |
| [SELinux 实践](security/selinux-practice.md) | 模式、上下文、布尔值、audit2allow 与容器适配 |
| [auditd 审计系统](security/auditd.md) | 审计规则、ausearch / aureport 与合规报告 |
| [数据删除与安全擦除](security/data-deletion-and-secure-erasure.md) | inode、MFT、SSD TRIM 与安全销毁 |

### 性能优化（4 篇）

先监控、后优化。入口见 [性能优化概览](performance/index.md)。

| 文章 | 说明 |
|---|---|
| [性能优化概览](performance/index.md) | USE / TSA 方法论、四大资源维度与工具速查 |
| [系统性能优化](performance/performance-optimization.md) | CPU / 内存 / IO / 网络调优实践 |
| [CPU 深度解析](performance/cpu-deep-dive.md) | Load Average、上下文切换、steal time |
| [内存深度解析](performance/memory-deep-dive.md) | Buffer / Cache、Swap、OOM Killer 与内存泄漏 |

### Shell 与自动化（4 篇）

| 文章 | 说明 |
|---|---|
| [Shell 基础入门](shell/index.md) | Bash / Zsh、变量、重定向、管道与脚本编程 |
| [文本处理三剑客](shell/text-processing.md) | grep / sed / awk 与日志分析实战 |
| [jq 命令详解](shell/jq-command-guide.md) | JSON 过滤器、管道、函数与运维脚本 |
| [yq 命令详解](shell/yq-command-guide.md) | YAML / JSON 处理与 Kubernetes 配置自动化 |

> 推荐先读 [Linux 推荐阅读](recommended-reading.md)，再按 [Linux 学习路线](roadmap.md) 推进。

---

## 学习顺序

```mermaid
flowchart TD
    A[系统基础<br>命令 · 目录 · 包管理] --> B[用户与权限<br>用户/组 · ACL · sudo]
    B --> C[网络<br>TCP/IP · DNS · 路由]
    C --> D[存储<br>inode · ext4 · LVM]
    D --> E[安全<br>SSH加固 · 密钥 · 审计]
    E --> F[性能分析<br>CPU · 内存 · IO]
    F --> G[故障排查<br>OOM · 磁盘 · 网络]
    G --> H[自动化<br>Shell · crontab]
    H --> I[Kubernetes]

    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#d1fae5,stroke:#059669
    style C fill:#fef3c7,stroke:#d97706
    style D fill:#fce7f3,stroke:#db2777
    style E fill:#fee2e2,stroke:#dc2626
    style F fill:#e0e7ff,stroke:#4f46e5
    style G fill:#fef3c7,stroke:#d97706
    style H fill:#d1fae5,stroke:#059669
    style I fill:#f3f4f6,stroke:#64748b
```

详细的分阶段学习路线 → [Linux 学习路线](roadmap.md)

---

## 后续计划

已经写过的不再重复，剩余方向：

| 方向 | 规划内容 |
|---|---|
| 网络 | eBPF、tc 流量控制、网络性能调优 |
| 性能 | perf / eBPF profiling、内存与 IO 压测方法 |
| 自动化 | Ansible、批量运维与配置管理 |
| 内核 | cgroup v2 资源治理、namespace 隔离的生产边界 |
| 安全 | 合规基线、入侵检测与应急响应流程 |

---

> 学习 Linux，不是为了记住多少命令，而是为了理解现代基础设施是如何运转的。
>
> —— 1HairLabs

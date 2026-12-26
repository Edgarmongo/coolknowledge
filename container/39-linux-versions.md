# 39 · Linux 生态版本清单与重点学习版本

> 定位：把 Linux 生态的「发行版（Distribution）+ 内核（Kernel）」版本线梳理清楚，并标注出**要重点学习的版本**。与 10 号（OS 研究版图）衔接——本文是它的「版本地图」细化。
> 面向：6 年 Java 后端。你大概率部署在 Linux 上（服务器/容器/云），所以**重点不是「会用桌面」，而是「服务器场景的发行版 + 生产内核」**。

## 1. 先建坐标系：Linux 生态的两个维度

Linux 不是一个系统，而是「**内核 + 发行版**」的组合：

| 维度 | 是什么 | 例子 |
|---|---|---|
| **内核（Kernel）** | 操作系统核心，统一由 Linus 主导 | 6.x 系列（当前主线）、5.x LTS |
| **发行版（Distro）** | 内核 + 包管理 + 工具 + 桌面/服务套件 | CentOS、Ubuntu、Debian、Alpine 等 |

**学习 Linux，本质是学「某一发行版 + 通用内核知识」**。内核知识（进程/内存/IO/网络）跨发行版通用（见 10 号），发行版差异主要在包管理和生态。

## 2. 发行版两大阵营（先分清血统）

所有主流发行版，往上追都能归到**两大血统**：

```
Debian 系（apt / .deb）              Red Hat 系（dnf / .rpm）
├─ Debian（祖宗，稳定保守）           ├─ RHEL（红帽企业版，商业）
├─ Ubuntu（服务器最流行）             ├─ CentOS Stream（滚动预览版）
│   ├─ Ubuntu Server                 ├─ Rocky Linux（CentOS 8 精神续作）
│   └─ Ubuntu Desktop                ├─ AlmaLinux（CentOS 精神续作）
├─ Kali（安全渗透，专用）             ├─ Fedora（红帽上游试验场）
├─ Deepin（国产桌面）                 └─ openEuler（华为，国产服务器）
└─ ...
                                     其他独立：
                                     ├─ Alpine（超轻量，容器最爱）
                                     ├─ openSUSE（欧洲，SUSE 系）
                                     ├─ Arch（滚动，极客向）
                                     └─ Gentoo（源码编译，极客向）
```

**一句话**：服务器场景，国内默认在 **Red Hat 系（CentOS 变体）+ Debian 系（Ubuntu）** 之间选；容器场景默认 **Alpine**。

## 3. 服务器发行版清单（重点，Java 后端必看）

| 发行版 | 血统 | 定位 | 状态（2026） | 重点学习？ |
|---|---|---|---|---|
| **Ubuntu Server** | Debian | 服务器/云最流行 | LTS 活跃 | ⭐⭐⭐ 首选 |
| **RHEL** | Red Hat | 企业级，商业订阅 | 活跃（RHEL 9/10） | ⭐⭐ 大厂/合规场景 |
| **Rocky Linux** | Red Hat | CentOS 8 停更后的社区续作 | 活跃 | ⭐⭐ CentOS 用户迁移首选 |
| **AlmaLinux** | Red Hat | CentOS 另一续作 | 活跃 | ⭐ 备选 |
| **CentOS Stream** | Red Hat | 红帽滚动预览版 | 滚动（≠稳定版） | ⚠️ 别当生产稳定版 |
| **CentOS 7** | Red Hat | 曾经的服务器霸主 | **已 EOL（2024-06 停更）** | ❌ 尽快迁移 |
| **openEuler** | Red Hat(衍生) | 华为，国产服务器 | 活跃，信创主流 | ⭐⭐ 国产化场景必学 |
| **Debian** | Debian | 稳定保守，Ubuntu 之父 | 活跃（Debian 12/13） | ⭐⭐ 追求稳定/极简 |
| **Alpine** | 独立(musl) | 超轻量，容器镜像首选 | 活跃 | ⭐⭐⭐ 容器场景必学 |
| **Kylin/UOS（统信）** | 多源 | 国产信创桌面/服务器 | 活跃 | ⭐ 信创政务场景 |

### 重点学习版本标注（给你的结论）

**⭐ 服务器主线（必学 2 个）**：
1. **Ubuntu Server LTS**（当前 24.04 LTS）—— 云/服务器默认，文档最全、生态最好，**你 Java 后端的第一选择**
2. **Rocky Linux / AlmaLinux**（当前 9.x）—— 承接原 CentOS 用户，国内大量存量服务器是 CentOS 迁移过来的，**面试/存量维护避不开**

**⭐ 容器主线（必学 1 个）**：
3. **Alpine**（当前 3.x）—— 超轻量（~5MB）、musl libc，几乎所有 Docker 镜像的 base，**做容器/K8s 必学**

**⭐ 国产化（视情况）**：
4. **openEuler** —— 信创/国产替代场景，华为生态，政务金融越来越多

**⚠️ 别踩坑**：CentOS 7/8 已停更，CentOS Stream 是滚动版别当稳定版用；新项目不要再起 CentOS。

## 4. 内核版本线（重点：LTS vs 主线）

Linux 内核版本号已简化（2011 起）：`主版本.次版本`，**没有奇偶区分稳定/开发版**了。

| 类型 | 说明 | 例子（2026 快照） |
|---|---|---|
| **主线（Mainline）** | 最新开发版，滚动向前 | 6.12 / 6.13 ... |
| **稳定（Stable）** | 主线 bugfix 后发布 | 6.x.y（小版本） |
| **LTS（长期支持）** | 维护 2~6 年，生产首选 | 6.6 LTS、6.12 LTS、5.15 LTS |

**重点学习版本**：**当前最新的 LTS 内核**（如 6.12 LTS / 6.6 LTS）。理由：
- 生产环境几乎都跑 LTS，你线上看到的就是它
- 学内核不用追最新，LTS 的文档/资料最全、最稳定

**关键认知**：你通常**不需要自己编译内核**。发行版自带内核 + `yum/dnf/apt` 升级即可。学内核的「版本」是次要的，学内核的「机制」（进程/内存/IO/网络，见 10 号）才是重点。

## 5. 版本号与升级策略（实战）

### 5.1 怎么查版本
```bash
uname -r                 # 内核版本，如 6.8.0-45-generic
cat /etc/os-release      # 发行版版本，如 Ubuntu 24.04 LTS
cat /etc/redhat-release  # Red Hat 系版本（如果有）
```

### 5.2 升级策略
- **服务器**：用 LTS，**别追新**，稳定 > 新特性；升级走发行版自带的 `do-release-upgrade`（Ubuntu）或 `leapp`（RHEL 系）
- **容器 base 镜像**：固定到具体小版本（如 `alpine:3.20`），别用 `latest`（会漂移）
- **内核升级**：一般跟发行版走；有安全 CVE 时及时打补丁

## 6. 与容器/云的关系（Java 后端落地）

| 场景 | 推荐发行版 | 说明 |
|---|---|---|
| 云服务器（ECS/CVM） | Ubuntu LTS / Rocky | 云镜像默认支持好 |
| Docker 容器 base | **Alpine** | 镜像最小、攻击面小 |
| K8s 节点 | Ubuntu / Rocky / openEuler | 跟发行版生态走 |
| 信创/政务 | openEuler / 统信 UOS | 国产替代要求 |
| 嵌入式/IoT | Alpine / 精简内核 | 资源受限 |

**Java 特别提示**：你的 JDK 要选**对应发行版 + 架构（x86_64 / aarch64）**的包；Alpine 用 musl libc，**JDK 在 Alpine 上要用 musl 版本或 `glibc` 兼容层**（这是 Java + Alpine 的经典坑，见 18 号容器笔记）。

## 7. 学习路线建议（结合 10 号）

```
阶段一（先用起来）：
  Ubuntu Server LTS 装一台，学会 ssh / 包管理 / systemd / 常用命令

阶段二（内功，跨发行版通用，见10号）：
  进程/线程、内存、文件系统、IO、网络、权限 —— 这些不依赖发行版

阶段三（场景化）：
  容器 → 学 Alpine + Docker
  服务器 → 学 Ubuntu LTS 或 Rocky（承接 CentOS 存量）
  国产化 → 学 openEuler

阶段四（深入内核，可选）：
  LTS 内核源码 + 一本内核书（如《深入理解 Linux 内核》）
```

**重点学习版本总结**（背下来）：
> **服务器学 Ubuntu Server LTS + Rocky/AlmaLinux；容器学 Alpine；国产化学 openEuler；内核学当前 LTS。CentOS 7/8 已死、CentOS Stream 别当稳定版。**

## 8. 七个自检问题

1. 你的线上服务器用什么发行版？是 LTS 吗？还在用已停更的 CentOS 7 吗？
2. 你的 Docker 镜像 base 是 Alpine 还是 Ubuntu？为什么？
3. Java 程序跑在 Alpine 上，用的是 musl 版 JDK 吗？（经典坑）
4. 内核版本是多少？是 LTS 吗？有没有因 CVE 该升级而没升？
5. 服务器和容器分别用什么包管理（apt / dnf / apk）？
6. 国产化场景（信创）需要 openEuler 或统信 UOS 吗？
7. 你「学 Linux」是想会用服务器，还是想深入内核？两条路的学习重点完全不同。

## 9. 一句话总结

> **Linux 生态 = 内核 + 发行版，发行版分 Debian 系（apt）和 Red Hat 系（dnf）两大血统。重点学习：服务器用 Ubuntu Server LTS（云首选）或 Rocky/AlmaLinux（承接 CentOS 存量），容器用 Alpine（镜像最小），国产化用 openEuler，内核学当前 LTS。CentOS 7/8 已停更、CentOS Stream 别当稳定版——选 LTS、别追新，稳定大于新特性。**

## 相关笔记

- [10-os-research-map.md](../os/10-os-research-map.md)：操作系统研究版图（内核机制、子系统）
- [18-jdk25-container-runtime-baseline.md](../java/18-jdk25-container-runtime-baseline.md)：JDK 25 容器基线（Java + Alpine 的坑）
- [11-kubernetes-ecosystem-stack.md](11-kubernetes-ecosystem-stack.md)：K8s 节点操作系统
- [12-network-research-map.md](../network/12-network-research-map.md)：网络研究版图

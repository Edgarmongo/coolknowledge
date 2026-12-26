# 40 · 服务器发行版选型 + 初始化实操清单

> 定位：39 号「版本清单」的落地续篇——选完发行版之后，**装好一台服务器要做哪些初始化、安全加固、基础配置，以及 Java 程序在 Ubuntu vs Alpine 上的部署差异**。可照着抄的一线操作手册。
> 面向：6 年 Java 后端。目标是「一台干净的服务器，能在 30 分钟内上线跑 Java 应用」。

## 1. 选型速查（承接 39 号）

| 场景 | 发行版 | 一句话 |
|---|---|---|
| 云服务器 / 通用后端 | **Ubuntu Server 24.04 LTS** | 首选，生态最全 |
| 承接 CentOS 存量 / 国企风格 | **Rocky Linux 9 / AlmaLinux 9** | CentOS 精神续作 |
| 容器 base 镜像 | **Alpine 3.20+** | 最小、攻击面小 |
| 信创 / 政务 | **openEuler** | 国产化要求 |

**本节后面默认以 Ubuntu LTS 为主，Rocky/AlmaLinux 的差异用注释标注。**

## 2. 装好后必做的初始化清单（照着打）

### 2.1 创建普通用户 + sudo（别直接用 root）

```bash
# 用 root 登录后
adduser deploy                      # 建部署用户
usermod -aG sudo deploy             # 加 sudo 权限（Ubuntu）
# Rocky/AlmaLinux: usermod -aG wheel deploy

# 之后所有操作都用 deploy + sudo，禁用 root 直接登录（见 2.3）
```

### 2.2 SSH 安全加固（最高优先级，服务器被打 99% 从 SSH 开始）

```bash
sudo vim /etc/ssh/sshd_config
# 改这几项：
PermitRootLogin no                  # 禁止 root 直接 SSH
PasswordAuthentication no           # 禁用密码登录，只用密钥
PubkeyAuthentication yes
Port 22                             # 可改成非默认端口（降低扫描噪音）

sudo systemctl restart sshd         # 重启生效
```

**先配好密钥再关密码登录**，否则自己会被锁在外面：
```bash
# 本机生成密钥（如果没有）
ssh-keygen -t ed25519
# 把公钥拷到服务器
ssh-copy-id deploy@your-server
```

### 2.3 防火墙（UFW / firewalld）

```bash
# Ubuntu
sudo ufw allow 22/tcp               # SSH（改了端口就放行新端口）
sudo ufw allow 80,443/tcp           # Web
sudo ufw allow <你的应用端口>/tcp
sudo ufw enable
sudo ufw status

# Rocky/AlmaLinux（firewalld）
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --add-service=http --add-service=https --permanent
sudo firewall-cmd --reload
```

**原则**：**默认拒绝，按需放行**，只开真正需要的端口。

### 2.4 更新系统 + 自动安全更新

```bash
# Ubuntu
sudo apt update && sudo apt upgrade -y
sudo apt install unattended-upgrades     # 自动打安全补丁
sudo dpkg-reconfigure unattended-upgrades

# Rocky/AlmaLinux
sudo dnf update -y
sudo dnf install dnf-automatic
```

### 2.5 时区、NTP、主机名

```bash
sudo timedatectl set-timezone Asia/Shanghai
sudo timedatectl set-ntp true            # 时间同步（日志/分布式/证书都依赖准确时间）
sudo hostnamectl set-hostname app-01
```

### 2.6 关闭/精简不需要的服务

```bash
# 查看开机自启，关掉不用的
systemctl list-unit-files --state=enabled
```

## 3. Java 应用部署环境搭建

### 3.1 装 JDK

```bash
# Ubuntu（用 apt 装 OpenJDK）
sudo apt install openjdk-21-jdk-headless     # 无桌面环境用 headless
# 或装 Temurin/Adoptium 官方源（推荐，版本更及时）

# Rocky/AlmaLinux
sudo dnf install java-21-openjdk-headless
```

**JDK 版本选择**：生产默认 LTS（21 或 17），结合 18 号容笔记的容器参数基线。

### 3.2 装 Maven/Gradle（构建机才需要，别装到生产）

```bash
# 生产服务器只装 JRE/JDK 跑 jar，别装构建工具
```

### 3.3 用 systemd 托管 Java 应用（推荐，别用 nohup）

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Java App
After=network.target

[Service]
User=deploy
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/java -Xms512m -Xmx2g -jar /opt/myapp/app.jar
Restart=always                # 崩溃自动重启
RestartSec=5
# 容器环境建议用 MaxRAMPercentage 而不是 -Xmx（见18号）

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
journalctl -u myapp -f        # 看日志
```

**要点**：用 systemd 而不是 `nohup ... &`——自动重启、开机自启、日志统一（journalctl）。

### 3.4 应用日志管理

```bash
# 应用日志要么直接打到 stdout（交给 journald/容器），要么用 logrotate 轮转
# /etc/logrotate.d/myapp 示例
/opt/myapp/logs/*.log {
    daily
    rotate 14            # 保留14天
    compress
    copytruncate
}
```

## 4. 安全加固清单（总结成一张表）

| 项 | 动作 | 优先级 |
|---|---|---|
| SSH | 禁 root、禁密码、只用密钥 | 🔴 最高 |
| 防火墙 | 默认拒绝，按需放行 | 🔴 最高 |
| 系统更新 | 开启自动安全更新 | 🔴 最高 |
| 用户权限 | 最小权限，sudo 而非 root | 🟡 高 |
| 密码策略 | 复杂密码、定期更换 | 🟡 高 |
| 审计日志 | 关键操作留痕 | 🟡 高 |
| 敏感数据 | 磁盘加密、传输 TLS | 🟠 中 |
| 入侵检测 | fail2ban（防暴力破解） | 🟠 中 |

```bash
# 防暴力破解：fail2ban
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
```

## 5. Java 程序在 Ubuntu vs Alpine 的部署差异（重点）

这是 Java 后端最容易踩的坑，单独讲清：

| 维度 | Ubuntu（glibc） | Alpine（musl libc） |
|---|---|---|
| libc | glibc（主流） | **musl**（更小更快，但不完全兼容） |
| 镜像大小 | ~77MB（slim） | ~5MB |
| JDK | 标准 OpenJDK/Temurin 直接装 | 需 **musl 版 JDK**，或装 glibc 兼容层 |
| 常见坑 | 少 | 老版本 JDK 在 musl 下 `UnsupportedOperationException`（如某些 NIO/`ProcessHandle` 场景） |
| 适用 | 通用服务器、复杂依赖 | 容器 base、追求极致小镜像 |

### Alpine 上跑 Java 的正确姿势

```dockerfile
# 方案 A：直接用官方 temurin 的 alpine 变体（最省心）
FROM eclipse-temurin:21-jre-alpine

# 方案 B：Alpine base + 装 glibc（老 JDK 或特殊依赖时）
# 不推荐，能避开就避开

# 方案 C：追求极致小，用 jlink 裁剪（见18号）+ Alpine
```

**结论（一句话）**：
- **服务器直接部署** → Ubuntu/Rocky（glibc，省心，JDK 直接装）
- **容器 base** → 用 `eclipse-temurin:XX-jre-alpine`（官方 musl 版），别自己 Alpine + 标准 JDK 硬配
- **老 JDK / 复杂原生依赖（如 JNI、某些加密库）** → 老实用 Ubuntu/Debian base，别为省几十 MB 引入 musl 兼容问题

## 6. 上线前自检清单（Checklist）

```
□ 禁止 root SSH 登录，改用密钥 + 普通用户 sudo
□ 防火墙默认拒绝，只开必要端口
□ 系统 + 安全补丁已更新，开启自动更新
□ 时区 = Asia/Shanghai，NTP 开启
□ JDK 用 LTS，容器用 MaxRAMPercentage（18号）
□ 应用用 systemd 托管（Restart=always），不是 nohup
□ 日志有轮转（logrotate），不无限增长
□ 装了 fail2ban 防暴力破解
□ 敏感配置（DB密码/密钥）不在代码里，走环境变量/配置中心(31号)
□ 端口没有对外暴露不必要的服务（netstat -tlnp 检查）
```

## 7. 一句话总结

> **服务器初始化 = 三件最高优先级的事（SSH 禁密码、防火墙默认拒绝、自动更新）+ 用 systemd 托管应用 + 日志轮转。Java 部署记住：服务器用 Ubuntu/Rocky（glibc 省心），容器用 eclipse-temurin 的 alpine 变体（musl 版），别硬把标准 JDK 塞进 Alpine。**

## 相关笔记

- [39-linux-versions.md](39-linux-versions.md)：发行版清单与重点版本（本文的选型前提）
- [18-jdk25-container-runtime-baseline.md](../java/18-jdk25-container-runtime-baseline.md)：JDK 容器参数基线（MaxRAMPercentage、jlink）
- [35-security-framework.md](../security/35-security-framework.md)：安全加固（SSH/防火墙/审计的系统视角）
- [31-distributed-config.md](../distributed/31-distributed-config.md)：敏感配置管理
- [11-kubernetes-ecosystem-stack.md](11-kubernetes-ecosystem-stack.md)：K8s 节点与容器

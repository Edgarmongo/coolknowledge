# 17 · Oracle JDK 与 OpenJDK 技术栈梳理

> 依据：openjdk.org/projects/jdk、Oracle Java Downloads、Oracle Java SE Licensing FAQ、JCP JSR 401/402 公开材料（抓取/检索于 2026-12-20）。
>
> 一句话：**它们不是两套技术栈，而是「同一个源头 + 不同发行版 + 不同许可与支持」**。OpenJDK 是项目与源代码（GPLv2 + Classpath Exception）；Oracle JDK 是 Oracle 用 OpenJDK 源码构建的商业发行版（NFTC / OTN / 订阅支持）；市面上还有 Oracle OpenJDK builds 和 Temurin、Corretto、Zulu 等一堆同源发行版。**内核代码、JVM、GC、工具链基本一致，差异在许可证、更新周期、认证、根证书/字体/打包细节与商业支持。**

## 0. 先分清四个概念

| 名字 | 是什么 | 许可 / 费用 | 典型用途 |
|---|---|---|---|
| **OpenJDK 项目** | 开源社区项目 + 参考实现源码（JCP 规范下的 RI） | GPLv2 + Classpath Exception | 一切 JDK 的源头；Java SE 规范实现 |
| **Oracle OpenJDK builds**（jdk.java.net） | Oracle 用 OpenJDK 源码出的「参考构建」，及时跟每个版本 | GPLv2+CPE，免费 | 尝鲜新版本、CI 验证；**无长期更新支持**（下个版本发布后即停更） |
| **Oracle JDK** | Oracle 官方发行版（二进制），带 Oracle 安装器/文档，绑定 NFTC/OTN 许可与订阅支持 | LTS/非 LTS 分段（见 §2），部分免费商用 | 需要 Oracle 官方支持、Oracle 产品（OCI/WebLogic 等）认证、单一供应商兜底 |
| **其他 OpenJDK 发行版** | Eclipse Temurin、Amazon Corretto、Azul Zulu、BellSoft Liberica、Microsoft Build of OpenJDK、Alibaba Dragonwell、腾讯 Kona、华为毕昇、IBM Semeru、SAP SapMachine、Red Hat build 等 | 各自许可（多为免费），各有支持周期 | 绝大多数现代 Java 业务的默认选择 |

**关键认知**（与 15 号笔记相关）：**自 JDK 11 起，Oracle JDK 与 OpenJDK 官方构建的代码差异已经很小**；JDK 8 时代 Oracle JDK 的「商业特性」（JFR、Java Mission Control 等）早已开源/独立（JFR 在 JDK 11 开源，JMC 现为独立开源项目通常单独下载）。现在 Oracle JDK 的「差异化」主要来自**服务与许可**，不是性能。

## 1. 共享的 JDK 技术栈（无论哪个发行版）

| 组成 | 内容 |
|---|---|
| 语言编译器 | `javac`（预览特性开关 `--enable-preview`）、`javadoc`、`jar`、`jshell` |
| 核心类库（模块化 JPMS） | `java.base`、`java.net.http`、`java.sql`、`java.xml`、`java.logging`、`java.management`、`jdk.unsupported` 等 |
| 虚拟机 | **HotSpot**（解释器 + C1/C2 JIT；Graal JIT 为可选/实验）；IBM Semeru 用 OpenJ9，是少数「非 HotSpot」的发行版 |
| 垃圾回收器 | Serial、Parallel、G1（JDK 27 起全环境默认）、**ZGC**（分代）、**Shenandoah**（各发行版/平台可用性略有差异） |
| 性能与启动 | CDS、AOT（Leyden 项目：AOT 类加载/链接）、`-XX` 参数体系 |
| 诊断与观测 | `jcmd`、`jstack`、`jmap`、`jstat`、`jinfo`、`jfr`（Flight Recorder）、JMX、JDI/JPDA、`jhsdb`、heap dump（MAT） |
| 打包与部署 | `jlink`（裁剪运行时镜像）、`jpackage`（原生安装包）、jmod；容器镜像 |
| 互操作与新 API | JNI、**FFM API（Panama，JDK 22 正式）**、Virtual Threads（Loom，JDK 21 正式）、HttpClient（**JDK 26 起支持 HTTP/3，JEP 517**）、Scoped Values（JDK 25 正式） |
| 规范 | Java SE 规范（JSR，如 JSR 401/402 对应 26/27）+ JEP 流程 + **TCK** 兼容认证 |

> 选哪个发行版**不会改变字节码格式、GC 算法、JIT 行为与工具命令**；代码层面几乎零差异。会变的只有许可证、支持响应、根证书库、加密策略、字体/桌面库、打包完整性、默认 GC 配置等细节（且新版逐年收敛）。

## 2. 版本坐标与许可证时间线（2026-12 时点，已核对 Oracle 官方下载页与 FAQ）

### 2.1 版本发布

| 版本 | 类型 | GA | 备注 |
|---|---|---|---|
| JDK 25 | **LTS** | 2025-09-16 | 当前最新 LTS；新项目默认基准 |
| JDK 26 | 非 LTS | 2026-03-17 | 加入 HTTP/3 客户端（JEP 517）、Structured Concurrency 第 6 次预览等 |
| JDK 27 | 非 LTS | 2026-09-15 | 当前最新版本：**G1 成为所有环境默认 GC**（JEP 523）、**Compact Object Headers 默认**（JEP 534）、**TLS 1.3 后量子混合密钥交换**（JEP 527）、Structured Concurrency 第 7 次预览（JEP 533） |
| JDK 28 | 非 LTS | 开发中（2027-03） | — |
| JDK 29 | **下一 LTS** | 计划 2027-09 | 届时 25 的 NFTC 免费期再延一年结束（2028-09） |

节奏：**每年 3 月/9 月各一个特性版本；每 2 年一个 LTS**（11→17→21→25→29）。生产默认选 LTS。

### 2.2 Oracle JDK 的许可证（重点，容易记错）

| Oracle JDK 版本/更新段 | 许可证 | 商业生产使用 |
|---|---|---|
| **JDK 25**（所有更新至 **2028-09**，即 JDK 29 发布后一年） | NFTC | ✅ 免费，含商业生产、可再分发（不收费） |
| JDK 25 在 2028-09 之后的更新 | OTN | ❌ 需 Java SE Subscription 或停止升级 |
| **JDK 21**：≤21.0.12（截至 2026-09） | NFTC | ✅ 免费 |
| **JDK 21**：21.0.13 及之后 | My Oracle Support / OTN | ❌ 需订阅；**截至 2026-12，21 的 NFTC 免费期已过** |
| JDK 17：≤17.0.12（截至 2024-09） | NFTC | ✅ 免费 |
| JDK 17：17.0.13 及之后 | OTN | ❌ 需订阅 |
| JDK 11 / JDK 8（Oracle JDK） | OTN（+ My Oracle Support） | ❌ 需订阅；仅个人/开发/测试/原型免费 |
| 非 LTS（18–20、22–24、26–28） | NFTC，覆盖整个 6 个月生命期 | ✅ 免费（但只支持 6 个月） |
| Oracle OpenJDK builds（jdk.java.net） | GPLv2+CPE | ✅ 免费，但无长期更新 |

**NFTC（Oracle No-Fee Terms and Conditions）要点**（据 Oracle FAQ）：
- 免费用于所有用途，**包括商业与生产**；无 click-through，可自动化下载；
- 可用 `jlink` 生成并分发 runtime image；可再分发，**但不得为软件本身收费**；
- 托管服务给别人用、为服务收费通常视为内部业务使用（允许）；
- Java Management Service 等订阅功能**不含在 NFTC**，需单独订阅。

**OTN（Oracle Technology Network License）**：个人、开发、测试、原型、演示等免费；生产/商业使用需付费订阅（Java SE Subscription，提供 My Oracle Support 更新与支持）。

> 实操结论：**不买 Oracle 订阅，也能用免费且持续更新的 JDK 25（Oracle JDK 或任意开源发行版）**；但一旦想在 2028-09 后继续拿 Oracle JDK 25 的安全更新，或需要 Oracle JDK 17/21 的新补丁，就得订阅，或切到开源发行版。

## 3. Oracle JDK 与其他发行版的真实差异

| 维度 | Oracle JDK | 其他 OpenJDK 发行版（Temurin/Corretto/…） |
|---|---|---|
| 代码来源 | OpenJDK（Oracle 是最大贡献方） | 同一 OpenJDK 源码 + 厂商补丁/backport |
| 许可 | NFTC / OTN，条件按时段 | GPLv2+CPE 为主，普遍免费商业使用 |
| 商业支持 | Oracle 官方支持（需订阅）、季度 CPU 节奏 | 视厂商：有的免费长期支持（Corretto、Temurin、Microsoft），有的付费 |
| 认证/兼容 | Oracle 自家认证平台与产品 | 自称 Java SE 兼容的需过 TCK；具体平台认证查厂商 |
| 独有内容 | Oracle 安装器/文档，Oracle 订阅工具（Java Management Service 等） | 各厂商可能带额外工具、额外架构/Alpine/musl 支持、容器镜像 |
| 容器镜像 | 官方下载 tar/rpm/deb/msi/dmg | eclipse-temurin、amazoncorretto、azul/zulu、bellsoft/liberica、mcr.microsoft.com/openjdk/jdk 等 |
| 性能 | 同源代码同 JIT/GC，基本无可感知差异 | 个别厂商有场景优化（如 Dragonwell、毕昇对 ARM/云场景） |
| 风险点 | 许可合规；NFTC 到期后转 OTN 的时间点要记账 | 选到停更/无维护的野构建；根证书/策略差异 |

## 4. 发行版选型速查

| 发行版 | 维护方 | 适合谁 |
|---|---|---|
| **Eclipse Temurin**（Adoptium） | Eclipse 基金会（社区中立） | **通用默认首选**；CI/容器最常见 |
| **Amazon Corretto** | AWS | AWS 上部署；免费长期支持（含 8/11/17/21/25） |
| **Microsoft Build of OpenJDK** | 微软 | Azure 生态 |
| **Azul Zulu / Platform Prime（商业）** | Azul | 需要超长支持周期、低延迟（C4 GC）或旧版本维护 |
| **BellSoft Liberica** | BellSoft | 需要 Alpine/musl、全版本覆盖、Native Image 打包 |
| **Alibaba Dragonwell** | 阿里 | 阿里云/电商场景优化、国内长期支持 |
| **腾讯 Kona** | 腾讯 | 腾讯云、大数据场景 |
| **华为 毕昇 JDK** | 华为 | 鲲鹏/ARM 服务器、信创环境 |
| **IBM Semeru（OpenJ9）** | IBM | 内存敏感、快启动（非 HotSpot VM） |
| **SAP SapMachine** | SAP | SAP 生态 |
| **Red Hat build of OpenJDK** | Red Hat | RHEL 订阅体系内 |
| **GraalVM（Oracle / CE）** | Oracle / 社区 | Native Image、Graal JIT、低内存快启动 |
| **Oracle JDK** | Oracle | 需 Oracle 官方支持、OCI/Oracle 产品认证、单一供应商兜底 |
| **Oracle OpenJDK builds** | Oracle | 尝鲜新版本、验证生态，不上生产长跑 |

> 发行版清单会变；选型固定看五点：**支持周期是否覆盖你的 LTS、是否过 TCK、目标平台/架构/容器镜像是否有、许可是否允许商用、与中间件/云厂商的兼容声明**。

## 5. 怎么选：2026-12 的默认答案

| 场景 | 建议 |
|---|---|
| 新业务（Spring Boot 4 / Spring 7 世代，基线 Java 17） | **JDK 25 LTS**（配 Java 21 兼容过渡）；不用非 LTS 上生产 |
| 开源默认/自建机房 | Eclipse Temurin 25（或 21） |
| AWS / Azure / 阿里云 | 优先同云：Corretto / Microsoft Build / Dragonwell |
| 已用 Oracle 产品（OCI、WebLogic 等）或买 Java SE 订阅 | Oracle JDK 25（NFTC 到 2028-09）；到期前评估订阅或迁 29 |
| 国产化/信创 + ARM | 毕昇、Kona、Dragonwell（按芯片与 OS 兼容矩阵） |
| 历史系统还在 Oracle JDK 8/11/17/21 | **两条路**：买订阅；或迁移到免费发行版的 LTS（一般免改代码，但要做全量回归与 GC/性能验证） |
| 只想要启动快/内存小 | GraalVM Native Image（注意反射/动态代理配置）或 `jlink` 裁剪的 JRE |
| 容器 | 固定 tag：`eclipse-temurin:25-jre`、`amazoncorretto:25`、`mcr.microsoft.com/openjdk/jdk:25`；**别用 `latest`** |

**Spring 工程对接提醒（与 15 号笔记联动）**：Spring Boot 4 / Framework 7 以 Java 17 为基线，生产建议 21 或 25 LTS；虚拟线程需 21+（Boot 里 `spring.threads.virtual.enabled=true`）；容器内 JVM 已容器感知，用 `-XX:MaxRAMPercentage` 而不是写死 `-Xmx`（见 11 号笔记）。若用 GraalVM Native（Spring AOT），注意 JDK 发行版与 GraalVM 版本配套。

## 6. 常见误区

1. **「OpenJDK = 免费版，Oracle JDK = 付费版」**——错。免费/付费取决于**具体版本与时段**：Oracle JDK 25 在 NFTC 下可免费用于商业生产到 2028-09，非 LTS 更是全程免费；反过来，老 Oracle JDK 8/11/17/21 的新更新要订阅。
2. **「Oracle JDK 性能更好、更稳定」**——同源代码、同 HotSpot、同 GC，常规业务差异可忽略；除非厂商有场景补丁。
3. **「OpenJDK 更新慢/不安全」**——Temurin、Corretto 等都紧跟季度 CPU；不更新才是风险，不是发行版。
4. **「下载了 Oracle JDK 25 就能一直免费升级」**——注意 NFTC 到期点（2028-09），到期后需订阅或切发行版。
5. **「混用发行版会破坏兼容性」**——JVM 字节码与规范统一；注意 `--release`/`-target` 的字节码版本，以及不同版本 JDK 的编译产物兼容区间。**开发/CI/生产用同一大版本**。
6. **「Spring Boot 4 必须 Java 25」**——基线是 17，25 是推荐；具体看框架版本要求与团队 LTS 策略。

## 7. 自检问题

1. OpenJDK、Oracle OpenJDK builds、Oracle JDK、Temurin 四者关系？哪一层是「源码」，哪一层是「发行版」？
2. NFTC 允许哪些行为？为什么 `jlink` 生成的 runtime image 可以随应用分发？
3. Oracle JDK 21 在 2026-12 还免费商用吗？JDK 25 的免费期到什么时候？
4. 同是 JDK 25，Oracle JDK 与 Temurin 在 JIT、GC、字节码、工具上有何差别？差异通常出在哪四类地方？
5. 一个仍在 Oracle JDK 11 的生产系统，合规迁移有哪些路径？迁移前要验证什么？
6. 什么时候值得为 Oracle JDK 付费？什么时候用 Corretto/Temurin 更合理？
7. JDK 26 给 HttpClient 带来了什么（与 12 号网络笔记联系）？JDK 27 的后量子 TLS 变化影响你在 TLS 配置里做什么？
8. 容器里跑 Spring Boot 4，JDK 25 参数与镜像 tag 怎么选？

## 相关笔记

- [15-spring-ecosystem-stack.md](15-spring-ecosystem-stack.md)：Spring Boot 4 / Framework 7 版本坐标与 Java 基线
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：JVM 容器内存、探针、Jib、GraalVM Native
- [12-network-research-map.md](../network/12-network-research-map.md)：HTTP/3、TLS 1.3 与后量子
- [16-python-java-ai-stack-map.md](16-python-java-ai-stack-map.md)：Java/Spring 侧 AI 技术栈

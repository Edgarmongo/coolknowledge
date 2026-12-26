# 35 · 安全框架技术清单

> 定位：应用安全的技术栈全景——认证、授权、加密、漏洞防护、审计。与 08 号笔记（生产级代码四道闸门）呼应：**安全是其中最不可妥协的一道闸门**；也与 15 号笔记（Spring Security）衔接。
> 面向：6 年 Java 背景。核心不是背框架 API，而是建立「按安全诉求选工具」的判断力，以及把安全内化到架构里而非事后打补丁。

## 1. 先建坐标系：安全要解决的六件事

任何安全框架，本质都在回答六个问题，按「入门到进阶」排：

| 诉求 | 要回答的问题 | 对应技术 |
|---|---|---|
| **认证（Authentication）** | 你是谁？ | 密码、OAuth2、OIDC、JWT、MFA |
| **授权（Authorization）** | 你能干什么？ | RBAC、ABAC、ACL、权限框架 |
| **加密（Encryption）** | 数据怎么保密？ | 对称/非对称加密、TLS、哈希、密钥管理 |
| **漏洞防护（Hardening）** | 怎么防被攻击？ | 注入防护、XSS、CSRF、越权、依赖扫描 |
| **审计（Audit）** | 谁在什么时候干了什么？ | 审计日志、链路追踪 |
| **合规（Compliance）** | 满足什么法规/标准？ | 等保、GDPR、PCI-DSS、数据分类 |

**记忆**：认证管「进来」，授权管「能干」，加密管「看不透」，防护管「打不穿」，审计管「查得到」，合规管「合规矩」。

## 2. 认证（Authentication）：确认身份

### 2.1 方案对比

| 方案 | 原理 | 适用 | 关键点 |
|---|---|---|---|
| **Session + Cookie** | 服务端存会话，客户端带 SessionId | 传统 Web、单体 | 服务端有状态，横向扩展要共享 Session |
| **JWT（无状态 Token）** | 服务端签发自包含 Token，客户端携带 | 前后端分离、微服务、API | 无状态好扩展，但无法主动失效、要防泄露 |
| **OAuth 2.0** | 授权第三方访问你的资源 | 第三方登录、授权 | 是「授权」协议，配合 OIDC 才是「认证」 |
| **OIDC（OpenID Connect）** | OAuth2 之上加身份层 | 单点登录 SSO、企业身份 | OAuth2 的事实标准扩展 |
| **SAML 2.0** | 基于 XML 的联邦身份 | 企业 SSO、老系统 | 偏企业、较重 |
| **MFA/2FA** | 多因素（密码 + 短信/OTP/硬件 Key） | 高价值账号 | 防密码泄露，几乎必配 |

### 2.2 关键判断
- **单体/传统 Web** → Session（或 JWT 都行）
- **微服务/前后端分离/API** → JWT（配 OAuth2/OIDC 网关统一签发）
- **第三方登录（微信/GitHub/企业微信）** → OAuth2 + OIDC
- **企业统一身份/SSO** → OIDC 或 SAML，接 Keycloak/企业 IdP
- **密码安全**：永远用 `bcrypt`/`argon2`/`scrypt` 慢哈希 + 盐，**绝不用 MD5/SHA 存密码**

## 3. 授权（Authorization）：控制权限

### 3.1 三种模型

| 模型 | 含义 | 适用 | 代表 |
|---|---|---|---|
| **ACL（访问控制列表）** | 直接列出「谁→哪个资源→什么操作」 | 资源少、关系简单（文件系统） | Linux 权限、AWS IAM 部分 |
| **RBAC（基于角色）** | 用户→角色→权限，角色做中间层 | 企业后台、管理系统（最主流） | Spring Security、Shiro |
| **ABAC（基于属性）** | 按属性规则动态判定（主体/资源/环境/动作） | 复杂动态规则、细粒度、跨系统 | OPA、Casbin、AWS IAM Policy |

### 3.2 选型
- 90% 后台系统 → **RBAC** 够用，别过度设计
- 要「部门经理只能看本部门 + 工作时间才能审批」这种动态规则 → **ABAC**（OPA/Casbin）
- 资源数量级爆炸、要审计友好 → RBAC + 资源级扩展

**RBAC 的三个扩展点**（面试/实战都会考）：用户组、角色继承、数据权限（同角色不同数据范围，如「只能看自己部门的订单」——这往往要 ABAC 化或自定义）。

## 4. 加密与密钥管理

### 4.1 基础密码学清单

| 类型 | 算法 | 用途 | 注意 |
|---|---|---|---|
| 哈希（单向） | SHA-256、SHA-3 | 完整性校验、指纹 | 存密码要用慢哈希(bcrypt/argon2)，不用快哈希 |
| 对称加密 | AES-256-GCM | 数据加密（快） | GCM 自带认证，别用 ECB |
| 非对称加密 | RSA、ECC | 密钥交换、签名 | RSA 用于加密/签名，ECC 更短更快 |
| 签名 | HMAC、RSA/ECDSA 签名 | 防篡改、身份验证 | JWT 签名、消息认证 |
| 密钥交换 | DH、ECDH | 协商共享密钥 | TLS 的核心 |

### 4.2 密钥管理（KMS / Vault）
- **云 KMS**（AWS KMS / 阿里云 KMS）：托管密钥，硬件保护，配 HSM
- **HashiCorp Vault**：自建密钥/秘密管理事实标准，支持动态凭据、加密即服务
- **核心原则**：密钥永不硬编码进代码/配置文件；敏感配置走 Vault/KMS/环境变量注入；定期轮换。

### 4.3 传输与存储加密
- 传输：**全链路 TLS**（HTTPS、gRPC TLS、DB TLS），证书管理（Let's Encrypt/企业 CA）
- 存储：数据库字段级加密、磁盘/卷加密、备份加密
- **敏感字段脱敏/加密**：身份证、手机号、银行卡——展示时脱敏，存储时加密（或至少分离存储）

## 5. 漏洞防护（Hardening）：防御清单

### 5.1 十大常见攻击与防御（OWASP Top 10 是基线）

| 攻击 | 防御 | Java 落地 |
|---|---|---|
| **SQL 注入** | 参数化查询、ORM、输入校验 | PreparedStatement、MyBatis `#{}`（不是 `${}`） |
| **XSS（跨站脚本）** | 输出编码、CSP、转义 | 模板自动转义、CSP 头、输入过滤 |
| **CSRF（跨站请求伪造）** | Token、SameSite Cookie | Spring Security CSRF token |
| **SSRF（服务端请求伪造）** | URL 白名单、禁内网地址、限制协议 | 校验目标 URL，禁 `127.0.0.1`/`169.254`/元数据 |
| **越权（IDOR）** | 服务端鉴权、对象归属校验 | 每个接口校验「资源是否属于当前用户」 |
| **反序列化漏洞** | 白名单类、禁不可信反序列化 | `ObjectInputStream` 白名单、换格式（JSON/Protobuf） |
| **敏感信息泄露** | 不打印密钥/令牌、错误信息脱敏 | 日志脱敏、统一异常处理 |
| **文件上传漏洞** | 类型/大小校验、重命名、隔离存储 | 校验 MIME + 魔数、存对象存储隔离 |
| **暴力破解** | 限流、锁定、验证码、MFA | 登录限流 + 失败锁定 |
| **依赖漏洞** | SCA 扫描、及时升级 | Dependabot、Snyk、OWASP Dependency-Check |

### 5.2 工具链
- **SAST（静态）**：SonarQube、SpotBugs + FindSecBugs、Semgrep
- **DAST（动态）**：OWASP ZAP、Burp Suite
- **SCA（依赖）**：Snyk、Dependabot、Trivy
- **运行时防护**：RASP（如阿里云 RASP）
- **密钥扫描**：gitleaks、trufflehog（防密钥进 Git）

## 6. 审计与合规

- **审计日志**：谁、何时、何地、做了什么、结果如何——存不可篡改日志，保留足够时长
- **合规框架**：
  - 国内：**等保 2.0**（等级保护）、数据安全法、个人信息保护法（PIPL）
  - 国际：GDPR（欧盟）、PCI-DSS（支付）、SOC 2（云服务）、ISO 27001（信息安全管理体系）
- **数据分类分级**：公开/内部/敏感/机密，不同级别不同保护策略（敏感数据加密 + 脱敏 + 最小权限）

## 7. Java / Spring 生态落地（重点）

### 7.1 两大框架
| 框架 | 定位 | 特点 |
|---|---|---|
| **Spring Security** | 事实标准，深度集成 Spring | 功能全、学习曲线陡；Boot 自动装配 |
| **Apache Shiro** | 轻量、独立 | 简单直观、易上手，适合非 Spring/小型项目 |

2026 现状：Spring Security 是 Spring 生态默认（尤其配 OAuth2/OIDC 资源服务器），Shiro 在新项目里用得越来越少，老系统/轻量场景仍可用。

### 7.2 Spring Security 核心组件速记
- **SecurityFilterChain**：过滤器链，认证/授权入口
- **UserDetailsService / UserDetails**：加载用户与权限
- **PasswordEncoder**：`BCryptPasswordEncoder`（存密码必用）
- **JWT 资源服务器**：`oauth2ResourceServer().jwt()` 校验 JWT
- **方法级授权**：`@PreAuthorize("hasRole('ADMIN')")` / `@Secured`

### 7.3 OAuth2 / OIDC 落点
- **授权服务器**：Keycloak（开源首选）、Spring Authorization Server、云厂商 IdP
- **资源服务器**：Spring Security `oauth2ResourceServer`
- **网关统一鉴权**：Spring Cloud Gateway + JWT 校验，微服务内不再各自管认证

```java
// Spring Security 6 典型配置（方法级授权 + JWT 资源服务器）
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)          // API 用 JWT 可关 CSRF
            .authorizeHttpRequests(a -> a
                .requestMatchers("/login", "/public/**").permitAll()
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt());             // JWT 校验
        return http.build();
    }
}
```

## 8. 云原生 / 微服务安全

- **服务间认证**：mTLS（双向 TLS，如 Istio/Service Mesh）、JWT 传递
- **零信任（Zero Trust）**：不信任任何内网默认流量，逐请求鉴权（服务网格/网关落地）
- **API 网关统一**：认证、限流、WAF、审计都在网关收口
- **容器/供应链安全**：镜像扫描（Trivy）、签名、最小权限（non-root、只读文件系统）、SBOM

## 9. AI / Agent 场景的安全（操控 AI 的工程师必看）

这是你转型方向特有的一层，容易忽略：

| 风险 | 防御 |
|---|---|
| **提示注入（Prompt Injection）** | 把工具描述/系统提示与用户输入隔离，工具做参数校验，敏感操作人审 |
| **工具越权/误调** | 工具最小权限、allowlist、写操作「草稿+确认」闸门（08 号笔记） |
| **数据外泄** | 敏感数据进模型前脱敏、模型网关审计、私有化部署 |
| **模型输出不可信** | 输出校验、结构化输出 + schema 校验、输出注入防护 |
| **幻觉导致错误动作** | 关键动作人审（HITL）、幂等 + 回滚 |

**核心原则（呼应 08 号）**：**模型输出一律按不可信输入处理**，和用户输入同等对待——校验、限权、审计一个都不能少。

## 10. 选型决策树（照着走）

```
第一步：要解决什么？
├─ 认身份 → 单体用 Session/JWT；微服务用 JWT+OAuth2/OIDC；第三方登录用 OAuth2
├─ 控权限 → 90% 用 RBAC；动态规则用 ABAC(OPA/Casbin)
├─ 保加密 → 密码用 bcrypt/argon2；数据用 AES-GCM；密钥进 KMS/Vault
├─ 防攻击 → OWASP Top 10 逐条过 + SAST/DAST/SCA 工具链
├─ 查审计 → 不可篡改审计日志 + 链路追踪
└─ 合规矩 → 等保2.0 / PIPL / GDPR / PCI-DSS 按行业选

第二步：用什么框架？
├─ Spring 项目 → Spring Security（+ Keycloak 做授权服务器）
├─ 轻量/非 Spring → Apache Shiro
└─ 统一身份/SSO → Keycloak / 云 IdP

第三步：怎么落地？
└─ 网关统一鉴权 + 服务内最小权限 + 密钥托管 + 审计全链路
```

## 11. 九个自检问题（答不出别上线）

1. 密码是 bcrypt/argon2 慢哈希存储的吗？还是 MD5/SHA？
2. 每个接口都做了服务端鉴权吗？还是只靠前端隐藏按钮？
3. 有没有越权漏洞（IDOR）——改了资源 ID 就能看别人的数据？
4. SQL 都走参数化了吗？有没有 `${}` 拼接？
5. JWT/密钥有没有硬编码？密钥在 KMS/Vault 里吗？会轮换吗？
6. 敏感字段（身份证/手机号/银行卡）加密 + 脱敏了吗？
7. 登录有没有限流、锁定、MFA？
8. 依赖漏洞有没有 SCA 扫描？安全告警多久响应一次？
9. 审计日志能不能回答「谁在什么时候改了什么」？日志可篡改吗？

## 12. 一句话总结

> **安全框架 = 认证（你是谁）+ 授权（你能干嘛）+ 加密（看不透）+ 防护（打不穿）+ 审计（查得到）+ 合规（合规矩）六件事。Java 落点是 Spring Security（+ Keycloak 做身份）；密码必用慢哈希、密钥必进 KMS/Vault、OWASP Top 10 逐条过、敏感字段加密脱敏；而操控 AI 时，模型输出也按不可信输入对待——校验、限权、审计一个都不能少。**

## 相关笔记

- [08-ai-production-code.md](../ai/08-ai-production-code.md)：生产级代码四道闸门（安全是其一）
- [15-spring-ecosystem-stack.md](../java/15-spring-ecosystem-stack.md)：Spring Security 所属生态坐标
- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：AI 操控者转型路线（工具鉴权/审计能力）
- [25-distributed-ratelimit.md](../distributed/25-distributed-ratelimit.md)：登录限流/防暴破
- [31-distributed-config.md](../distributed/31-distributed-config.md)：敏感配置加密

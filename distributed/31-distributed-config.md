# 31. 分布式配置中心

> 一句话：**配置中心解决「多实例/多环境的配置如何集中管理、动态下发、不重启生效」的问题。** 把配置从代码和本地文件里抽出来，集中到一个地方统一管理。

---

## 0. 为什么要配置中心

| 问题 | 本地配置的痛点 | 配置中心解法 |
|---|---|---|
| 分散 | 配置散在各服务的 application.yml | 集中管理 |
| 改配置要重启 | 改个开关要重新部署 | 动态下发，热生效 |
| 多环境不一致 | dev/test/prod 配置容易漂移 | 环境隔离 + 版本管理 |
| 敏感信息 | 密码明文写在文件里 | 加密 + 权限 |
| 无法审计 | 谁改了什么不知道 | 变更记录 + 灰度发布 |

---

## 一、主流方案对比

| 方案 | 类型 | 特点 | 适用 |
|---|---|---|---|
| **Nacos** | 注册 + 配置一体 | 阿里开源，国内事实标准，动态刷新、灰度、多环境 | 国内微服务首选 |
| **Apollo** | 配置中心 | 携程开源，功能最全（权限、灰度、审计、多集群） | 大型企业、多团队 |
| **Spring Cloud Config** | 配置中心 | Spring 官方，配 Git 仓库，简单 | 传统 Spring Cloud |
| **Consul** | 注册 + KV | HashiCorp，KV 存配置 | 已有 Consul 环境 |
| **etcd** | 分布式 KV | 强一致，K8s 的底层 | K8s 生态 |
| **K8s ConfigMap/Secret** | 云原生 | 声明式，随容器挂载 | 已在 K8s（呼应 11） |

---

## 二、Nacos 配置中心要点（国内主流）

### 核心概念

- **Data ID**：配置文件名（如 `order-service.yaml`）。
- **Group**：分组（如 `ORDER_GROUP`）。
- **Namespace**：命名空间，用于环境隔离（dev/test/prod 各一个 namespace）。

```
namespace（环境隔离）
  └─ group（分组）
       └─ dataId（配置文件）
            └─ 配置内容
```

### Spring Boot 接入

```yaml
# bootstrap.yaml
spring:
  application:
    name: order-service
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        namespace: prod          # 环境
        group: ORDER_GROUP
        file-extension: yaml
```

```java
// 动态刷新：加 @RefreshScope，改配置后无需重启
@RestController
@RefreshScope
public class ConfigController {
    @Value("${order.switch.open}")
    private boolean open;
}
```

### 关键特性

- **动态刷新**：改配置后推送到客户端，`@RefreshScope` 的 bean 自动刷新。
- **灰度发布**：先推给部分实例，验证后再全量。
- **配置回滚**：保留历史版本，一键回滚。
- **监听**：配置变更事件通知（`@NacosConfigListener`）。

---

## 三、Apollo（功能最全）

- **亮点**：多环境/多集群/多 namespace 治理、细粒度权限、配置审计、灰度发布、开放 API。
- **架构**：Config Service（配置读）+ Admin Service（管理）+ Portal（UI）+ Meta Server（服务发现）。
- **适用**：大型企业、多团队协作、对配置治理要求高。

---

## 四、选型速查

| 场景 | 首选 |
|---|---|
| 国内微服务、注册中心已用 Nacos | Nacos（一体化） |
| 大型企业、多团队、要细粒度权限审计 | Apollo |
| 传统 Spring Cloud、配 Git | Spring Cloud Config |
| 已在 K8s | K8s ConfigMap/Secret + 外部化 |
| 已有 Consul | Consul KV |

---

## 五、关键坑与原则

1. **配置与代码分离**：配置进配置中心，代码不硬编码（呼应 08 号笔记「配置外置」）。
2. **敏感信息加密**：数据库密码等用加密（Jasypt、KMS），别明文进配置中心（呼应 11 号笔记 External Secrets + Vault）。
3. **namespace 隔离环境**：prod 和 dev 必须不同 namespace，防止串环境。
4. **动态刷新要慎重**：`@RefreshScope` 有开销，且不是所有配置都适合热更（连接池大小等要重启才生效）。
5. **配置变更要审计 + 灰度**：避免一次改坏全部实例。

---

## 六、AI/Agent 落点

- **模型参数配置**：模型名、endpoint、temperature、token 上限等放进配置中心，切换模型不用改代码（呼应 16 号笔记「base_url 可切换」）。
- **Agent 策略开关**：工具开关、护栏阈值、人审开关等动态配置。
- **prompt 管理**：prompt 模板版本化放配置中心（呼应 08/16 号笔记「prompt 资产集中管理」）。

---

## 相关笔记

- [26-distributed-microservices.md](26-distributed-microservices.md)：服务治理层的配置中心
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：ConfigMap/Secret、External Secrets + Vault
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：配置外置原则
- [16-python-java-ai-stack-map.md](../java/16-python-java-ai-stack-map.md)：prompt 集中管理

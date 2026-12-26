# 11 · Kubernetes 生态技术栈全景

> 一句话：**K8s 生态 = 一个内核（声明式 API + 控制器循环 + 四个扩展点 CRI / CNI / CSI / CRD）+ 围绕它的一圈外围工程能力。**
> 学 K8s 不要按项目清单背，按"核心机制 → 四个扩展点 → 外围分层"理解，剩下的都是可替换件。

> 📚 **子笔记**（具体细节的展开版）：
> - [11.1 Docker 在 K8s 生态中的位置](11.1-docker-in-kubernetes.md)：Docker 与 K8s 的真实关系、dockershim 移除时间线、镜像链路分工

## 0. 先懂 K8s 本身的五个机制（地基）

1. **声明式 API**：你提交期望状态（YAML），不由你执行步骤；系统负责把实际状态调谐到期望状态。
2. **控制器 / 调谐循环（reconcile）**：每个控制器 watch 一类对象，diff 期望与实际，然后动手修正。生态里所有 Operator 都是这个模式的产物。
3. **对象模型（必背）**：Pod（最小调度单位）、Deployment / ReplicaSet / StatefulSet / DaemonSet / Job / CronJob、Service、Ingress、ConfigMap / Secret、PV / PVC / StorageClass、Namespace、ServiceAccount / Role / RoleBinding、HPA / PDB。
4. **四个扩展点**：
   - **CRI**（容器运行时接口）→ containerd、CRI-O
   - **CNI**（容器网络接口）→ Cilium、Calico、Flannel
   - **CSI**（容器存储接口）→ Ceph/Rook、Longhorn、云盘
   - **CRD + Operator**（自定义资源与控制器）→ 一切"平台化"能力都从这里长出来
   - 另有 Admission Webhook（策略校验）、Scheduler Framework、Device Plugin（GPU）。
5. **etcd 是控制面的数据库**（存集群状态），不是业务库；业务数据放 09 号笔记里那些库里。

## 1. 分层地图

| 层 | 解决什么 | 代表项目 | 默认建议（小团队） |
|---|---|---|---|
| 运行时与节点 | 真正跑容器、隔离、GPU | containerd、CRI-O、runc、Kata、gVisor、NVIDIA GPU Operator | containerd + runc |
| K8s 核心 | 调度、编排、声明式 API | apiserver、etcd、scheduler、controller-manager、kubelet、kube-proxy | 用托管 K8s，不自建控制面 |
| 存储 | 卷、快照、备份 | CSI、Ceph/Rook、Longhorn、OpenEBS、Local PV、Velero、MinIO | 云盘 CSI + Velero；无状态优先 |
| 网络 | Pod 通信、入口、策略、网格 | Cilium、Calico、Flannel、CoreDNS、Ingress-NGINX、Gateway API、Istio、Linkerd、MetalLB、cert-manager | Cilium/Calico + Ingress + cert-manager；Mesh 按需 |
| 可观测与治理 | 指标、日志、链路、策略、密钥、成本 | Prometheus、Grafana、Loki、OpenTelemetry、Tempo、Kyverno、OPA Gatekeeper、Vault、External Secrets、Trivy、Cosign、Falco、Kubecost | Prometheus + Grafana + Loki + OTel；Kyverno + Trivy |
| 交付与平台 | 打包、GitOps、渐进发布、自动伸缩 | Helm、Kustomize、Argo CD、Flux、Argo Rollouts、Flagger、KEDA、Knative、Backstage、Crossplane、Tekton | Helm + Argo CD；KEDA 按需 |
| AI 与数据负载 | 训练、推理、批处理调度 | KubeRay、KServe、vLLM、SGLang、Kueue、Volcano、Spark/Flink Operator、Kubeflow、KubeEdge | KubeRay/KServe + Kueue 起步 |

## 2. 各领域详解

### 2.1 集群形态与发行版

- 本地学习：**kind**（用 Docker 起集群，CI 最常用）、**minikube**、**k3s**（单二进制、边缘/轻量）。
- 自建：**kubeadm** + **Kubespray**、**Rancher**、**OpenShift**（企业发行版）、**Talos**（纯 API 运维的 OS）。
- 托管：**EKS / GKE / AKS / 阿里 ACK / 腾讯 TKE**。小团队默认选托管，把时间留给业务。
- 多集群/集群生命周期：**Cluster API (CAPI)**、Argo CD ApplicationSets、Rancher Fleet、Submariner/Skupper（跨集群网络）。

### 2.2 运行时、隔离与节点

- **containerd / CRI-O**（CRI 实现）→ **runc**（OCI 运行时）；Docker 在 K8s 1.24+ 已不直接使用。
- 强隔离：**Kata Containers**（轻量 VM）、**gVisor**（用户态内核）、**Firecracker** 系 microVM。
- GPU：**NVIDIA GPU Operator**（驱动 + device plugin + 监控一键装）、MIG 切分、SR-IOV。

### 2.3 网络（最容易选错的一层）

| 类别 | 代表 | 适用 |
|---|---|---|
| CNI | **Cilium**（eBPF，功能最全、新集群首选）、**Calico**（成熟、NetworkPolicy 广）、**Flannel**（简单、无策略） | 默认 Cilium 或 Calico |
| DNS | **CoreDNS** | 内置 |
| 入口 | **Ingress-NGINX** / Traefik / HAProxy；**Gateway API** + Envoy Gateway（Ingress 的继任者） | 新项目优先 Gateway API |
| 服务网格 | **Istio**（ambient 模式去 sidecar）、**Linkerd**（轻量） | 有 mTLS/灰度/流量治理刚需再上 |
| 证书与 LB | **cert-manager**（Let's Encrypt/内部 CA）、**MetalLB**（自建集群 LB） | 几乎必备 |
| 策略 | Cilium/Calico NetworkPolicy | 零信任基线 |

### 2.4 存储

- **CSI**：云盘 CSI（EBS/云盘）、**Ceph/Rook**（自建重）、**Longhorn**（轻量易上手）、**OpenEBS**、**Local PV**（本地盘，高性能无高可用）、**Velero**（备份/迁移，必装）。
- **MinIO**：S3 兼容对象存储（应用侧对象存储；09 号笔记里归于对象存储家族）。
- 原则：**无状态优先**；有状态服务（数据库/中间件）优先用托管服务或独立部署，别硬搬进 K8s 自建。

### 2.5 可观测、治理与安全（对齐 08 号笔记的"闸门"思想）

- 指标：**Prometheus** + node-exporter + kube-state-metrics + **Grafana** + Alertmanager；长期存储用 **Thanos / Mimir / VictoriaMetrics**。
- 日志：**Loki** + Fluent Bit（轻）或 EFK/OpenSearch；原则：应用日志打 stdout（12-Factor）。
- 链路：**OpenTelemetry Collector** + Tempo / Jaeger。
- 成本：**Kubecost / OpenCost**；混沌：Chaos Mesh / LitmusChaos。
- 策略即代码（相当于生产闸门的 K8s 版）：**Kyverno**（YAML 写策略，易上手）、**OPA Gatekeeper**（Rego 语言）。
- 密钥：**External Secrets Operator** + **Vault** / 云 KMS；Sealed Secrets（git 友好）。注意 K8s Secret 只是 base64，不是加密。
- 准入基线：**Pod Security Admission**（restricted/baseline）、**RBAC** 最小权限、**NetworkPolicy** 默认拒绝。
- 供应链：**Trivy**（镜像/依赖扫描）、**Cosign/Sigstore**（签名）、SBOM（Syft）、**Falco / Tetragon**（运行时行为检测）、kube-bench（CIS 基线）。

### 2.6 交付、自动伸缩与平台工程

- 打包：**Helm**（模板 + 发布版本）、**Kustomize**（overlay 覆盖）；镜像构建：**Jib**（Java 专用，无需 Docker daemon）、Buildpacks、BuildKit/Kaniko。
- GitOps：**Argo CD**（UI 好、生态大）、**Flux**；渐进发布：**Argo Rollouts** / **Flagger**（金丝雀、蓝绿）。
- 自动伸缩：**HPA**（CPU/自定义指标）、**VPA**（资源建议）、**Cluster Autoscaler** / **Karpenter**（节点供应，更弹性）、**KEDA**（事件驱动扩缩，含 scale-to-zero）。
- Serverless：**Knative**（Serving + Eventing）、OpenFaaS。
- 平台工程：**Backstage**（IDP 门户）、**Crossplane**（用 K8s API 管云资源）、**KubeVela**、**Dapr**（服务调用/状态/发布订阅原语）、**Argo Workflows**（批处理流水线）。

### 2.7 AI 与数据负载（和你 07 号路线最相关）

- **Kubeflow / KServe**（模型服务与 ML 平台）、**KubeRay / Ray Serve**（分布式计算与推理）、**vLLM / SGLang** 部署为推理服务。
- 调度：**Kueue**（队列与配额，多租户批调度）、**Volcano**（批调度/队列/ Gang scheduling）。
- 大数据：**Spark Kubernetes Operator**、**Flink Kubernetes Operator**、Airflow。
- 边缘：**KubeEdge**、OpenYurt、k3s。
- 趋势：Gateway API Inference Extension（推理网关）、llm-d 等推理路由方案。

## 3. Java 工程师视角（最实用的一段）

| 环节 | 做法 / 工具 |
|---|---|
| 构建镜像 | **Jib**（Maven/Gradle 插件，不依赖 Docker）；Spring Boot Buildpacks；多阶段 Dockerfile |
| 运行配置 | requests/limits、`-XX:MaxRAMPercentage`（容器感知内存）、启动脚本用 exec 形式接 SIGTERM |
| 健康检查 | 区分 **readiness**（能不能接流量）、**liveness**（要不要重启）、**startup**（启动慢的 JVM 用）；探针别查下游依赖以免雪崩 |
| 优雅停机 | `preStop` 休眠 + 应用优雅关闭 + 合理 `terminationGracePeriodSeconds` |
| 配置与发现 | ConfigMap/Secret 注入环境变量；**Spring Cloud Kubernetes** 读 ConfigMap/Secret、用 K8s Service/DNS 做发现（Eureka/Ribbon/Hystrix 那套逐渐被 Service + Gateway/Mesh 取代） |
| 指标与链路 | **Micrometer** 暴露 `/actuator/prometheus`；**OpenTelemetry Java agent** 自动埋点 |
| 日志 | 只打 stdout/stderr，JSON 结构化，带 traceId；由 Fluent Bit / Loki 收集 |
| 扩展 K8s | **Fabric8** 或官方 kubernetes-client/java；**Java Operator SDK** 写 Operator/CRD；Admission 策略优先用 Kyverno（免写代码） |
| Serverless / 快启动 | GraalVM native image（Quarkus / Micronaut / Spring Native），适合 Knative 缩到零；常规业务 JIT 即可 |

## 4. 小团队默认推荐栈

托管 K8s（ACK / EKS / TKE / GKE）
+ Helm + Argo CD
+ Cilium 或 Calico + Ingress-NGINX（或 Gateway API）+ cert-manager + CoreDNS
+ 云盘 CSI + Velero
+ Prometheus + Grafana + Loki + OpenTelemetry/Tempo
+ Trivy + Kyverno + External Secrets（Vault 或云 KMS）
+ KEDA + Cluster Autoscaler/Karpenter
+（按需）Istio ambient / Linkerd、KubeRay/KServe + Kueue
**默认不装**：自建控制面、自建 Ceph、Istio（无刚需时）、一上来多集群。

## 5. 学习路径（Java 工程师，按优先级）

1. **对象模型 + kubectl**：kind/k3s 本地起集群，把自己的 Spring Boot 服务用 Deployment + Service + Ingress 跑通。
2. **探针 / 资源 / 优雅停机 / stdout 日志**：让服务"能被 K8s 正确管理"。
3. **Helm / Kustomize** 打包，多环境配置分离。
4. **入口**：CoreDNS + Ingress + cert-manager 配一个域名 HTTPS。
5. **可观测**：Micrometer + Prometheus + Grafana 看板；Loki 收集日志。
6. **GitOps 与弹性**：Argo CD 管理发布；HPA/KEDA 做伸缩。
7. **安全基线**：RBAC、Pod Security、NetworkPolicy、Kyverno、Trivy 扫描镜像。
8. **进阶按方向选一个**：AI 负载（KubeRay/KServe/Kueue）/ CRD + Operator（Java Operator SDK）/ 服务网格 / 边缘。

## 6. 常见坑 / 反模式

1. **把 K8s 当虚拟机用**：SSH 进容器、手工改配置、状态写本地磁盘；不可复现也不可回滚。
2. **不设 requests/limits**：调度器无法排布、节点被单 Pod 打爆 OOM；只设 limits 不设 requests 更糟。
3. **liveness 与 readiness 不分**：把依赖检查写进 liveness → 下游抖动导致全量重启雪崩。
4. **K8s Secret 当密钥库**：base64 不是加密，etcd 里明文；上 External Secrets + Vault/KMS。
5. **把 etcd 当业务数据库 / 在集群里跑自建数据库不做高可用与备份**。
6. **大小团队都先上 Istio + 多集群 + 自建 Ceph**：复杂度先拖死团队。
7. **镜像 tag 用 latest、无回滚方案**：与 08 号笔记"可回滚"直接冲突。
8. **没有 PodDisruptionBudget / 副本数为 1**：节点升级时业务中断。
9. **忽视成本**：requests 过大浪费、过小超卖；用 Kubecost/OpenCost 看真实账单。
10. **版本节奏**：K8s 每年 3 个版本，每个版本约 14 个月维护窗口；升级前读 changelog + 用 API deprecation 检查。

## 7. 与前面笔记的呼应

- 08 号"生产级代码的闸门" ↔ K8s 的 admission policy（Kyverno/OPA）、Pod Security、RBAC
- 09 号数据库清单 ↔ etcd 是控制面存储、业务数据库不硬塞进 K8s
- 10 号 OS 版图 ↔ namespace/cgroup/CRI/CSI 正是 OS 隔离与抽象在编排层的延伸

## 8. 补充：Docker 在 K8s 生态中的位置

> 一句话：**Docker 已不在 K8s 的节点运行时里，但仍在镜像链路的「写定义 → 构建 → 仓库」前半段，以及本地开发 / 测试里——Docker 从「K8s 的发动机」变成了「模具与工具箱」。** 详解见子笔记 [11.1-docker-in-kubernetes.md](11.1-docker-in-kubernetes.md)。

## 相关笔记

- **本专题子笔记**：[11.1 Docker 在 K8s 生态中的位置](11.1-docker-in-kubernetes.md)
- [10-os-research-map.md](../os/10-os-research-map.md)：namespace、cgroup、CRI/CSI 的 OS 底层
- [09-database-catalog.md](../java/09-database-catalog.md)：业务数据库与 etcd 的边界
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：可回滚、可观测、策略闸门
- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：AI 平台 / Agent 工程师方向

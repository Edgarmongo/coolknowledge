# 09 · 软件常用数据库清单（分类 + 选型速查 + Java 视角）

> 按"数据模型 + 读写形态"分成 9 个家族。现实里 90% 的系统只需要 **1 个关系库 + 1 个缓存**，再按需加 1–2 个专用库。
> 每多引入一种库，就多一份同步、一致性、运维和故障处理成本。

## 总览：九个家族

| 家族 | 主要解决的问题 | 代表产品 |
|---|---|---|
| 关系型 OLTP | 强事务、结构化业务数据 | MySQL、PostgreSQL、Oracle、SQL Server |
| 缓存 / KV | 高频读、会话、锁、计数 | Redis、Memcached、DynamoDB |
| 文档型 | 结构多变、嵌套数据 | MongoDB、Couchbase、Firestore |
| 宽列 | 海量写、稀疏列 | HBase、Cassandra、ScyllaDB |
| 时序 | 监控指标、IoT 传感器 | InfluxDB、TDengine、TimescaleDB |
| 搜索引擎 | 全文检索、相关度排序 | Elasticsearch、OpenSearch、Solr |
| 图数据库 | 多跳关系分析 | Neo4j、NebulaGraph、JanusGraph |
| 向量数据库 | 语义检索 / RAG | Milvus、Qdrant、pgvector |
| OLAP / 数仓 | 报表、BI、大规模聚合 | ClickHouse、Doris、StarRocks、DuckDB |

## 1. 关系型数据库（OLTP，强事务）

| 产品 | 定位 / 特点 |
|---|---|
| **MySQL** | 互联网业务默认，生态最广，Java 支持最好（InnoDB、binlog；分库分表用 ShardingSphere） |
| **PostgreSQL** | 功能最全的开源库：JSONB、全文检索、PostGIS、扩展生态（含 pgvector），新项目越来越倾向首选 |
| **Oracle** | 金融 / 政企核心，商业授权贵 |
| **SQL Server** | 微软 / .NET 企业内常见 |
| **SQLite** | 单文件嵌入式，移动端、本地工具、测试 |
| 国产 / 分布式 NewSQL | OceanBase、TiDB、达梦、人大金仓、GaussDB；海外 CockroachDB、YugabyteDB |
| 云托管 | AWS Aurora / RDS、阿里 PolarDB / RDS、腾讯 TDSQL |

## 2. 缓存 / 键值（KV）

| 产品 | 定位 / 特点 |
|---|---|
| **Redis** | 缓存、分布式锁、计数器、会话、排行榜、Stream 消息；Redis Stack 带向量检索 |
| **Memcached** | 纯内存缓存，简单高速 |
| **DynamoDB** | 云上托管 KV，高并发免运维 |
| **etcd / ZooKeeper / Consul** | 配置、服务发现、分布式协调（不是业务数据存储） |
| **LevelDB / RocksDB** | 嵌入式 KV 引擎，很多数据库的底层存储 |

## 3. 文档型

| 产品 | 说明 |
|---|---|
| **MongoDB** | 最主流的文档库，schema 灵活、嵌套数据友好，Java 驱动成熟 |
| Couchbase、CouchDB、Firestore | 移动端同步、离线场景较多 |
| Cosmos DB / DocumentDB | 云厂商托管的多模型服务 |

适用场景：结构多变、字段经常增加、内容管理、快速迭代。

## 4. 宽列 & 时序

| 类别 | 产品 | 场景 |
|---|---|---|
| 宽列 | **HBase、Cassandra、ScyllaDB、Bigtable** | 海量写入、稀疏列、日志、消息历史 |
| 时序 | **InfluxDB、TDengine、TimescaleDB、Prometheus TSDB、IoTDB、QuestDB** | 监控指标、IoT 传感器、按时间范围聚合 |

## 5. 搜索引擎

**Elasticsearch、OpenSearch、Solr、Meilisearch、Typesense** —— 全文检索、相关度排序、日志分析（ELK）。它们是检索层，**不要当主存储**。

## 6. 图数据库

**Neo4j、NebulaGraph、JanusGraph、TigerGraph、ArangoDB、Neptune** —— 社交关系、反欺诈、推荐、知识图谱、多跳关系查询。

## 7. 向量数据库（AI / RAG）

| 类别 | 产品 | 说明 |
|---|---|---|
| 专用向量库 | **Milvus、Qdrant、Weaviate、Pinecone、Chroma、LanceDB** | 面向语义检索、相似度搜索 |
| 传统库的向量扩展 | **pgvector、Redis Stack、ES dense_vector、MongoDB Atlas Vector Search** | 在已有数据库上加能力 |
| 算法库（非服务） | FAISS | 嵌入到应用里做索引 |

实践建议：数据量小、已在用 PostgreSQL 时，先用 **pgvector** 做 RAG，别急着上专用向量库。

## 8. OLAP / 数仓 / 湖仓（分析型）

**ClickHouse、Apache Doris、StarRocks**（国内分析型主流）、**DuckDB**（嵌入式分析）、**Snowflake、BigQuery、Redshift、Databricks**、阿里 MaxCompute；查询引擎 Trino / Presto、Hive / Spark。
场景：报表、BI、大规模聚合。数据文件格式常配合 Parquet / ORC。

## 9. 嵌入式（测试 / 本地）

**H2、HSQLDB、Derby**（Java 单元测试内存库）、**SQLite**、**DuckDB**、**RocksDB**。
集成测试更推荐用 **Testcontainers** 起真 MySQL / Redis / ES 容器。

## 选型速查

| 场景 | 首选 | 备注 |
|---|---|---|
| 常规 Java 业务系统 | MySQL / PostgreSQL + Redis | 90% 系统够用 |
| 强一致 / 金融核心 | Oracle、OceanBase、TiDB、PostgreSQL | 事务与分布式一致性 |
| 配置 / 注册 / 协调 | ZooKeeper、etcd、Nacos | 非业务数据 |
| 全文 / 日志检索 | Elasticsearch / OpenSearch | 需与主库做同步 |
| 监控 / IoT | Prometheus、TDengine、InfluxDB | 高写入、按时间范围查 |
| 海量宽表写 | HBase、Cassandra、ScyllaDB | 大厂大数据场景 |
| 报表 / BI | ClickHouse、Doris、StarRocks | 列存 MPP |
| 关系分析 | Neo4j、NebulaGraph | 多跳查询 |
| RAG / 语义检索 | pgvector → Milvus / Qdrant | 先扩展、后专用 |
| 单测 / 本地 | H2、Testcontainers | 集成测试用真容器 |

## Java 视角补充

- **访问层**：JDBC + HikariCP 连接池；ORM 选 MyBatis / JPA(Hibernate) / Spring Data；分库分表用 ShardingSphere；多数据源做动态路由。
- **常见组合**：Spring Boot + MySQL + Redis + Elasticsearch + Kafka/RocketMQ；分析类数据同步到 ClickHouse / Doris；AI 能力在 PostgreSQL 上加 pgvector。
- **同步链路**：主库 → 缓存 / 搜索 / 分析库一般走 binlog 订阅（Canal、Debezium）而不是双写；一致性、延迟、补偿要提前设计。
- **三条经验**：
  1. 别把 Redis 当数据库（持久化与容量受限）；
  2. 别把 ES 当主存储（不是事务型、同步与重建成本高）；
  3. 别一上来就多库混用（每多一个库多一条同步与运维链路）。

## 相关笔记

- [03-ai-computing-ecosystem.md](../ai/03-ai-computing-ecosystem.md)：数据与上下文在新计算生态里的位置
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：数据库迁移、回滚、可观测也是生产级门槛
- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：把业务库包装成 Agent 可调用工具时的设计要点

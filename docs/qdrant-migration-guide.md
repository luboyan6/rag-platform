# PostgreSQL 到 Qdrant 向量数据库迁移与配置指南

本文档介绍如何将 WeKnora（rag-platform）的向量检索引擎由默认的 **PostgreSQL（pgvector + ParadeDB）** 切换为 **Qdrant**，包含架构说明、环境配置、服务启动、连通性验证以及存量数据处理步骤。

---

## 一、架构与工作原理

1. **PostgreSQL 的双重角色**：
   - **主关系型数据库**：负责存储用户、租户、知识库元数据、分块原文、会话历史、系统配置等；
   - **默认检索引擎**：基于 `pgvector` 扩展与 ParadeDB 实现向量相似度检索与 BM25 全文检索。
2. **切换为 Qdrant 后的分工**：
   - **PostgreSQL 依然必须保留**，作为系统的关系型主库。
   - **Qdrant 专门承担向量检索与关键词检索**（作为系统的 Retriever Engine）。
   - 当 `RETRIEVE_DRIVER` 不包含 `postgres` 时，系统在启动数据库迁移时会自动向 PostgreSQL 注入 `options=-c app.skip_embedding=true` 参数，自动跳过 `embeddings` 向量表的创建与维护。
3. **Qdrant 的检索与集合管理**：
   - **通信协议**：WeKnora 后端通过 **gRPC**（默认端口 `6334`）与 Qdrant 交互，REST 端口（默认 `6333`）用于健康检查与调试。
   - **集合分区**：采用“按向量维度自动分 Collection”机制，集合名称为 `{QDRANT_COLLECTION}_{dim}`（如 `weknora_embeddings_1024`），首写时自动创建并配置 Cosine 相似度及全文检索分词器。

---

## 二、配置修改清单

修改项目根目录的 `.env` 文件（或 `.env.local`）：

### 1. 配置参数对照表

| 配置项 | 默认值 | 推荐配置值 | 说明 |
| --- | --- | --- | --- |
| `RETRIEVE_DRIVER` | `postgres` | `qdrant` | 检索引擎驱动类型，设为 `qdrant` |
| `QDRANT_HOST` | `qdrant` | `qdrant` 或 `127.0.0.1` | Docker 容器网络填 `qdrant`，宿主机直连填 `127.0.0.1` 或 IP |
| `QDRANT_PORT` | `6334` | `6334` | Qdrant 的 **gRPC** 端口（后端主通信端口） |
| `QDRANT_REST_PORT` | `6333` | `6333` | Qdrant 的 **REST/HTTP** 端口 |
| `QDRANT_COLLECTION` | `weknora_embeddings` | `weknora_embeddings` | Collection 名称前缀 |
| `QDRANT_API_KEY` | *(空)* | *(按需填写)* | Qdrant 开启认证时填写 API Key，无认证留空 |
| `QDRANT_USE_TLS` | `false` | `false` | 是否开启 TLS 加密（内网环境通常为 `false`） |
| `SSRF_WHITELIST_EXTRA` | 包含 `qdrant` | 确保包含 `qdrant` | SSRF 白名单，默认示例已内置 `qdrant` |

### 2. `.env` 配置示例

```dotenv
# =====================================================================
# 检索与向量库配置
# =====================================================================

# 1. 将驱动修改为 qdrant
RETRIEVE_DRIVER=qdrant

# 2. Qdrant 基础连接配置
QDRANT_HOST=qdrant
QDRANT_PORT=6334
QDRANT_REST_PORT=6333
QDRANT_COLLECTION=weknora_embeddings
QDRANT_API_KEY=
QDRANT_USE_TLS=false

# 3. 确保 SSRF 白名单包含 qdrant
SSRF_WHITELIST_EXTRA=searxng,qdrant,milvus,weaviate,doris-fe,doris-be,minio
```

---

## 三、详细操作步骤

### 步骤 1：保存环境配置文件
确保项目根目录的 `.env` 文件已按上述配置更新并保存。

### 步骤 2：启动 Qdrant 服务

WeKnora 已在 Docker Compose 配置中内置了 Qdrant 服务（镜像版本 `qdrant/qdrant:v1.16.2`），支持以下几种启动方式：

#### 场景 A：开发环境（Local Dev）
使用项目内置的脚本快速启动开发容器：
```bash
# 方式 1: 使用 dev.sh 脚本携带 --qdrant 参数
./scripts/dev.sh start --qdrant

# 方式 2: 通过 Makefile
make dev-start DEV_ARGS=--qdrant

# 方式 3: 原生 docker compose 启动
docker compose -f docker-compose.dev.yml --profile qdrant up -d
```

#### 场景 B：生产环境（Docker Compose 部署）
在单机生产部署中，通过 `--profile qdrant` 启动包含 Qdrant 的服务栈：
```bash
docker compose --profile qdrant up -d
```

#### 场景 C：已有现成的独立 Qdrant 集群
如果公司或云上已有部署好的 Qdrant 实例，无需启动本地 Compose 中的 Qdrant，只需将 `.env` 中的 `QDRANT_HOST`、`QDRANT_PORT`、`QDRANT_API_KEY` 改为该集群的实际访问地址。

#### 场景 D：Kubernetes / Helm 部署
若使用 Helm 部署，编辑 `helm/values.yaml`：
```yaml
app:
  env:
    RETRIEVE_DRIVER: qdrant

qdrant:
  enabled: true
  persistence:
    enabled: true
    size: 20Gi
```
执行 Helm 升级更新即可。

---

### 步骤 3：验证 Qdrant 服务就绪状态

通过 REST 接口验证 Qdrant 服务是否正常响应：
```bash
# 检查健康检查接口
curl http://localhost:6333/readyz
# 正常应返回: all systems functioning properly

# 查看当前 Collection 列表
curl http://localhost:6333/collections
```

---

### 步骤 4：启动 / 重启后端应用

启动 WeKnora 后端服务：
```bash
# 开发环境启动后端
./scripts/dev.sh app
# 或者通过 Makefile
make dev-app
```

**观察启动日志**，验证 Qdrant 注册成功：
```text
INFO: Connecting to Qdrant at qdrant:6334 (TLS: false)
INFO: Register qdrant retrieve engine success
```
若出现上述日志，说明后端已成功与 Qdrant 建立 gRPC 连接，并将其注册为系统的主检索引擎。

---

### 步骤 5：处理已有知识库数据（重构切片索引）

> [!IMPORTANT]
> 修改 `RETRIEVE_DRIVER` 不会自动将 PostgreSQL 历史 `embeddings` 表中的向量自动同步到 Qdrant。
> - **新上传文档**：切换后会自动写入 Qdrant。
> - **已有的存量知识库文档**：需要执行重新切片索引以写入 Qdrant。

**存量文档重建索引步骤**：
1. 打开 WeKnora 前端 Web 界面，登录管理员或知识库所属用户账号；
2. 进入需要生效的知识库详情页面；
3. 选择已有文档，点击**“重新解析 / 重新切片”**（调用后端 `knowledge.reparse` 任务）；
4. 后台异步任务会自动重新读取文档内容、计算 Embedding，并批量灌入 Qdrant 对应的维度 Collection 中。

---

## 四、常见问题与排障

### 1. 后端报错 `create qdrant client failed` 或连接超时
- **排查点**：检查 `QDRANT_PORT` 配置的是否为 gRPC 端口（**6334**），而不是 REST 端口（6333）。WeKnora 驱动通过 gRPC 协议与 Qdrant 通信。
- **容器网络**：如果在 Docker 外部运行后端应用、在 Docker 内部运行 Qdrant，`QDRANT_HOST` 应设为 `127.0.0.1` 或宿主机 IP，不可写 `qdrant`。

### 2. 报错 `refusing non-whitelisted vector store host`
- **排查点**：系统启用了 SSRF 安全防护。请检查 `.env` 中的 `SSRF_WHITELIST_EXTRA` 是否包含 `qdrant`，或包含您自定义的 Qdrant 域名/IP。

---

## 五、进阶选项：按知识库动态绑定 Qdrant（免改全局）

如果希望**保留 PostgreSQL 作为默认向量库**，仅为某些特定知识库使用 Qdrant，可以采用动态向量存储机制：

1. 保持全局 `RETRIEVE_DRIVER=postgres`；
2. 启动 Qdrant 实例；
3. 管理员在前端「系统设置」→「向量存储」（或调用 `POST /api/v1/vector-stores` API）添加 Qdrant 存储实例；
4. 创建知识库时，在“向量存储”下拉列表中选择该 Qdrant 实例，此知识库的所有向量与检索将单独路由至该 Qdrant。

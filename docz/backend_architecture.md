# MonkeyCode 后端架构设计

## 架构概述

MonkeyCode 后端采用 Clean Architecture（清洁架构）设计模式，使用 Go 语言开发，通过分层设计实现高内聚、低耦合的系统架构。

## 技术选型

### 核心框架
- **HTTP 框架**: Echo v4 - 高性能 HTTP 框架
- **ORM 框架**: Ent - Facebook 开源的 Go ORM，支持代码生成
- **依赖注入**: Google Wire - 编译时依赖注入
- **配置管理**: Viper - 灵活的配置管理库
- **日志框架**: slog - Go 1.21+ 官方结构化日志库

### 数据存储
- **关系数据库**: MySQL/PostgreSQL/SQLite
- **缓存**: Redis - 用于会话、配置缓存
- **文件存储**: 本地文件系统/对象存储

## 分层架构设计

```mermaid
graph TB
    subgraph "表现层 (Handler Layer)"
        A[HTTP Handlers]
        B[WebSocket Handlers]
        C[Middleware]
    end
    
    subgraph "应用层 (Application Layer)"
        D[Use Cases]
        E[Domain Services]
    end
    
    subgraph "领域层 (Domain Layer)"
        F[Domain Models]
        G[Domain Interfaces]
        H[Business Rules]
    end
    
    subgraph "基础设施层 (Infrastructure Layer)"
        I[Repository Implementations]
        J[External Services]
        K[Database]
        L[Cache]
    end
    
    A --> D
    B --> D
    C --> D
    D --> F
    D --> G
    E --> F
    E --> G
    I --> K
    I --> L
    J --> K
    
    G -.-> I
    G -.-> J
```

## 目录结构分析

### 核心目录结构
```
backend/
├── cmd/server/          # 应用程序入口
├── config/             # 配置管理
├── db/                 # Ent 生成的数据库代码
├── ent/schema/         # 数据库 Schema 定义
├── domain/             # 领域层接口和模型
├── internal/           # 内部业务逻辑
│   ├── billing/        # 计费模块
│   ├── codesnippet/    # 代码片段模块
│   ├── dashboard/      # 仪表板模块
│   ├── model/          # 模型管理模块
│   ├── openai/         # OpenAI 代理模块
│   ├── proxy/          # 代理服务模块
│   ├── socket/         # WebSocket 模块
│   └── user/           # 用户管理模块
├── pkg/                # 公共工具包
└── migration/          # 数据库迁移
```

### 模块内部结构
每个业务模块采用统一的三层结构：
```
module/
├── handler/            # 表现层 - HTTP 处理器
│   └── http/v1/       # API 版本管理
├── usecase/           # 应用层 - 业务用例
└── repo/              # 基础设施层 - 数据访问
```

## 核心模块详解

### 1. OpenAI 代理模块

**位置**: `backend/internal/openai/`

**职责**:
- 处理 AI 代码补全请求
- 管理与外部 AI 模型的通信
- 实现请求统计和计费

**关键组件**:

<augment_code_snippet path="backend/internal/openai/handler/v1/v1.go" mode="EXCERPT">
````go
type V1Handler struct {
    logger   *slog.Logger
    proxy    *proxy.LLMProxy
    proxyUse domain.ProxyUsecase
    usecase  domain.OpenAIUsecase
    euse     domain.ExtensionUsecase
    uuse     domain.UserUsecase
    config   *config.Config
}
````
</augment_code_snippet>

**API 端点**:
- `POST /v1/chat/completions` - 聊天补全
- `POST /v1/completions` - 代码补全
- `POST /v1/embeddings` - 向量嵌入
- `GET /v1/models` - 模型列表
- `POST /v1/completion/accept` - 接受补全
- `POST /v1/report` - 使用报告

### 2. 用户管理模块

**位置**: `backend/internal/user/`

**职责**:
- 用户认证和授权
- API Key 管理
- 用户配置管理
- 登录历史记录

**核心功能**:
- 支持多种登录方式（邮箱、第三方）
- API Key 生成和验证
- 基于角色的权限控制
- 用户行为审计

### 3. 模型管理模块

**位置**: `backend/internal/model/`

**职责**:
- AI 模型配置管理
- 模型健康检查
- 负载均衡策略
- 模型性能监控

**模型类型**:
- `LLM`: 大语言模型（聊天、问答）
- `Coder`: 代码生成模型（补全、生成）

### 4. 计费模块

**位置**: `backend/internal/billing/`

**职责**:
- Token 使用统计
- 计费规则管理
- 配额控制
- 使用报告生成

**计费策略**:
- 基于 Token 数量计费
- 支持多种计费规则
- 实时配额检查
- 详细使用记录

## 依赖注入设计

使用 Google Wire 实现编译时依赖注入：

<augment_code_snippet path="backend/cmd/server/wire.go" mode="EXCERPT">
````go
type Server struct {
    config        *config.Config
    web           *web.Web
    ent           *db.Client
    logger        *slog.Logger
    openaiV1      *openaiV1.V1Handler
    modelV1       *v1.ModelHandler
    userV1        *userV1.UserHandler
    // ... 其他依赖
}
````
</augment_code_snippet>

**优势**:
- 编译时检查依赖关系
- 避免运行时反射开销
- 清晰的依赖关系图
- 便于测试和维护

## 中间件系统

### 认证中间件
- API Key 验证
- 用户身份识别
- 权限检查

### 代理中间件
- 请求路由
- 负载均衡
- 错误处理

### 活跃度中间件
- 用户活跃度统计
- API 使用频率限制
- 异常行为检测

### 只读中间件
- 只读模式控制
- 维护期间访问限制

## 数据访问层设计

### Repository 模式
每个业务模块都有对应的 Repository 接口和实现：

```go
type ProxyRepo interface {
    ValidateApiKey(ctx context.Context, key string) (*db.ApiKey, error)
    AcceptCompletion(ctx context.Context, req *AcceptCompletionReq) error
    Report(ctx context.Context, req *ReportReq) error
}
```

### 缓存策略
- **API Key 缓存**: 24小时过期
- **模型配置缓存**: 实时更新
- **用户会话缓存**: 基于配置的过期时间

## 错误处理机制

### 统一错误响应
```go
type ErrorResponse struct {
    Code    int    `json:"code"`
    Message string `json:"message"`
    Data    any    `json:"data,omitempty"`
}
```

### 错误分类
- **业务错误**: 4xx 状态码
- **系统错误**: 5xx 状态码
- **验证错误**: 参数验证失败
- **权限错误**: 认证授权失败

## 性能优化策略

### 1. 连接池优化
- 数据库连接池配置
- Redis 连接池管理
- HTTP 客户端连接复用

### 2. 缓存策略
- 多级缓存设计
- 缓存预热机制
- 缓存失效策略

### 3. 异步处理
- 非关键路径异步化
- 消息队列处理
- 批量操作优化

## 监控和可观测性

### 日志记录
- 结构化日志格式
- 分级日志输出
- 请求链路追踪

### 指标收集
- 请求量统计
- 响应时间监控
- 错误率统计
- 资源使用监控

### 健康检查
- 服务健康状态检查
- 依赖服务检查
- 数据库连接检查

## 安全设计

### 1. 认证安全
- API Key 加密存储
- 会话管理安全
- 密码加密策略

### 2. 数据安全
- 敏感数据加密
- SQL 注入防护
- XSS 攻击防护

### 3. 访问控制
- 基于角色的权限控制
- API 访问频率限制
- IP 白名单机制

## 扩展性设计

### 1. 水平扩展
- 无状态服务设计
- 负载均衡支持
- 分布式缓存

### 2. 垂直扩展
- 模块化架构
- 插件化扩展
- 配置热更新

### 3. 数据库扩展
- 读写分离
- 分库分表支持
- 多数据源支持

# MonkeyCode 项目架构概览

## 项目简介

MonkeyCode 是长亭科技推出的企业智能编程辅助平台，支持私有化部署，兼容第三方及本地化大模型。该平台不仅提供 AI 编程助手功能，还集成了代码安全扫描能力，包含功能远超 Cursor Team 版的企业级管理面板。

## 技术栈概览

### 后端技术栈
- **语言**: Go 1.21+
- **框架**: Echo (HTTP 框架)
- **ORM**: Ent (Facebook 开源的 Go ORM)
- **数据库**: 支持 MySQL、PostgreSQL、SQLite
- **缓存**: Redis
- **依赖注入**: Google Wire
- **实时通信**: Socket.IO
- **配置管理**: Viper

### 前端技术栈
- **语言**: TypeScript
- **框架**: React 18
- **构建工具**: Vite
- **UI 组件**: 自定义组件库 @c-x/ui
- **代码编辑器**: Monaco Editor
- **状态管理**: React Context
- **路由**: React Router
- **HTTP 客户端**: Axios

## 系统架构图

```mermaid
graph TB
    subgraph "客户端层"
        A[VS Code 插件]
        B[Web 管理界面]
    end
    
    subgraph "网关层"
        C[HTTP 网关]
        D[WebSocket 网关]
    end
    
    subgraph "应用服务层"
        E[OpenAI 代理服务]
        F[用户管理服务]
        G[模型管理服务]
        H[计费服务]
        I[代码片段服务]
        J[安全扫描服务]
        K[工作空间服务]
    end
    
    subgraph "数据存储层"
        L[(MySQL/PostgreSQL)]
        M[(Redis 缓存)]
        N[(文件存储)]
    end
    
    subgraph "外部服务"
        O[AI 模型服务]
        P[安全扫描引擎]
    end
    
    A --> C
    B --> C
    A --> D
    B --> D
    
    C --> E
    C --> F
    C --> G
    C --> H
    C --> I
    C --> J
    C --> K
    
    D --> E
    
    E --> O
    F --> L
    G --> L
    H --> L
    I --> L
    J --> P
    K --> L
    
    E --> M
    F --> M
    G --> M
    
    I --> N
    K --> N
```

## 核心功能模块

### 1. AI 代理服务 (OpenAI Proxy)
- **位置**: `backend/internal/openai/`
- **功能**: 
  - 处理 AI 代码补全请求
  - 聊天对话功能
  - 模型负载均衡
  - 请求统计和计费

### 2. 用户管理系统
- **位置**: `backend/internal/user/`
- **功能**:
  - 用户注册、登录、认证
  - API Key 管理
  - 权限控制
  - 用户行为审计

### 3. 模型管理系统
- **位置**: `backend/internal/model/`
- **功能**:
  - 多模型支持 (LLM/Coder)
  - 模型配置管理
  - 模型状态监控
  - 负载均衡策略

### 4. 计费系统
- **位置**: `backend/internal/billing/`
- **功能**:
  - Token 使用统计
  - 计费规则管理
  - 配额控制
  - 使用报告生成

### 5. 代码片段管理
- **位置**: `backend/internal/codesnippet/`
- **功能**:
  - 代码片段提取和存储
  - 语义搜索
  - 代码上下文分析
  - 智能推荐

### 6. 工作空间管理
- **位置**: `backend/internal/workspace/`
- **功能**:
  - 项目工作空间管理
  - 文件索引和搜索
  - 代码结构分析
  - 版本控制集成

## 数据库设计概览

### 核心实体关系

```mermaid
erDiagram
    User ||--o{ ApiKey : has
    User ||--o{ Workspace : owns
    User ||--o{ Task : creates
    User ||--o{ Model : configures
    
    Workspace ||--o{ WorkspaceFile : contains
    WorkspaceFile ||--o{ CodeSnippet : generates
    
    Task ||--o{ TaskRecord : has
    
    Model ||--o{ Task : uses
    
    BillingPlan ||--o{ BillingQuota : defines
    User ||--o{ BillingUsage : generates
    User ||--o{ BillingRecord : has
    
    User {
        uuid id PK
        string username
        string email
        string password
        string status
        timestamp created_at
    }
    
    Workspace {
        uuid id PK
        uuid user_id FK
        string name
        string root_path
        json settings
        timestamp last_accessed_at
    }
    
    WorkspaceFile {
        uuid id PK
        uuid workspace_id FK
        string file_path
        string content_hash
        string language
        int64 size
    }
    
    CodeSnippet {
        uuid id PK
        uuid workspace_file_id FK
        string name
        string snippet_type
        text content
        int start_line
        int end_line
    }
```

## 部署架构

### 单机部署
- 所有服务运行在同一台服务器
- 使用 SQLite 作为数据库
- 适合小团队或开发环境

### 集群部署
- 多实例负载均衡
- 独立的数据库服务器
- Redis 集群缓存
- 适合企业级生产环境

## 安全特性

1. **API Key 认证**: 所有 API 请求需要有效的 API Key
2. **权限控制**: 基于角色的访问控制 (RBAC)
3. **代码安全扫描**: 集成安全扫描引擎检测代码漏洞
4. **数据加密**: 敏感数据加密存储
5. **审计日志**: 完整的用户操作审计记录

## 性能优化

1. **缓存策略**: Redis 缓存热点数据
2. **连接池**: 数据库连接池优化
3. **负载均衡**: AI 模型请求负载均衡
4. **异步处理**: 非关键路径异步处理
5. **索引优化**: 数据库索引优化查询性能

## 监控和运维

1. **健康检查**: `/v1/health` 端点监控服务状态
2. **指标收集**: 请求量、响应时间、错误率统计
3. **日志管理**: 结构化日志记录
4. **配置热更新**: 支持配置动态更新
5. **版本管理**: 完整的版本信息追踪

## 扩展性设计

1. **插件架构**: 支持扩展插件开发
2. **多模型支持**: 可接入不同的 AI 模型
3. **多数据库支持**: 通过 Ent ORM 支持多种数据库
4. **微服务化**: 模块化设计便于拆分为微服务
5. **API 版本化**: 支持 API 版本管理和向后兼容

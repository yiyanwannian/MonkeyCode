# MonkeyCode 数据库设计文档

## 数据库架构概述

MonkeyCode 采用关系型数据库设计，使用 Ent ORM 框架进行数据建模和访问。数据库设计遵循第三范式，确保数据一致性和完整性。

## 技术选型

### 支持的数据库
- **MySQL 8.0+**: 生产环境推荐
- **PostgreSQL 13+**: 高级功能支持
- **SQLite 3**: 开发和小型部署

### ORM 框架
- **Ent**: Facebook 开源的 Go ORM
- **特性**: 代码生成、类型安全、图查询
- **位置**: `backend/ent/schema/`

## 核心实体设计

### 1. 用户管理实体

#### Users 表
**位置**: `backend/ent/schema/user.go`

<augment_code_snippet path="backend/ent/schema/user.go" mode="EXCERPT">
````go
func (User) Fields() []ent.Field {
    return []ent.Field{
        field.UUID("id", uuid.UUID{}),
        field.String("username").Optional(),
        field.String("password").Optional(),
        field.String("email").Optional(),
        field.String("avatar_url").Optional(),
        field.String("platform").GoType(consts.UserPlatform("")).Default(string(consts.UserPlatformEmail)),
        field.String("status").GoType(consts.UserStatus("")).Default(string(consts.UserStatusActive)),
        field.Time("created_at").Default(time.Now),
        field.Time("updated_at").Default(time.Now),
    }
}
````
</augment_code_snippet>

**字段说明**:
- `id`: 用户唯一标识 (UUID)
- `username`: 用户名（可选）
- `email`: 邮箱地址
- `platform`: 注册平台（email/github/google）
- `status`: 用户状态（active/locked/inactive）
- `deleted_at`: 软删除时间戳

#### API Keys 表
**功能**: 管理用户的 API 访问密钥

**字段设计**:
- `id`: 主键 (UUID)
- `user_id`: 关联用户 ID
- `key`: API 密钥
- `name`: 密钥名称
- `status`: 密钥状态
- `last_used`: 最后使用时间

### 2. AI 模型管理实体

#### Models 表
**位置**: `backend/ent/schema/model.go`

**字段设计**:
- `id`: 模型唯一标识 (UUID)
- `model_name`: 模型名称
- `model_type`: 模型类型（LLM/Coder）
- `api_base`: API 基础地址
- `api_key`: API 密钥
- `provider`: 模型提供商
- `parameters`: 模型参数 (JSON)
- `context_length`: 上下文长度

**模型类型**:
- `LLM`: 大语言模型（聊天、问答）
- `Coder`: 代码生成模型（补全、生成）

### 3. 计费系统实体

#### Billing Plans 表
**位置**: `backend/ent/schema/billingplan.go`

<augment_code_snippet path="backend/ent/schema/billingplan.go" mode="EXCERPT">
````go
func (BillingPlan) Fields() []ent.Field {
    return []ent.Field{
        field.String("id").Unique(),
        field.String("name").Unique(),
        field.String("description"),
        field.JSON("rules", map[string]any{}),
        field.Time("created_at").Default(time.Now),
        field.Time("updated_at").Default(time.Now).UpdateDefault(time.Now),
    }
}
````
</augment_code_snippet>

#### Billing Records 表
**功能**: 记录详细的计费信息

**字段设计**:
- `id`: 记录唯一标识
- `user_id`: 用户 ID
- `model`: 使用的模型
- `operation`: 操作类型
- `input_tokens`: 输入 Token 数
- `output_tokens`: 输出 Token 数
- `cost`: 费用
- `request_time`: 请求时间
- `metadata`: 元数据 (JSON)

### 4. 工作空间管理实体

#### Workspaces 表
**位置**: `backend/ent/schema/workspace.go`

<augment_code_snippet path="backend/ent/schema/workspace.go" mode="EXCERPT">
````go
func (Workspace) Fields() []ent.Field {
    return []ent.Field{
        field.UUID("id", uuid.UUID{}),
        field.UUID("user_id", uuid.UUID{}).Comment("工作区所有者ID"),
        field.String("name").Optional().Comment("工作区名称"),
        field.String("description").Optional().Comment("工作区描述"),
        field.String("root_path").NotEmpty().Comment("工作区根路径"),
        field.JSON("settings", map[string]any{}).Optional().Comment("工作区设置"),
        field.Time("last_accessed_at").Default(time.Now).Comment("最后访问时间"),
    }
}
````
</augment_code_snippet>

#### Workspace Files 表
**功能**: 管理工作空间中的文件

**字段设计**:
- `id`: 文件唯一标识 (UUID)
- `workspace_id`: 关联工作空间 ID
- `file_path`: 文件路径
- `content_hash`: 文件内容哈希值
- `language`: 编程语言类型
- `size`: 文件大小

#### Code Snippets 表
**位置**: `backend/ent/schema/codesnippet.go`

**功能**: 存储代码片段信息

<augment_code_snippet path="backend/ent/schema/codesnippet.go" mode="EXCERPT">
````go
func (CodeSnippet) Fields() []ent.Field {
    return []ent.Field{
        field.UUID("id", uuid.UUID{}),
        field.UUID("workspace_file_id", uuid.UUID{}).Comment("关联的源文件ID"),
        field.String("name").Comment("符号名称 (e.g., function name, class name)"),
        field.String("snippet_type").Comment("片段类型 (e.g., import_or_include, function_or_method)"),
        field.String("language").Comment("代码语言"),
        field.Text("content").Comment("代码片段原文 (rangeText)"),
        field.String("hash").Comment("代码片段内容的哈希值，用于去重"),
        field.Int("start_line").Comment("在源文件中的起始行号"),
        field.Int("end_line").Comment("在源文件中的结束行号"),
    }
}
````
</augment_code_snippet>

### 5. 任务管理实体

#### Tasks 表
**功能**: 记录 AI 任务信息

**字段设计**:
- `id`: 任务唯一标识 (UUID)
- `task_id`: 任务 ID
- `user_id`: 用户 ID
- `model_id`: 使用的模型 ID
- `work_mode`: 工作模式
- `prompt`: 用户输入
- `completion`: AI 输出
- `is_accept`: 是否接受

#### Task Records 表
**功能**: 记录任务的详细交互记录

**字段设计**:
- `id`: 记录唯一标识 (UUID)
- `task_id`: 关联任务 ID
- `role`: 角色（user/assistant/system）
- `prompt`: 输入内容
- `completion`: 输出内容
- `output_tokens`: 输出 Token 数
- `code_lines`: 代码行数

## 数据库关系设计

```mermaid
erDiagram
    Users ||--o{ ApiKeys : has
    Users ||--o{ Workspaces : owns
    Users ||--o{ Tasks : creates
    Users ||--o{ Models : configures
    Users ||--o{ BillingUsages : generates
    Users ||--o{ BillingRecords : has
    Users ||--o{ UserLoginHistories : has
    Users ||--o{ UserIdentities : has
    
    Workspaces ||--o{ WorkspaceFiles : contains
    WorkspaceFiles ||--o{ CodeSnippets : generates
    
    Tasks ||--o{ TaskRecords : has
    Models ||--o{ Tasks : uses
    
    BillingPlans ||--o{ BillingQuotas : defines
    
    Admins ||--o{ AdminLoginHistories : has
    
    Users {
        uuid id PK
        string username
        string email
        string password
        string platform
        string status
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    Workspaces {
        uuid id PK
        uuid user_id FK
        string name
        string description
        string root_path
        json settings
        timestamp last_accessed_at
        timestamp created_at
        timestamp updated_at
    }
    
    WorkspaceFiles {
        uuid id PK
        uuid user_id FK
        uuid workspace_id FK
        string file_path
        string content_hash
        string language
        int64 size
        timestamp created_at
        timestamp updated_at
    }
    
    CodeSnippets {
        uuid id PK
        uuid workspace_file_id FK
        string name
        string snippet_type
        string language
        text content
        string hash
        int start_line
        int end_line
        int start_column
        int end_column
        timestamp created_at
        timestamp updated_at
    }
    
    Tasks {
        uuid id PK
        uuid task_id
        uuid user_id FK
        uuid model_id FK
        string work_mode
        text prompt
        text completion
        boolean is_accept
        timestamp created_at
        timestamp updated_at
    }
    
    Models {
        uuid id PK
        uuid user_id FK
        string model_name
        string model_type
        string api_base
        string api_key
        string provider
        json parameters
        int context_length
        string status
        timestamp created_at
        timestamp updated_at
    }
```

## 索引设计

### 性能优化索引

#### Workspaces 表索引
<augment_code_snippet path="backend/ent/schema/workspace.go" mode="EXCERPT">
````go
func (Workspace) Indexes() []ent.Index {
    return []ent.Index{
        // 用户ID + 根路径的唯一约束
        index.Fields("user_id", "root_path").Unique(),
        // 用户ID 索引
        index.Fields("user_id"),
        // 最后访问时间索引
        index.Fields("last_accessed_at"),
        // 工作区名称索引
        index.Fields("name"),
        // 根路径索引
        index.Fields("root_path"),
    }
}
````
</augment_code_snippet>

#### 常用查询索引
- **用户相关**: `user_id`, `email`, `username`
- **时间相关**: `created_at`, `updated_at`, `last_accessed_at`
- **状态相关**: `status`, `deleted_at`
- **业务相关**: `api_key`, `task_id`, `model_type`

## 数据完整性约束

### 外键约束
- 所有关联表都有适当的外键约束
- 级联删除策略：`SetNull` 或 `NoAction`
- 保证数据引用完整性

### 唯一性约束
- 用户邮箱唯一性
- API Key 唯一性
- 工作空间路径唯一性（同用户）

### 检查约束
- 状态字段枚举值检查
- 时间字段合理性检查
- 数值字段范围检查

## 数据迁移策略

### 版本管理
- 使用 Ent 自动生成迁移文件
- 版本化的数据库 Schema
- 向前兼容的迁移策略

### 迁移流程
1. Schema 变更
2. 生成迁移文件
3. 测试环境验证
4. 生产环境部署
5. 数据一致性检查

## 性能优化建议

### 查询优化
1. **合理使用索引**: 根据查询模式创建复合索引
2. **避免 N+1 查询**: 使用 Ent 的预加载功能
3. **分页查询**: 大数据量查询使用分页
4. **查询缓存**: 热点数据使用 Redis 缓存

### 存储优化
1. **数据归档**: 定期归档历史数据
2. **分区表**: 大表按时间或用户分区
3. **压缩存储**: 大文本字段使用压缩
4. **冷热分离**: 热数据和冷数据分离存储

## 备份和恢复

### 备份策略
- **全量备份**: 每日全量备份
- **增量备份**: 每小时增量备份
- **实时同步**: 主从复制实时同步

### 恢复策略
- **点对点恢复**: 支持任意时间点恢复
- **快速恢复**: 优先恢复核心业务数据
- **数据验证**: 恢复后数据完整性验证

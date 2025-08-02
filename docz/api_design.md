# MonkeyCode API 设计文档

## API 架构概述

MonkeyCode 采用 RESTful API 设计，提供完整的企业级 AI 编程辅助服务接口。API 设计遵循 OpenAPI 3.0 规范，支持 Swagger 文档自动生成。

## API 版本管理

### 版本策略
- **URL 版本控制**: `/api/v1/`, `/v1/`
- **向后兼容**: 保持 API 向后兼容性
- **版本生命周期**: 支持多版本并存

### 版本规划
- **v1**: 当前稳定版本
- **v2**: 计划中的下一版本（增强功能）

## 认证与授权

### 认证机制

#### 1. API Key 认证
**用途**: AI 服务调用（VS Code 插件等）

<augment_code_snippet path="backend/internal/middleware/proxy.go" mode="EXCERPT">
````go
func (p *ProxyMiddleware) Auth() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            apiKey := c.Request().Header.Get("X-API-Key")
            if apiKey == "" {
                apiKey = strings.TrimPrefix(c.Request().Header.Get("Authorization"), "Bearer ")
            }
            if apiKey == "" {
                return c.JSON(http.StatusUnauthorized, echo.Map{"error": "Unauthorized"})
            }
````
</augment_code_snippet>

**请求头格式**:
```http
Authorization: Bearer sk-xxxxxxxxxxxxxxxx
# 或
X-API-Key: sk-xxxxxxxxxxxxxxxx
```

#### 2. Session 认证
**用途**: Web 管理界面

<augment_code_snippet path="backend/internal/middleware/auth.go" mode="EXCERPT">
````go
func (m *AuthMiddleware) Auth() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            user, err := session.Get[domain.AdminUser](m.session, c, consts.SessionName)
            if err != nil {
                m.logger.Error("auth failed", "error", err)
                return c.String(http.StatusUnauthorized, "Unauthorized")
            }
````
</augment_code_snippet>

**认证方式**:
- Cookie-based Session
- 支持管理员和普通用户两种角色

### 权限控制

#### 角色定义
- **Admin**: 管理员，拥有所有权限
- **User**: 普通用户，仅能访问个人数据
- **API**: API 调用者，通过 API Key 认证

#### 权限中间件
- **AuthMiddleware**: 身份认证
- **ActiveMiddleware**: 活跃度检查
- **ReadOnlyMiddleware**: 只读模式控制

## 核心 API 模块

### 1. AI 服务 API

#### OpenAI 兼容接口
**基础路径**: `/v1/`

<augment_code_snippet path="backend/internal/openai/handler/v1/v1.go" mode="EXCERPT">
````go
g := w.Group("/v1", middleware.Auth())
g.GET("/models", web.BaseHandler(h.ModelList))
g.POST("/completion/accept", web.BindHandler(h.AcceptCompletion), active.Active("apikey"))
g.POST("/report", web.BindHandler(h.Report), active.Active("apikey"))
g.POST("/chat/completions", web.BaseHandler(h.ChatCompletion), active.Active("apikey"))
g.POST("/completions", web.BaseHandler(h.Completions), active.Active("apikey"))
g.POST("/embeddings", web.BaseHandler(h.Embeddings), active.Active("apikey"))
````
</augment_code_snippet>

**主要端点**:

| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| GET | `/v1/models` | 获取可用模型列表 | API Key |
| POST | `/v1/chat/completions` | 聊天补全 | API Key |
| POST | `/v1/completions` | 代码补全 | API Key |
| POST | `/v1/embeddings` | 向量嵌入 | API Key |
| POST | `/v1/completion/accept` | 接受补全 | API Key |
| POST | `/v1/report` | 使用报告 | API Key |

#### 聊天补全 API
```http
POST /v1/chat/completions
Content-Type: application/json
Authorization: Bearer sk-xxxxxxxxxxxxxxxx

{
  "model": "gpt-4",
  "messages": [
    {
      "role": "user",
      "content": "Hello, world!"
    }
  ],
  "stream": true,
  "max_tokens": 1000
}
```

**响应格式**:
```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-4",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! How can I help you today?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 9,
    "completion_tokens": 12,
    "total_tokens": 21
  }
}
```

### 2. 用户管理 API

#### 用户认证接口
**基础路径**: `/api/v1/user/`

<augment_code_snippet path="backend/internal/user/handler/v1/user.go" mode="EXCERPT">
````go
g := w.Group("/api/v1/user")
g.GET("/oauth/signup-or-in", web.BindHandler(u.OAuthSignUpOrIn))
g.GET("/oauth/callback", web.BindHandler(u.OAuthCallback))
g.POST("/register", web.BindHandler(u.Register))
g.POST("/login", web.BindHandler(u.Login))
````
</augment_code_snippet>

**主要端点**:

| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| POST | `/api/v1/user/register` | 用户注册 | 无 |
| POST | `/api/v1/user/login` | 用户登录 | 无 |
| GET | `/api/v1/user/profile` | 获取用户信息 | Session |
| PUT | `/api/v1/user/profile` | 更新用户信息 | Session |
| POST | `/api/v1/user/logout` | 用户登出 | Session |

#### 用户注册 API
```http
POST /api/v1/user/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "secure_password",
  "invite_code": "INVITE123"
}
```

**响应格式**:
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "uuid-string",
    "username": "john_doe",
    "email": "john@example.com",
    "status": "active",
    "created_at": 1677652288
  }
}
```

### 3. 模型管理 API

#### 模型配置接口
**基础路径**: `/api/v1/model/`

<augment_code_snippet path="backend/internal/model/handler/http/v1/model.go" mode="EXCERPT">
````go
g := w.Group("/api/v1/model")
g.Use(auth.Auth(), active.Active("admin"), readonly.Guard())

g.GET("", web.BaseHandler(m.List))
g.GET("/provider/supported", web.BindHandler(m.GetProviderModelList))
g.GET("/token-usage", web.BindHandler(m.GetTokenUsage))
g.GET("/my", web.BindHandler(m.MyModelList))
g.POST("", web.BindHandler(m.Create))
g.POST("/check", web.BindHandler(m.Check))
g.PUT("", web.BindHandler(m.Update))
g.DELETE("", web.BaseHandler(m.Delete))
````
</augment_code_snippet>

**主要端点**:

| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| GET | `/api/v1/model` | 获取模型列表 | Admin |
| POST | `/api/v1/model` | 创建模型配置 | Admin |
| PUT | `/api/v1/model` | 更新模型配置 | Admin |
| DELETE | `/api/v1/model` | 删除模型配置 | Admin |
| POST | `/api/v1/model/check` | 检查模型连接 | Admin |

#### 创建模型 API
```http
POST /api/v1/model
Content-Type: application/json
Cookie: session=xxx

{
  "model_name": "gpt-4",
  "model_type": "llm",
  "api_base": "https://api.openai.com/v1",
  "api_key": "sk-xxxxxxxxxxxxxxxx",
  "provider": "OpenAI",
  "param": {
    "max_tokens": 4000,
    "context_window": 8192,
    "r1_enabled": false
  }
}
```

### 4. 计费管理 API

#### 计费统计接口
**基础路径**: `/api/v1/billing/`

<augment_code_snippet path="backend/internal/billing/handler/http/v1/billing.go" mode="EXCERPT">
````go
g := w.Group("/api/v1/billing")
g.Use(auth.Auth(), active.Active("admin"))

g.GET("/chat/record", web.BindHandler(b.ListChatRecord, web.WithPage()))
g.GET("/completion/record", web.BindHandler(b.ListCompletionRecord, web.WithPage()))
g.GET("/completion/info", web.BaseHandler(b.CompletionInfo))
g.GET("/chat/info", web.BaseHandler(b.ChatInfo))
````
</augment_code_snippet>

**主要端点**:

| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| GET | `/api/v1/billing/chat/record` | 聊天记录 | Admin |
| GET | `/api/v1/billing/completion/record` | 补全记录 | Admin |
| GET | `/api/v1/billing/chat/info` | 聊天统计信息 | Admin |
| GET | `/api/v1/billing/completion/info` | 补全统计信息 | Admin |

## 统一响应格式

### 成功响应
```json
{
  "code": 0,
  "message": "success",
  "data": {
    // 具体数据
  }
}
```

### 错误响应
```json
{
  "code": 400,
  "message": "Bad Request",
  "data": {
    "error": "详细错误信息"
  }
}
```

### 分页响应
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [...],
    "total": 100,
    "page": 1,
    "size": 20,
    "pages": 5
  }
}
```

## 错误处理机制

### 错误码定义

<augment_code_snippet path="backend/errcode/errcode.go" mode="EXCERPT">
````go
var (
    ErrPermission          = web.NewBadRequestErr("err-permission")
    ErrUserNotFound        = web.NewBadRequestErr("err-user-not-found")
    ErrUserLock            = web.NewBadRequestErr("err-user-lock")
    ErrPassword            = web.NewBadRequestErr("err-password")
    ErrInviteCodeInvalid   = web.NewBadRequestErr("err-invite-code-invalid")
    ErrEmailInvalid        = web.NewBadRequestErr("err-email-invalid")
    // ...
)
````
</augment_code_snippet>

### 国际化错误消息

<augment_code_snippet path="backend/errcode/locale.zh.toml" mode="EXCERPT">
````toml
[err-permission]
other = "无权操作"

[err-user-not-found]
other = "用户不存在"

[err-user-lock]
other = "用户已锁定"
````
</augment_code_snippet>

### HTTP 状态码映射

| 状态码 | 含义 | 使用场景 |
|--------|------|----------|
| 200 | OK | 请求成功 |
| 400 | Bad Request | 请求参数错误 |
| 401 | Unauthorized | 认证失败 |
| 403 | Forbidden | 权限不足 |
| 404 | Not Found | 资源不存在 |
| 429 | Too Many Requests | 请求频率限制 |
| 500 | Internal Server Error | 服务器内部错误 |

## API 安全设计

### 1. 认证安全
- **API Key 管理**: 支持密钥轮换和撤销
- **Session 安全**: HttpOnly Cookie，防止 XSS
- **Token 过期**: 合理的过期时间设置

### 2. 请求安全
- **HTTPS 强制**: 生产环境强制 HTTPS
- **CORS 配置**: 严格的跨域资源共享配置
- **请求验证**: 严格的参数验证和类型检查

### 3. 频率限制
- **API 限流**: 基于用户和 IP 的请求频率限制
- **配额管理**: Token 使用配额控制
- **异常检测**: 异常请求模式检测

## API 监控和日志

### 1. 请求日志
- **访问日志**: 记录所有 API 请求
- **错误日志**: 详细的错误信息记录
- **性能日志**: 请求响应时间统计

### 2. 监控指标
- **QPS**: 每秒请求数
- **响应时间**: 平均响应时间和 P99
- **错误率**: 各种错误的发生率
- **用户活跃度**: API 使用情况统计

### 3. 告警机制
- **错误率告警**: 错误率超过阈值告警
- **响应时间告警**: 响应时间异常告警
- **配额告警**: 用户配额使用告警

## API 文档和测试

### 1. Swagger 文档
- **自动生成**: 基于代码注释自动生成
- **在线调试**: 支持在线 API 调试
- **版本管理**: 支持多版本文档

### 2. API 测试
- **单元测试**: Handler 层单元测试
- **集成测试**: 完整的 API 集成测试
- **性能测试**: API 性能基准测试

### 3. 客户端 SDK
- **Go SDK**: 官方 Go 客户端
- **TypeScript SDK**: 前端 TypeScript 客户端
- **Python SDK**: Python 客户端（计划中）

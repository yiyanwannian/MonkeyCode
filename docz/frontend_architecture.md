# MonkeyCode 前端架构设计

## 架构概述

MonkeyCode 前端采用现代化的 React 18+ 架构，使用 TypeScript 进行类型安全开发，通过 Vite 构建工具实现快速开发和部署。整体架构遵循组件化、模块化的设计原则。

## 技术栈详解

### 核心框架
- **React 19**: 最新的 React 框架，支持 Concurrent Features
- **TypeScript 5.8+**: 类型安全的 JavaScript 超集
- **Vite 6.3+**: 现代化前端构建工具，支持 HMR 和快速构建

### UI 框架与组件
- **Material-UI (@mui)**: Google Material Design 组件库
- **@c-x/ui**: 自定义组件库，提供业务特定组件
- **Emotion**: CSS-in-JS 样式库，支持主题化
- **Monaco Editor**: VS Code 同款代码编辑器

### 状态管理与数据
- **React Context**: 全局状态管理（用户认证、模型配置）
- **ahooks**: React Hooks 工具库，提供常用 Hooks
- **react-hook-form**: 高性能表单管理库
- **axios**: HTTP 客户端，用于 API 调用

### 路由与导航
- **react-router-dom v7**: 声明式路由管理
- **动态路由**: 支持参数化路由和嵌套路由

## 项目结构分析

### 目录结构
<augment_code_snippet path="ui/README.md" mode="EXCERPT">
````
ui/
├── src/
│   ├── api/                    # API请求层
│   ├── assets/                # 静态资源
│   ├── components/            # 公共组件
│   ├── layouts/               # 布局组件
│   ├── pages/                 # 页面组件
│   ├── utils/                 # 工具函数
│   ├── router.tsx             # 路由配置
│   └── theme.ts               # 主题配置
````
</augment_code_snippet>

### 分层架构设计

```mermaid
graph TB
    subgraph "表现层 (Presentation Layer)"
        A[页面组件 Pages]
        B[布局组件 Layouts]
        C[公共组件 Components]
    end
    
    subgraph "业务逻辑层 (Business Logic Layer)"
        D[自定义 Hooks]
        E[状态管理 Context]
        F[工具函数 Utils]
    end
    
    subgraph "数据访问层 (Data Access Layer)"
        G[API 客户端]
        H[HTTP 拦截器]
        I[类型定义]
    end
    
    subgraph "基础设施层 (Infrastructure Layer)"
        J[路由配置]
        K[主题配置]
        L[构建配置]
    end
    
    A --> D
    A --> E
    B --> C
    C --> D
    D --> G
    E --> G
    F --> G
    G --> H
    G --> I
    
    A --> J
    B --> K
    C --> K
```

## 核心模块详解

### 1. 应用入口与初始化

**位置**: `ui/src/main.tsx`

<augment_code_snippet path="ui/src/main.tsx" mode="EXCERPT">
````tsx
const App = () => {
  const [user, setUser] = useState<DomainUser | DomainAdminUser | null>(null);
  const [loading, setLoading] = useState(true);
  const [modelLoading, setModelLoading] = useState(true);
  const [coderModel, setCoderModel] = useState<DomainModel[]>([]);
  const [llmModel, setLlmModel] = useState<DomainModel[]>([]);
  const [isConfigModel, setIsConfigModel] = useState(false);
````
</augment_code_snippet>

**功能特性**:
- 全局状态初始化
- 用户认证状态管理
- 模型配置加载
- 主题提供者配置
- Monaco Editor 环境配置

### 2. 路由系统设计

**位置**: `ui/src/router.tsx`

<augment_code_snippet path="ui/src/router.tsx" mode="EXCERPT">
````tsx
const routerConfig = [
  {
    path: '/',
    element: <MainLayout />,
    children: [
      { path: 'dashboard/:tab?/:id?', element: <Dashboard /> },
      { path: 'chat', element: <Chat /> },
      { path: 'completion', element: <Completion /> },
      { path: 'model', element: <Model /> },
      // ... 其他路由
    ],
  },
  {
    path: '/user',
    element: <MainLayout />,
    children: [
      { path: 'dashboard', element: <UserDashboard /> },
      { path: 'chat', element: <UserChat /> },
      // ... 用户路由
    ],
  },
];
````
</augment_code_snippet>

**路由特性**:
- **嵌套路由**: 支持多层级路由结构
- **动态路由**: 支持参数化路由 (`/:tab?/:id?`)
- **懒加载**: 所有页面组件支持代码分割
- **权限路由**: 区分管理员和普通用户路由

### 3. 状态管理系统

**位置**: `ui/src/context/index.tsx`

<augment_code_snippet path="ui/src/context/index.tsx" mode="EXCERPT">
````tsx
export const AuthContext = createContext<
  [
    DomainUser | DomainAdminUser | null,
    {
      loading: boolean;
      setUser: (user: DomainUser | DomainAdminUser) => void;
      refreshUser: () => void;
    }
  ]
>([...]);

export const CommonContext = createContext<{
  coderModel: DomainModel[];
  llmModel: DomainModel[];
  isConfigModel: boolean;
  modelLoading: boolean;
  refreshModel: () => void;
}>({...});
````
</augment_code_snippet>

**状态管理特性**:
- **AuthContext**: 用户认证状态管理
- **CommonContext**: 全局通用状态（模型配置等）
- **类型安全**: 完整的 TypeScript 类型定义
- **状态更新**: 提供状态更新和刷新方法

### 4. API 客户端设计

**位置**: `ui/src/api/httpClient.ts`

<augment_code_snippet path="ui/src/api/httpClient.ts" mode="EXCERPT">
````tsx
export class HttpClient<SecurityDataType = unknown> {
  public instance: AxiosInstance;
  private securityData: SecurityDataType | null = null;
  private securityWorker?: ApiConfig<SecurityDataType>["securityWorker"];
  private secure?: boolean;
  private format?: ResponseType;

  constructor({
    securityWorker,
    secure,
    format,
    ...axiosConfig
  }: ApiConfig<SecurityDataType> = {}) {
    this.instance = axios.create({
      withCredentials: true,
      ...axiosConfig,
      baseURL: axiosConfig.baseURL || "",
    });
  }
````
</augment_code_snippet>

**API 特性**:
- **类型安全**: 完整的 TypeScript 类型定义
- **拦截器**: 请求和响应拦截处理
- **错误处理**: 统一的错误处理机制
- **认证支持**: 自动处理认证 Token
- **Cookie 支持**: 支持 Cookie 认证

### 5. 页面组件架构

#### 仪表板页面
**位置**: `ui/src/pages/dashboard/index.tsx`

<augment_code_snippet path="ui/src/pages/dashboard/index.tsx" mode="EXCERPT">
````tsx
const Dashboard = () => {
  const navigate = useNavigate();
  const { tab, id } = useParams();
  const [tabValue, setTabValue] = useState(tab || 'global');
  const [memberData, setMemberData] = useState<DomainUser | null>(null);
  const [timeRange, setTimeRange] = useState<TimeRange>('24h');

  const { data: userData, refresh } = useRequest(
    () => getListUser({ page: 1, size: 99999 }),
    {
      manual: true,
      onSuccess: (res) => {
        // 处理用户数据
      },
    }
  );
````
</augment_code_snippet>

**页面特性**:
- **Hooks 使用**: 使用 ahooks 进行数据请求
- **路由参数**: 支持动态路由参数
- **状态管理**: 本地状态和全局状态结合
- **数据可视化**: 集成 ECharts 图表组件

## 组件设计模式

### 1. 高阶组件 (HOC)
- **LazyLoadable**: 懒加载组件包装器
- **WithAuth**: 认证组件包装器
- **WithPermission**: 权限控制组件包装器

### 2. 自定义 Hooks
- **useAuth**: 用户认证状态管理
- **useModel**: 模型配置管理
- **useRequest**: 数据请求管理（基于 ahooks）

### 3. 复合组件
- **CusTabs**: 自定义标签页组件
- **DataTable**: 数据表格组件
- **ChartContainer**: 图表容器组件

## 主题系统设计

**位置**: `ui/src/theme.ts`

```typescript
export const lightTheme = createTheme({
  palette: {
    mode: 'light',
    primary: {
      main: '#1976d2',
    },
    secondary: {
      main: '#dc004e',
    },
  },
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
  },
  components: {
    // 组件样式覆盖
  },
});
```

**主题特性**:
- **Material-UI 主题**: 基于 Material Design
- **自定义调色板**: 品牌色彩定制
- **组件样式覆盖**: 全局组件样式定制
- **响应式设计**: 支持多设备适配

## 性能优化策略

### 1. 代码分割
- **路由级分割**: 每个页面独立打包
- **组件级分割**: 大型组件按需加载
- **第三方库分割**: 独立的 vendor chunk

### 2. 缓存策略
- **HTTP 缓存**: API 响应缓存
- **组件缓存**: React.memo 优化重渲染
- **状态缓存**: Context 状态持久化

### 3. 资源优化
- **图片优化**: WebP 格式支持
- **字体优化**: 字体子集化
- **CSS 优化**: 样式提取和压缩

## 开发工具集成

### 1. 开发环境
- **Vite HMR**: 热模块替换
- **TypeScript**: 类型检查
- **ESLint**: 代码质量检查
- **Prettier**: 代码格式化

### 2. 调试工具
- **React DevTools**: 组件调试
- **Redux DevTools**: 状态调试（如果使用）
- **Network 面板**: API 调试

### 3. 构建优化
- **Tree Shaking**: 死代码消除
- **压缩优化**: 代码和资源压缩
- **Bundle 分析**: 打包体积分析

## 安全考虑

### 1. XSS 防护
- **内容转义**: 用户输入内容转义
- **CSP 策略**: 内容安全策略
- **DOM 净化**: 危险 HTML 过滤

### 2. CSRF 防护
- **Token 验证**: CSRF Token 验证
- **SameSite Cookie**: Cookie 安全策略
- **Referer 检查**: 请求来源验证

### 3. 数据安全
- **敏感数据加密**: 本地存储加密
- **HTTPS 强制**: 强制 HTTPS 传输
- **Token 管理**: 安全的 Token 存储和刷新

## 测试策略

### 1. 单元测试
- **组件测试**: React Testing Library
- **工具函数测试**: Jest
- **Hook 测试**: @testing-library/react-hooks

### 2. 集成测试
- **API 集成测试**: Mock Service Worker
- **路由测试**: React Router 测试
- **状态管理测试**: Context 测试

### 3. E2E 测试
- **用户流程测试**: Cypress/Playwright
- **跨浏览器测试**: 多浏览器兼容性
- **性能测试**: Lighthouse 集成

## 部署和运维

### 1. 构建配置
- **环境变量**: 多环境配置
- **构建优化**: 生产环境优化
- **静态资源**: CDN 部署策略

### 2. 监控和分析
- **错误监控**: Sentry 集成
- **性能监控**: Web Vitals 监控
- **用户行为分析**: 埋点统计

### 3. 持续集成
- **自动化构建**: CI/CD 流水线
- **代码质量检查**: 自动化测试
- **部署策略**: 蓝绿部署/滚动部署

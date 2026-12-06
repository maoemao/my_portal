# Portal系统代码阅读指南

## 一、项目概述

本项目是一个基于 Next.js 15 的统一认证门户系统，采用前后端一体架构，包含用户认证、子系统管理、OAuth2.0 授权等核心功能。

**技术栈：**
- **框架**: Next.js 15 (App Router)
- **语言**: TypeScript
- **UI**: Ant Design 5.x
- **数据库**: PostgreSQL + Prisma ORM
- **状态管理**: TanStack React Query
- **微前端**: qiankun
- **认证**: JWT + OAuth2.0

---

## 二、项目结构

```
my_portal/
├── app/                              # Next.js应用目录
│   ├── (auth)/                       # 认证页面（公共访问）
│   │   ├── login/page.tsx            # 登录页
│   │   ├── register/page.tsx         # 注册页
│   │   └── layout.tsx                # 认证页面布局
│   ├── (dashboard)/                  # 主应用页面（需登录）
│   │   ├── page.tsx                  # 首页-子系统列表
│   │   ├── systems/page.tsx          # 子系统管理
│   │   ├── oauth-clients/page.tsx    # OAuth客户端管理
│   │   ├── profile/page.tsx          # 个人中心
│   │   ├── app/[systemCode]/page.tsx # 微应用容器
│   │   └── layout.tsx                # 主布局（侧边栏+qiankun）
│   ├── api/                          # API路由
│   │   ├── auth/                     # 用户认证API
│   │   │   ├── login/route.ts        # 登录接口
│   │   │   ├── register/route.ts     # 注册接口
│   │   │   ├── logout/route.ts       # 登出接口
│   │   │   └── session/route.ts      # 获取会话接口
│   │   ├── oauth/                    # OAuth2.0 API
│   │   │   ├── authorize/route.ts    # 授权入口
│   │   │   ├── token/route.ts        # 获取Token
│   │   │   ├── userinfo/route.ts     # 用户信息
│   │   │   ├── logout/route.ts       # OAuth登出
│   │   │   └── clients/              # 客户端管理
│   │   ├── systems/                  # 子系统管理API
│   │   ├── tokens/                   # Token管理API
│   │   └── users/                    # 用户管理API
│   ├── docs/page.tsx                 # Swagger文档页面
│   ├── layout.tsx                    # 根布局
│   ├── providers.tsx                 # React Query Provider
│   └── globals.css                   # 全局样式
├── lib/                              # 核心工具库
│   ├── auth.ts                       # 会话验证
│   ├── jwt.ts                        # JWT工具
│   ├── oauth.ts                      # OAuth核心逻辑
│   ├── prisma.ts                     # Prisma客户端
│   ├── qiankun.ts                    # qiankun配置
│   └── swagger.ts                    # Swagger配置
├── prisma/                           # 数据库模型
│   └── schema.prisma                 # Prisma Schema
├── scripts/                          # 脚本
│   ├── init-admin.ts                 # 初始化管理员（开发环境）
│   ├── init-admin.js                 # 初始化管理员（Docker）
│   └── start.sh                      # Docker启动脚本
├── middleware.ts                     # 路由中间件
├── next.config.ts                    # Next.js配置
├── package.json                      # 依赖配置
└── tsconfig.json                     # TypeScript配置
```

---

## 三、推荐阅读顺序

### 第一阶段：数据模型（理解数据结构）

**文件**: [prisma/schema.prisma](../prisma/schema.prisma)

这是理解系统的起点，包含以下核心实体：

| 模型 | 说明 | 关键字段 |
|------|------|----------|
| **User** | 用户实体 | id, email, password, name, role, status |
| **System** | 子系统实体 | id, name, code, url, isActive |
| **Token** | 子系统Token | userId, systemId, token, expiresAt |
| **OAuthClient** | OAuth客户端 | clientId, clientSecret, redirectUris, scopes |
| **OAuthCode** | 授权码 | code, clientId, userId, expiresAt, used |
| **OAuthToken** | OAuth令牌 | accessToken, refreshToken, clientId, userId |

**关键关系**:
- User ↔ System: 多对多关系（用户可访问多个子系统）
- OAuthClient ↔ OAuthCode: 一对多关系
- OAuthClient ↔ OAuthToken: 一对多关系
- User ↔ OAuthToken: 一对多关系

---

### 第二阶段：认证核心（理解安全机制）

#### 2.1 JWT工具

**文件**: [lib/jwt.ts](../lib/jwt.ts)

提供JWT的生成和验证功能：
- `signToken(payload)`: 生成JWT令牌
- `verifyToken(token)`: 验证并解码JWT
- `decodeToken(token)`: 解码JWT（不验证签名）

#### 2.2 会话验证

**文件**: [lib/auth.ts](../lib/auth.ts)

从Cookie中提取并验证用户会话：
- `verifySession(cookie)`: 解析Cookie中的JWT，返回用户信息

#### 2.3 路由中间件

**文件**: [middleware.ts](../middleware.ts)

实现路由级别的访问控制：
- 未登录用户访问受保护路由 → 重定向到/login
- 已登录用户访问登录页 → 重定向到/

**匹配规则**: 排除 `api/`, `_next/static/`, `_next/image/`, `favicon.ico`

---

### 第三阶段：API接口（理解业务逻辑）

#### 3.1 用户认证API

**登录**: [app/api/auth/login/route.ts](../app/api/auth/login/route.ts)

流程：
1. 接收 email/password
2. 查询用户并验证密码（bcrypt.compare）
3. 生成JWT并设置Cookie
4. 返回登录成功

**注册**: [app/api/auth/register/route.ts](../app/api/auth/register/route.ts)

流程：
1. 接收 email/password/name
2. 检查邮箱是否已存在
3. 加密密码（bcrypt.hash）
4. 创建用户记录

#### 3.2 OAuth2.0 API

**授权入口**: [app/api/oauth/authorize/route.ts](../app/api/oauth/authorize/route.ts)

流程：
1. 验证 client_id, redirect_uri, response_type
2. 检查用户是否登录
3. 未登录 → 重定向到/login（带redirect参数）
4. 已登录 → 生成授权码 → 重定向到回调地址

**Token获取**: [app/api/oauth/token/route.ts](../app/api/oauth/token/route.ts)

支持两种模式：
- `authorization_code`: 用授权码换取Token
- `refresh_token`: 用refresh_token刷新access_token

**用户信息**: [app/api/oauth/userinfo/route.ts](../app/api/oauth/userinfo/route.ts)

流程：
1. 从Authorization头提取Bearer Token
2. 验证Token有效性
3. 查询用户信息并返回

#### 3.3 子系统API

**文件**: [app/api/systems/route.ts](../app/api/systems/route.ts)

提供子系统的CRUD操作，包含权限检查（仅ADMIN可管理）。

#### 3.4 Token管理API

**文件**: [app/api/tokens/validate/route.ts](../app/api/tokens/validate/route.ts)

验证Portal系统生成的Token，返回用户信息。

---

### 第四阶段：前端页面（理解UI交互）

#### 4.1 布局组件

**主布局**: [app/(dashboard)/layout.tsx](../app/(dashboard)/layout.tsx)

包含：
- 侧边栏导航（动态生成菜单）
- 顶部导航（用户信息、退出登录）
- qiankun微前端容器初始化
- 用户信息获取（服务端组件）

#### 4.2 首页

**文件**: [app/(dashboard)/page.tsx](../app/(dashboard)/page.tsx)

展示子系统列表，支持点击进入子系统。

#### 4.3 子系统管理

**文件**: [app/(dashboard)/systems/page.tsx](../app/(dashboard)/systems/page.tsx)

管理员页面，支持子系统的创建、编辑、删除。

#### 4.4 OAuth客户端管理

**文件**: [app/(dashboard)/oauth-clients/page.tsx](../app/(dashboard)/oauth-clients/page.tsx)

管理员页面，管理OAuth客户端注册信息。

---

### 第五阶段：OAuth核心逻辑

**文件**: [lib/oauth.ts](../lib/oauth.ts)

包含完整的OAuth2.0授权码模式实现：

| 函数 | 功能 |
|------|------|
| `generateClientId()` | 生成客户端ID |
| `generateClientSecret()` | 生成客户端密钥 |
| `generateAuthorizationCode()` | 生成授权码 |
| `generateAccessToken()` | 生成访问令牌 |
| `validateClient()` | 验证客户端凭证 |
| `validateAuthorizationCode()` | 验证授权码 |
| `createToken()` | 创建Token记录 |
| `validateAccessToken()` | 验证访问令牌 |
| `refreshToken()` | 刷新Token |
| `revokeToken()` | 撤销Token |

---

## 四、核心数据流

### 4.1 用户登录流程

```
用户提交登录表单
    ↓
POST /api/auth/login
    ↓
验证用户密码（bcrypt）
    ↓
生成JWT（包含userId, email, role）
    ↓
设置Cookie: next-auth.session-token
    ↓
返回登录成功
    ↓
middleware.ts验证Cookie
    ↓
重定向到首页
```

### 4.2 OAuth2.0授权流程

```
外部应用重定向到 /api/oauth/authorize
    ↓
验证客户端信息
    ↓
检查用户登录状态
    ├── 未登录 → 重定向到/login
    └── 已登录 → 生成授权码
    ↓
重定向到回调地址（带code参数）
    ↓
外部应用POST /api/oauth/token
    ↓
验证授权码和客户端凭证
    ↓
生成access_token和refresh_token
    ↓
返回Token信息
    ↓
外部应用GET /api/oauth/userinfo
    ↓
验证access_token
    ↓
返回用户信息
```

### 4.3 子系统访问流程

```
用户点击子系统卡片
    ↓
跳转到 /app/{systemCode}
    ↓
qiankun加载子系统应用
    ↓
传递props（token, userInfo）
    ↓
子系统验证Token（调用 /api/tokens/validate）
    ↓
子系统建立本地会话
```

---

## 五、关键设计决策

### 5.1 认证方案选择

**为什么不用NextAuth.js？**
- NextAuth在Edge Runtime中存在动态代码评估限制
- 自定义JWT方案更灵活，便于集成OAuth2.0
- 便于控制Cookie策略和Token生命周期

### 5.2 微前端架构

**为什么选择qiankun？**
- 支持多种技术栈（React/Vue/Angular等）
- 子系统可独立部署、独立升级
- 提供全局状态共享机制
- 支持样式隔离和JS沙箱

### 5.3 数据库选择

**为什么从SQLite迁移到PostgreSQL？**
- SQLite不支持枚举类型
- PostgreSQL支持更丰富的查询功能
- 更适合生产环境部署
- Docker部署更方便

---

## 六、代码风格约定

### 6.1 命名规范

| 类型 | 规则 | 示例 |
|------|------|------|
| 文件 | 小写+连字符 | `route.ts`, `oauth-clients` |
| 函数 | 驼峰式 | `verifySession`, `createToken` |
| 类/接口 | 大驼峰 | `Session`, `OAuthClientData` |
| 常量 | 大写+下划线 | `NEXTAUTH_SECRET`, `PORT` |

### 6.2 API设计规范

- 使用RESTful风格
- 路径使用小写+连字符
- 查询参数使用驼峰式
- 请求体使用JSON格式
- 响应包含统一的错误格式

### 6.3 错误处理

- API返回统一的错误格式：`{ error: string }`
- 使用合适的HTTP状态码（400/401/403/404/500）
- 前端使用React Query的error状态处理

---

## 七、扩展开发指南

### 7.1 添加新页面

1. 在 `app/(dashboard)/` 下创建新目录
2. 创建 `page.tsx` 文件
3. 在 `layout.tsx` 中添加菜单项

### 7.2 添加新API

1. 在 `app/api/` 下创建新目录
2. 创建 `route.ts` 文件
3. 实现GET/POST/PUT/DELETE方法
4. 添加权限检查（如需）

### 7.3 添加新数据库模型

1. 在 `prisma/schema.prisma` 中添加模型
2. 运行 `npx prisma migrate dev`
3. 运行 `npx prisma generate`

### 7.4 添加新OAuth权限范围

1. 在 `lib/oauth.ts` 中修改默认权限
2. 在用户信息接口中添加对应字段

---

## 八、调试技巧

### 8.1 查看数据库

```bash
npx prisma studio
```

### 8.2 查看API文档

访问 `/docs` 页面查看Swagger文档

### 8.3 查看日志

```bash
npm run dev
# 或
docker-compose logs app
```

### 8.4 测试OAuth流程

使用curl测试：

```bash
# 1. 获取授权码（浏览器访问）
# http://localhost:3000/api/oauth/authorize?client_id=xxx&redirect_uri=xxx&response_type=code

# 2. 换取Token
curl -X POST http://localhost:3000/api/oauth/token \
  -H "Content-Type: application/json" \
  -d '{"client_id":"xxx","client_secret":"xxx","code":"xxx","grant_type":"authorization_code","redirect_uri":"xxx"}'

# 3. 获取用户信息
curl http://localhost:3000/api/oauth/userinfo \
  -H "Authorization: Bearer xxx"
```

---

## 九、常见问题

### Q1: 如何添加新的子系统？

1. 管理员登录 → 进入「子系统管理」
2. 点击「创建」→ 填写名称、编码、URL
3. 在首页即可看到新子系统

### Q2: 如何集成外部应用？

参考 [external_app_integration.md](external_app_integration.md)

### Q3: 如何修改用户角色？

通过API或Prisma Studio修改User表的role字段。

### Q4: Token过期怎么办？

- Portal会话Token：重新登录
- OAuth access_token：使用refresh_token刷新
- 子系统Token：重新获取

---

## 十、参考资料

| 文档 | 路径 |
|------|------|
| 外部应用集成指南 | [external_app_integration.md](external_app_integration.md) |
| 技术方案文档 | [../.trae/documents/portal_system_plan.md](../.trae/documents/portal_system_plan.md) |
| API文档 | `/docs` 页面 |

---

## 十一、快速索引

| 功能 | 文件路径 |
|------|----------|
| 登录逻辑 | `app/api/auth/login/route.ts` |
| 会话验证 | `lib/auth.ts` |
| 路由保护 | `middleware.ts` |
| OAuth授权 | `app/api/oauth/authorize/route.ts` |
| OAuth Token | `app/api/oauth/token/route.ts` |
| 用户信息 | `app/api/oauth/userinfo/route.ts` |
| 子系统管理 | `app/api/systems/route.ts` |
| 数据库模型 | `prisma/schema.prisma` |
| qiankun配置 | `lib/qiankun.ts` |

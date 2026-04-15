---
name: "前端工程化-基础规范"
description: "前端工程化通用基础规范。涵盖代码风格、命名规范、TypeScript基础、Git工作流等。所有前端项目都应遵循的基础规范，与框架无关。"
layer: "基础层"
---

# 前端工程化基础规范

## 定位

这是最底层的基础规范，**所有前端项目**（无论 Vue、React 还是其他框架）都应遵循。

## 适用范围

- Vue 项目
- React 项目
- 纯 TypeScript 项目
- 任何前端技术栈

---

## 一、代码风格规范

### 1.1 命名规范

| 类型 | 规范 | 示例 | 说明 |
|------|------|------|------|
| **变量/函数** | camelCase | `userName`, `fetchData` | 小驼峰 |
| **类/接口/类型** | PascalCase | `UserInfo`, `ProjectType` | 大驼峰 |
| **常量** | UPPER_SNAKE_CASE | `MAX_PAGE_SIZE`, `API_BASE_URL` | 全大写下划线 |
| **文件/文件夹** | camelCase / kebab-case | `userUtils.ts`, `api-service` | 小写，连字符或驼峰 |
| **组件文件** | PascalCase | `UserCard.vue`, `Button.tsx` | 大驼峰 |
| **布尔变量** | is/has/can + 名词 | `isLoading`, `hasMore` | 语义明确 |
| **事件处理** | handle + 动作 | `handleSubmit`, `handleClick` | 动词开头 |
| **获取数据** | fetch/get + 名词 | `fetchUsers`, `getList` | 动词开头 |

### 1.2 注释规范

```typescript
// ✅ 好的注释 - 解释为什么，而不是做什么
// 使用防抖避免频繁请求API
const debouncedSearch = debounce(search, 300)

// ❌ 不好的注释 - 重复代码 obvious 的内容
// 设置用户名为张三
user.name = '张三'

// ✅ JSDoc 注释 - 函数、类、复杂类型
/**
 * 获取项目列表
 * @param params 查询参数
 * @returns 分页结果
 * @throws {NetworkError} 网络请求失败时抛出
 */
async function fetchProjects(params: QueryParams): Promise<PageResult> {
  // ...
}

// ✅ 复杂逻辑的注释
// 计算折扣价格：
// 1. VIP用户享受 8 折
// 2. 促销期间额外 9 折
// 3. 最终价格不能低于成本价
function calculateDiscountPrice(user: User, product: Product): number {
  // ...
}
```

### 1.3 代码组织顺序

```typescript
// 文件内的代码组织顺序（从上到下）

// 1. 文件头注释（可选）
/**
 * @file 用户管理模块
 * @description 处理用户的增删改查操作
 */

// 2. 导入语句 - 按类型分组，每组之间空一行
// 2.1 类型导入
import type { User, UserQuery } from './types'

// 2.2 第三方库
import axios from 'axios'
import dayjs from 'dayjs'

// 2.3 本地模块
import { API_BASE_URL } from './config'
import { formatDate } from './utils'

// 3. 常量定义
const MAX_RETRY = 3
const DEFAULT_PAGE_SIZE = 10

// 4. 类型定义（如果没有单独的类型文件）
interface FetchOptions {
  retry?: number
  timeout?: number
}

// 5. 函数/类定义
export async function fetchUserList(query: UserQuery): Promise<User[]> {
  // ...
}

// 6. 默认导出（如果有）
export default fetchUserList
```

---

## 二、样式架构规范

### 2.1 核心原则

**样式必须分离到独立文件，确保组件隔离，杜绝内联样式**

### 2.2 文件结构规范

```
src/
├── components/               # 组件
│   ├── Button/
│   │   ├── index.tsx / .vue  # 组件逻辑
│   │   └── style.scss        # 组件样式（独立文件）
│   └── Card/
│       ├── index.tsx / .vue
│       └── style.scss
├── pages/                    # 页面
│   ├── Home/
│   │   ├── index.tsx / .vue
│   │   └── style.scss
│   └── About/
│       ├── index.tsx / .vue
│       └── style.scss
└── styles/                   # 全局样式
    ├── variables.scss        # CSS变量
    ├── mixins.scss           # SCSS混入
    ├── global.scss           # 全局样式
    └── index.scss            # 样式入口
```

### 2.3 UI/UX 设计规范

**UI/UX 设计遵循 [ui-ux-pro-max](../ui-ux-pro-max/SKILL.md) 技能包的设计原则：**

- **视觉层次**: 使用对比度、大小、间距建立清晰的视觉层次
- **一致性**: 遵循设计系统，保持组件、颜色、间距的一致性
- **反馈**: 用户操作后提供即时视觉反馈（hover、active、loading 状态）
- **可访问性**: 确保颜色对比度符合 WCAG 标准，支持键盘导航
- **响应式**: 设计应适配不同屏幕尺寸，移动端优先

**设计原则优先级：**
1. 清晰性 - 用户能立即理解界面功能
2. 效率 - 减少用户操作步骤
3. 一致性 - 相同功能保持相同交互
4. 美观 - 在功能完善基础上追求视觉美感

### 2.4 BEM 命名规范

```scss
// Block - 块（独立组件）
.user-card {
  padding: 16px;
  border-radius: 8px;
  background: #fff;
}

// Element - 元素（块的子元素）
.user-card__header {
  display: flex;
  justify-content: space-between;
}

.user-card__avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
}

.user-card__name {
  font-size: 16px;
  font-weight: 600;
}

// Modifier - 修饰符（状态或变体）
.user-card--large {
  padding: 24px;
}

.user-card--highlight {
  border: 2px solid var(--color-primary);
}

.user-card__name--vip {
  color: var(--color-gold);
}
```

### 2.5 CSS 变量系统

```scss
// styles/variables.scss
:root {
  // 主题色
  --color-primary: #409eff;
  --color-success: #67c23a;
  --color-warning: #e6a23c;
  --color-danger: #f56c6c;
  --color-info: #909399;

  // 文字色
  --text-primary: #303133;
  --text-regular: #606266;
  --text-secondary: #909399;
  --text-placeholder: #c0c4cc;

  // 背景色
  --bg-base: #f5f7fa;
  --bg-white: #ffffff;
  --bg-overlay: rgba(0, 0, 0, 0.5);

  // 边框色
  --border-base: #dcdfe6;
  --border-light: #e4e7ed;
  --border-lighter: #ebeef5;

  // 间距系统（4px 基准）
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;

  // 圆角
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 9999px;

  // 阴影
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);

  // 过渡
  --transition-fast: 150ms ease;
  --transition-base: 250ms ease;
  --transition-slow: 350ms ease;
}

// 暗色主题
[data-theme="dark"] {
  --text-primary: #e0e0e0;
  --text-regular: #b0b0b0;
  --bg-base: #1a1a1a;
  --bg-white: #2a2a2a;
}
```

### 2.6 严格禁止内联样式

**❌ 禁止**

```html
<!-- HTML -->
<div style="color: red; font-size: 14px;">文本</div>

<!-- Vue -->
<div :style="{ color: textColor, marginTop: '10px' }">文本</div>

<!-- React -->
<div style={{ color: textColor, marginTop: 10 }}>文本</div>
```

**✅ 正确做法**

```scss
// style.scss
.text-danger {
  color: var(--color-danger);
}

.text-small {
  font-size: 14px;
}

.text-dynamic {
  color: var(--text-primary);
  margin-top: 10px;

  &.is-active {
    color: var(--color-primary);
  }
}
```

```html
<!-- HTML/Vue/React -->
<div class="text-danger text-small">文本</div>
<div class="text-dynamic" :class="{ 'is-active': isActive }">文本</div>
```

### 2.7 常用 SCSS Mixins

```scss
// styles/mixins.scss

// 文字省略
@mixin text-ellipsis {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

// 多行文字省略
@mixin text-ellipsis-multi($lines: 2) {
  display: -webkit-box;
  -webkit-line-clamp: $lines;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

// Flex 居中
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

// 绝对定位居中
@mixin absolute-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

// 响应式断点
@mixin respond-to($breakpoint) {
  @if $breakpoint == 'sm' {
    @media (min-width: 640px) { @content; }
  }
  @if $breakpoint == 'md' {
    @media (min-width: 768px) { @content; }
  }
  @if $breakpoint == 'lg' {
    @media (min-width: 1024px) { @content; }
  }
  @if $breakpoint == 'xl' {
    @media (min-width: 1280px) { @content; }
  }
}

// 滚动条样式
@mixin scrollbar($width: 6px) {
  &::-webkit-scrollbar {
    width: $width;
    height: $width;
  }

  &::-webkit-scrollbar-track {
    background: transparent;
  }

  &::-webkit-scrollbar-thumb {
    background: rgba(0, 0, 0, 0.2);
    border-radius: $width / 2;

    &:hover {
      background: rgba(0, 0, 0, 0.3);
    }
  }
}
```

---

## 三、TypeScript 基础规范

### 3.1 严格模式配置

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "strict": true,                    // 启用所有严格类型检查
    "noImplicitAny": true,             // 禁止隐式 any
    "strictNullChecks": true,          // 严格空检查
    "strictFunctionTypes": true,       // 严格函数类型
    "noUnusedLocals": true,            // 禁止未使用的变量
    "noUnusedParameters": true,        // 禁止未使用的参数
    "noImplicitReturns": true,         // 禁止隐式返回
    "noFallthroughCasesInSwitch": true, // 禁止 switch case 贯穿
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "preserve",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.tsx", "src/**/*.vue"]
}
```

### 3.2 类型定义规范

```typescript
// ✅ 明确标注类型（复杂类型必须）
const count = ref<number>(0)
const user = ref<User | null>(null)
const list = ref<Project[]>([])

// ✅ 接口定义使用完整 JSDoc
/**
 * 用户基础信息
 */
export interface User {
  /** 用户ID */
  id: number
  /** 用户名 */
  username: string
  /** 昵称（可选） */
  nickname?: string
  /** 邮箱 */
  email: string
  /** 创建时间 */
  createdAt: string
}

// ✅ 函数参数和返回值标注
async function fetchUser(id: number): Promise<User> {
  // ...
}

// ✅ 使用类型别名简化复杂类型
type UserId = string | number
type ApiResponse<T> = {
  code: number
  data: T
  message: string
}
```

### 3.3 类型 vs 接口

```typescript
// ✅ 对象形状定义 - 优先使用 interface
interface User {
  name: string
  age: number
}

// ✅ 联合类型、元组 - 使用 type
type Status = 'pending' | 'success' | 'error'
type Point = [number, number]

// ✅ 需要扩展时 - interface 更优
interface Admin extends User {
  permissions: string[]
}
```

---

## 四、Git 工作流规范

### 4.1 分支命名规范

```
主分支：main / master
开发分支：develop
功能分支：feature/user-authentication
修复分支：fix/login-error-123
发布分支：release/v1.2.0
热修复分支：hotfix/critical-bug
```

### 4.2 Commit Message 规范

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type 类型：**

| 类型 | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | 修复 bug |
| `docs` | 文档更新 |
| `style` | 代码格式（不影响功能） |
| `refactor` | 重构 |
| `perf` | 性能优化 |
| `test` | 测试相关 |
| `chore` | 构建/工具相关 |

**示例：**

```bash
feat(user): 添加用户登录功能

- 实现 JWT Token 认证
- 添加登录表单验证
- 集成第三方登录

Closes #123
```

### 4.3 代码审查清单（通用）

**功能完整性**
- [ ] 功能是否按需求实现？
- [ ] 边界条件是否处理？
- [ ] 错误处理是否完善？

**代码质量**
- [ ] 命名是否清晰语义化？
- [ ] 是否有重复代码？
- [ ] 函数是否单一职责？
- [ ] 注释是否必要且清晰？

**TypeScript**
- [ ] 类型是否完整定义？
- [ ] 是否避免了 `any`？
- [ ] 是否处理了 `null/undefined`？

**样式规范**
- [ ] 样式是否分离到独立文件？
- [ ] 是否使用了 BEM 命名？
- [ ] 是否杜绝了内联样式？

**性能**
- [ ] 是否有不必要的计算？
- [ ] 是否有内存泄漏风险？

---

## 五、目录结构通用规范

```
project/
├── public/                 # 静态资源（不经过构建）
│   ├── favicon.ico
│   └── robots.txt
├── src/
│   ├── api/               # API 接口
│   ├── assets/            # 静态资源（经过构建）
│   │   ├── images/
│   │   └── fonts/
│   ├── components/        # 公共组件
│   │   ├── common/        # 通用组件
│   │   └── business/      # 业务组件
│   ├── hooks/             # 自定义 Hooks / Composables
│   ├── stores/            # 状态管理
│   ├── styles/            # 全局样式
│   ├── types/             # TypeScript 类型
│   ├── utils/             # 工具函数
│   ├── views/ 或 pages/   # 页面
│   ├── App.tsx / App.vue  # 根组件
│   └── main.ts            # 入口文件
├── tests/                 # 测试文件
├── .eslintrc.js           # ESLint 配置
├── .prettierrc            # Prettier 配置
├── .gitignore             # Git 忽略
├── package.json           # 依赖
├── README.md              # 项目说明
└── tsconfig.json          # TypeScript 配置
```

---

## 六、与上层技能包的关系

```
基础层（本技能包）
    │
    ├── 代码风格规范
    ├── 样式架构规范
    ├── TypeScript 基础
    ├── Git 工作流
    └── 目录结构规范
    │
    ▼
构建期基础层
    │
    ├── Vite 通用配置
    ├── ESLint 通用配置
    └── 构建优化策略
    │
    ▼
框架特定层（Vue / React）
    │
    ├── 框架特定语法
    ├── 状态管理（Pinia / Zustand）
    └── 路由（Vue Router / React Router）
```

**使用方式：**

1. **所有前端项目**首先遵循本基础规范
2. **构建期**技能包补充构建工具和配置
3. **框架特定**技能包补充框架语法和最佳实践

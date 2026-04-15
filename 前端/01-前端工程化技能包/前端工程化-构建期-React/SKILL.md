---
name: "前端工程化-构建期-React"
description: "React + TypeScript + Zustand 构建期特定规范。涵盖 React 组件规范、Hooks 配置、Zustand 配置、React Router 配置、React 特定的 ESLint 规则等。在配置 React 项目构建环境时调用。"
layer: "构建期-框架特定"
dependencies: ["前端工程化-基础规范", "前端工程化-构建期-基础"]
---

# React 构建期特定规范

## 定位

这是 React 项目的**框架特定配置层**，在基础规范和构建期基础之上，补充 React 特定的语法、配置和最佳实践。

## 依赖

- **基础层**: [前端工程化-基础规范](../前端工程化-基础规范/SKILL.md)
- **构建期基础**: [前端工程化-构建期-基础](../前端工程化-构建期-基础/SKILL.md)

---

## 一、React 特定配置

### 1.1 完整 vite.config.ts

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { resolve } from 'path'

// 可选插件
import viteImagemin from 'vite-plugin-imagemin'       // 图片压缩
import compression from 'vite-plugin-compression'     // Gzip/Brotli

export default defineConfig({
  plugins: [
    react({
      // React 18 新 JSX 转换
      jsxRuntime: 'automatic',
      // 快速刷新
      fastRefresh: true
    }),
    viteImagemin(),
    compression({ algorithm: 'gzip' }),
    compression({ algorithm: 'brotliCompress' })
  ],

  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
      '@components': resolve(__dirname, 'src/components'),
      '@hooks': resolve(__dirname, 'src/hooks'),
      '@stores': resolve(__dirname, 'src/stores'),
      '@utils': resolve(__dirname, 'src/utils'),
      '@types': resolve(__dirname, 'src/types'),
      '@pages': resolve(__dirname, 'src/pages')
    }
  },

  server: {
    port: 3000,
    open: true,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true
      }
    }
  },

  build: {
    target: 'es2020',
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom', 'react-router-dom'],
          'ui-vendor': ['antd'],  // 或其他 UI 库
          'utils': ['axios', 'dayjs']
        }
      }
    }
  },

  css: {
    devSourcemap: true,
    preprocessorOptions: {
      scss: {
        additionalData: `
          @use "@/styles/variables.scss" as *;
          @use "@/styles/mixins.scss" as *;
        `
      }
    }
  },

  optimizeDeps: {
    include: ['react', 'react-dom', 'react-router-dom', 'zustand', 'antd']
  }
})
```

### 1.2 React 特定 TypeScript 配置

```json
// tsconfig.json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "jsx": "react-jsx",  // React 17+ 新 JSX 转换
    "types": ["react", "react-dom"]
  },
  "include": [
    "src/**/*.ts",
    "src/**/*.tsx"
  ],
  "exclude": ["node_modules", "dist"]
}
```

```typescript
// src/vite-env.d.ts
/// <reference types="vite/client" />

// 声明模块类型
declare module '*.scss' {
  const content: { [className: string]: string }
  export default content
}

declare module '*.css' {
  const content: { [className: string]: string }
  export default content
}

declare module '*.svg' {
  import type { FunctionComponent, SVGProps } from 'react'
  const ReactComponent: FunctionComponent<SVGProps<SVGSVGElement>>
  export { ReactComponent }
  export default string
}
```

---

## 二、React 组件规范

### 2.1 组件代码组织顺序

```tsx
// ============================================
// 1. 类型导入
// ============================================
import type { FC } from 'react'
import type { Project } from '@/types/project'

// ============================================
// 2. React API 导入
// ============================================
import { useState, useEffect, useCallback, useMemo } from 'react'

// ============================================
// 3. 第三方库导入
// ============================================
import { useNavigate, useParams } from 'react-router-dom'
import { message } from 'antd'

// ============================================
// 4. 本地模块导入
// ============================================
import { useProject } from '@/hooks/useProject'
import { useUserStore } from '@/stores/user'
import './index.scss'

// ============================================
// 5. Props 接口定义
// ============================================
interface ProjectListProps {
  projectId: number
  readonly?: boolean
  onUpdate?: (id: number) => void
  onDelete?: (id: number) => void
}

// ============================================
// 6. 组件定义
// ============================================
export const ProjectList: FC<ProjectListProps> = ({
  projectId,
  readonly = false,
  onUpdate,
  onDelete
}) => {
  // ============================================
  // 6.1 使用 Custom Hook
  // ============================================
  const {
    projectList,
    loading,
    fetchProjects
  } = useProject()
  
  const userStore = useUserStore()
  const navigate = useNavigate()
  const { id } = useParams<{ id: string }>()

  // ============================================
  // 6.2 本地状态
  // ============================================
  const [dialogVisible, setDialogVisible] = useState(false)
  const [selectedProject, setSelectedProject] = useState<Project | null>(null)

  // ============================================
  // 6.3 计算属性（useMemo）
  // ============================================
  const filteredList = useMemo(() => {
    return projectList.filter(p => p.status === 'active')
  }, [projectList])

  // ============================================
  // 6.4 回调函数（useCallback）
  // ============================================
  const handleCreate = useCallback(async () => {
    // ...
  }, [])

  const handleEdit = useCallback((project: Project) => {
    setSelectedProject(project)
    setDialogVisible(true)
  }, [])

  // ============================================
  // 6.5 副作用（useEffect）
  // ============================================
  useEffect(() => {
    fetchProjects(1)
  }, [fetchProjects])

  useEffect(() => {
    if (projectId) {
      fetchProjectDetail(projectId)
    }
  }, [projectId])

  // ============================================
  // 6.6 渲染
  // ============================================
  return (
    <div className="project-list">
      {/* JSX 内容 */}
    </div>
  )
}

// ============================================
// 7. 默认导出
// ============================================
export default ProjectList
```

### 2.2 Props 定义规范

```tsx
// ✅ 使用 interface + FC 类型
import type { FC, ReactNode } from 'react'

interface ButtonProps {
  /** 按钮文本 */
  children: ReactNode
  /** 按钮类型 */
  type?: 'primary' | 'default' | 'danger'
  /** 是否禁用 */
  disabled?: boolean
  /** 点击回调 */
  onClick?: () => void
  /** 自定义类名 */
  className?: string
}

export const Button: FC<ButtonProps> = ({
  children,
  type = 'default',
  disabled = false,
  onClick,
  className
}) => {
  return (
    <button 
      className={`btn btn--${type} ${className || ''}`}
      disabled={disabled}
      onClick={onClick}
    >
      {children}
    </button>
  )
}

// ✅ 泛型组件
interface ListProps<T> {
  items: T[]
  renderItem: (item: T, index: number) => ReactNode
  keyExtractor: (item: T) => string | number
}

export function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul className="list">
      {items.map((item, index) => (
        <li key={keyExtractor(item)} className="list__item">
          {renderItem(item, index)}
        </li>
      ))}
    </ul>
  )
}

// 使用
<List<User>
  items={users}
  renderItem={(user) => <span>{user.name}</span>}
  keyExtractor={(user) => user.id}
/>
```

### 2.3 Hooks 使用规范

```tsx
// ✅ Hooks 调用顺序必须一致
function Component() {
  // 1. 状态 Hooks
  const [count, setCount] = useState(0)
  const [name, setName] = useState('')
  
  // 2. Ref Hooks
  const inputRef = useRef<HTMLInputElement>(null)
  
  // 3. Context Hooks
  const theme = useContext(ThemeContext)
  
  // 4. 自定义 Hooks
  const { user } = useAuth()
  
  // 5. 计算 Hooks
  const doubled = useMemo(() => count * 2, [count])
  
  // 6. 回调 Hooks
  const handleClick = useCallback(() => {
    setCount(c => c + 1)
  }, [])
  
  // 7. 副作用 Hooks
  useEffect(() => {
    document.title = `Count: ${count}`
  }, [count])
  
  // ❌ 不要在条件语句中使用 Hooks
  if (loading) {
    // 不要在这里使用 useEffect!
    return <Loading />
  }
  
  return <div>{count}</div>
}
```

---

## 三、ESLint React 特定配置

### 3.1 完整 ESLint 配置

```javascript
// .eslintrc.cjs
module.exports = {
  root: true,
  env: {
    browser: true,
    es2021: true,
    node: true
  },
  extends: [
    'eslint:recommended',
    '@typescript-eslint/recommended',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:react/jsx-runtime',  // React 17+ 不需要引入 React
    'plugin:prettier/recommended'
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaVersion: 2021,
    sourceType: 'module',
    ecmaFeatures: {
      jsx: true
    }
  },
  plugins: ['@typescript-eslint', 'react', 'react-hooks'],
  settings: {
    react: {
      version: 'detect'
    }
  },
  rules: {
    // React 特定规则
    'react-hooks/rules-of-hooks': 'error',
    'react-hooks/exhaustive-deps': 'warn',
    'react/prop-types': 'off',  // 使用 TypeScript
    'react/react-in-jsx-scope': 'off',  // React 17+
    'react/display-name': 'off',
    'react/jsx-boolean-value': ['error', 'never'],
    'react/jsx-curly-brace-presence': ['error', {
      props: 'never',
      children: 'never'
    }],
    
    // TypeScript
    '@typescript-eslint/no-explicit-any': 'error',
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    
    // General
    'no-console': process.env.NODE_ENV === 'production' ? 'warn' : 'off',
    'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off'
  },
  ignorePatterns: ['dist', 'node_modules', '*.config.js']
}
```

---

## 四、Zustand Store 配置

### 4.1 Store 文件结构

```typescript
// stores/user.ts
import { create } from 'zustand'
import { devtools, persist } from 'zustand/middleware'
import type { UserInfo, LoginParams } from '@/types'
import * as authApi from '@/api/auth'

// State 接口
interface UserState {
  // State
  token: string
  userInfo: UserInfo | null
  loading: boolean
  
  // Getters (computed)
  isLoggedIn: () => boolean
  username: () => string
  
  // Actions
  setToken: (token: string) => void
  login: (params: LoginParams) => Promise<void>
  logout: () => Promise<void>
  fetchUserInfo: () => Promise<void>
}

export const useUserStore = create<UserState>()(
  devtools(
    persist(
      (set, get) => ({
        // Initial state
        token: '',
        userInfo: null,
        loading: false,
        
        // Getters
        isLoggedIn: () => !!get().token,
        username: () => {
          const info = get().userInfo
          return info?.nickname || info?.username || ''
        },
        
        // Actions
        setToken: (token) => {
          set({ token }, false, 'setToken')
        },
        
        login: async (params) => {
          set({ loading: true }, false, 'login/start')
          try {
            const res = await authApi.login(params)
            set({
              token: res.data.accessToken,
              userInfo: {
                id: res.data.userId,
                username: res.data.username,
                nickname: res.data.nickname
              }
            }, false, 'login/success')
          } catch (error) {
            set({ loading: false }, false, 'login/error')
            throw error
          }
        },
        
        logout: async () => {
          try {
            await authApi.logout()
          } finally {
            set({ token: '', userInfo: null }, false, 'logout')
          }
        },
        
        fetchUserInfo: async () => {
          const res = await authApi.getUserInfo()
          set({ userInfo: res.data }, false, 'fetchUserInfo')
        }
      }),
      {
        name: 'user-storage',
        partialize: (state) => ({ token: state.token })  // 只持久化 token
      }
    ),
    { name: 'UserStore' }
  )
)
```

### 4.2 Store 与 Custom Hook 职责划分

| 场景 | 使用 Zustand Store | 使用 Custom Hook |
|------|-------------------|------------------|
| 用户登录状态 | ✅ | ❌ |
| 主题设置 | ✅ | ❌ |
| 当前项目列表 | ❌ | ✅ |
| 表单数据 | ❌ | ✅ |
| 购物车数据 | ✅ | ❌ |
| 临时 UI 状态 | ❌ | ✅ |

---

## 五、React Router 配置

### 5.1 路由配置规范

```tsx
// router/index.tsx
import { createBrowserRouter, Navigate } from 'react-router-dom'
import type { RouteObject } from 'react-router-dom'
import { MainLayout } from '@/layouts/MainLayout'
import { BlankLayout } from '@/layouts/BlankLayout'

// 懒加载页面
const Login = lazy(() => import('@/pages/login'))
const Dashboard = lazy(() => import('@/pages/dashboard'))
const Projects = lazy(() => import('@/pages/projects'))
const ProjectDetail = lazy(() => import('@/pages/projects/detail'))
const NotFound = lazy(() => import('@/pages/error/404'))

// 路由守卫组件
import { AuthGuard } from '@/components/AuthGuard'

const routes: RouteObject[] = [
  {
    path: '/login',
    element: <BlankLayout />,
    children: [
      {
        index: true,
        element: <Login />
      }
    ]
  },
  {
    path: '/',
    element: (
      <AuthGuard>
        <MainLayout />
      </AuthGuard>
    ),
    children: [
      {
        index: true,
        element: <Navigate to="/dashboard" replace />
      },
      {
        path: 'dashboard',
        element: <Dashboard />,
        handle: { title: '首页', icon: 'dashboard' }
      },
      {
        path: 'projects',
        element: <Projects />,
        handle: { title: '项目管理', icon: 'project' }
      },
      {
        path: 'projects/:id',
        element: <ProjectDetail />,
        handle: { title: '项目详情', hidden: true }
      }
    ]
  },
  {
    path: '*',
    element: <NotFound />
  }
]

export const router = createBrowserRouter(routes)
```

### 5.2 路由守卫组件

```tsx
// components/AuthGuard.tsx
import type { FC, ReactNode } from 'react'
import { Navigate, useLocation } from 'react-router-dom'
import { useUserStore } from '@/stores/user'

interface AuthGuardProps {
  children: ReactNode
}

export const AuthGuard: FC<AuthGuardProps> = ({ children }) => {
  const isLoggedIn = useUserStore(state => state.isLoggedIn())
  const location = useLocation()
  
  if (!isLoggedIn) {
    return <Navigate to="/login" state={{ from: location }} replace />
  }
  
  return <>{children}</>
}
```

---

## 六、目录结构（React 特定）

```
src/
├── api/                    # API 接口
├── components/            # 组件
│   ├── common/           # 通用组件
│   └── business/         # 业务组件
├── hooks/                # Custom Hooks（React 特定）
│   ├── useProject.ts
│   ├── useUser.ts
│   └── useAuth.ts
├── layouts/              # 布局组件（React 特定）
│   ├── MainLayout/
│   │   ├── index.tsx
│   │   └── index.scss
│   └── BlankLayout/
├── pages/                # 页面（React 特定）
│   ├── login/
│   │   ├── index.tsx
│   │   └── index.scss
│   ├── dashboard/
│   │   ├── index.tsx
│   │   └── index.scss
│   └── projects/
│       ├── index.tsx
│       ├── detail.tsx
│       └── index.scss
├── router/               # 路由配置（React 特定）
│   └── index.tsx
├── stores/               # Zustand Store
│   ├── user.ts
│   └── app.ts
├── styles/               # 全局样式
├── types/                # TypeScript 类型
├── utils/                # 工具函数
├── App.tsx               # 根组件（React 特定）
└── main.tsx              # 入口文件
```

---

## 七、package.json（React 特定依赖）

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0",
    "zustand": "^4.4.0",
    "axios": "^1.6.0",
    "antd": "^5.12.0",
    "@ant-design/icons": "^5.2.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@vitejs/plugin-react": "^4.2.0",
    "vite": "^5.0.0",
    "typescript": "~5.3.0",
    "sass": "^1.69.0"
  }
}
```

---

## 八、Vue vs React 对比速查

| 特性 | Vue 3 | React 18 |
|------|-------|----------|
| 组件语法 | `<script setup>` | 函数组件 + Hooks |
| 状态管理 | Pinia | Zustand |
| 路由 | Vue Router | React Router |
| 响应式 | ref/reactive | useState/useReducer |
| 计算属性 | computed | useMemo |
| 副作用 | watch/watchEffect | useEffect |
| 自定义逻辑 | Composables | Custom Hooks |
| 模板 | Template | JSX |
| Props 定义 | defineProps | 接口 + 解构 |
| Emits 定义 | defineEmits | 回调函数 Props |

---

## 九、与上层技能包的关系

```
基础层
    │
    ▼
构建期基础层
    │
    ▼
构建期 React 特定层（本技能包）
├── React 插件配置 (@vitejs/plugin-react)
├── React ESLint 规则 (plugin:react)
├── React 组件规范 (函数组件 + Hooks)
├── Zustand Store 规范
├── React Router 配置
└── Custom Hooks 规范
    │
    ▼
运行期 React 特定层
└── Custom Hooks 实现细节
```

**使用方式：**

1. 首先应用基础层规范
2. 然后应用构建期基础层配置
3. 最后应用本 React 特定层配置
4. 结合运行期技能包完成完整开发规范

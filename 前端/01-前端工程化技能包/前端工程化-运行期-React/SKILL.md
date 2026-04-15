---
name: "前端工程化-运行期-React"
description: "React 运行期业务逻辑规范。涵盖 Custom Hooks 设计模式、Zustand 状态管理、性能优化、错误处理等。在编写业务逻辑、管理组件状态、处理用户交互时调用。"
layer: "运行期-框架特定"
dependencies: ["前端工程化-基础规范", "前端工程化-构建期-React"]
---

# React 运行期业务逻辑规范

## 定位

这是 React 项目的**运行期业务逻辑层**，专注于运行期的代码组织、状态管理、性能优化和错误处理。

## 依赖

- **基础层**: [前端工程化-基础规范](../前端工程化-基础规范/SKILL.md)
- **构建期 React**: [前端工程化-构建期-React](../前端工程化-构建期-React/SKILL.md)

---

## 一、Custom Hooks 设计模式

### 1.1 核心原则

**Custom Hooks 是 React 中复用业务逻辑的主要方式**

```typescript
// ✅ Custom Hook 命名规范
// 必须以 "use" 开头
function useAuth() { }
function useProject() { }
function useAsync() { }

// ❌ 错误的命名
function authHelper() { }
function projectManager() { }
```

### 1.2 认证逻辑 Hook

```typescript
// hooks/useAuth.ts
import { useState, useCallback } from 'react'
import { useNavigate } from 'react-router-dom'
import { useUserStore } from '@/stores/user'
import type { LoginParams, RegisterParams } from '@/api/auth'
import * as authApi from '@/api/auth'
import { message } from 'antd'

/**
 * 认证业务逻辑 Hook
 *
 * 【职责】
 * 1. 管理登录/注册表单状态
 * 2. 处理登录/注册业务逻辑
 * 3. 处理登录后的跳转
 */
export function useAuth() {
  const navigate = useNavigate()
  const userStore = useUserStore()

  // ============ State ============
  const [loading, setLoading] = useState(false)
  const [activeTab, setActiveTab] = useState<'login' | 'register'>('login')

  // ============ 登录表单状态 ============
  const [loginForm, setLoginForm] = useState<LoginParams>({
    account: '',
    password: ''
  })

  // ============ 注册表单状态 ============
  const [registerForm, setRegisterForm] = useState<RegisterParams>({
    username: '',
    nickname: '',
    password: '',
    confirmPassword: ''
  })

  // ============ Getters ============
  const isLoginTab = activeTab === 'login'
  const isRegisterTab = activeTab === 'register'

  // ============ Actions ============

  /**
   * 更新登录表单
   */
  const updateLoginForm = useCallback((field: keyof LoginParams, value: string) => {
    setLoginForm(prev => ({ ...prev, [field]: value }))
  }, [])

  /**
   * 更新注册表单
   */
  const updateRegisterForm = useCallback((field: keyof RegisterParams, value: string) => {
    setRegisterForm(prev => ({ ...prev, [field]: value }))
  }, [])

  /**
   * 切换标签页
   */
  const switchTab = useCallback((tab: 'login' | 'register') => {
    setActiveTab(tab)
  }, [])

  /**
   * 处理登录
   */
  const handleLogin = useCallback(async () => {
    // 表单验证
    if (!loginForm.account || !loginForm.password) {
      message.error('请填写完整的登录信息')
      return
    }

    setLoading(true)
    try {
      await userStore.login(loginForm)
      message.success('登录成功')
      navigate('/dashboard')
    } catch (error: any) {
      message.error(error.message || '登录失败')
    } finally {
      setLoading(false)
    }
  }, [loginForm, navigate, userStore])

  /**
   * 处理注册
   */
  const handleRegister = useCallback(async () => {
    // 表单验证
    if (!registerForm.username || !registerForm.password) {
      message.error('请填写完整的注册信息')
      return
    }
    if (registerForm.password !== registerForm.confirmPassword) {
      message.error('两次输入的密码不一致')
      return
    }

    setLoading(true)
    try {
      await authApi.register(registerForm)
      message.success('注册成功，请登录')
      switchTab('login')
      // 清空注册表单
      setRegisterForm({
        username: '',
        nickname: '',
        password: '',
        confirmPassword: ''
      })
    } catch (error: any) {
      message.error(error.message || '注册失败')
    } finally {
      setLoading(false)
    }
  }, [registerForm, switchTab])

  /**
   * 处理登出
   */
  const handleLogout = useCallback(async () => {
    try {
      await userStore.logout()
      message.success('已退出登录')
      navigate('/login')
    } catch (error: any) {
      message.error(error.message || '退出失败')
    }
  }, [navigate, userStore])

  return {
    // State
    loading,
    activeTab,
    loginForm,
    registerForm,
    
    // Getters
    isLoginTab,
    isRegisterTab,
    
    // Actions
    updateLoginForm,
    updateRegisterForm,
    switchTab,
    handleLogin,
    handleRegister,
    handleLogout
  }
}
```

### 1.3 异步操作 Hook

```typescript
// hooks/useAsync.ts
import { useState, useCallback, useRef, useEffect } from 'react'

interface UseAsyncOptions<T> {
  immediate?: boolean
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
}

interface UseAsyncReturn<T, P extends any[]> {
  data: T | null
  error: Error | null
  loading: boolean
  execute: (...params: P) => Promise<T>
  reset: () => void
}

/**
 * 通用异步操作 Hook
 *
 * 【职责】
 * 1. 管理异步操作的 loading、error、data 状态
 * 2. 支持自动执行和手动执行
 * 3. 支持取消未完成的请求
 */
export function useAsync<T, P extends any[] = any[]>(
  asyncFunction: (...params: P) => Promise<T>,
  options: UseAsyncOptions<T> = {}
): UseAsyncReturn<T, P> {
  const { immediate = false, onSuccess, onError } = options

  const [data, setData] = useState<T | null>(null)
  const [error, setError] = useState<Error | null>(null)
  const [loading, setLoading] = useState(false)
  
  // 用于取消未完成的请求
  const abortControllerRef = useRef<AbortController | null>(null)
  const isMountedRef = useRef(true)

  const execute = useCallback(async (...params: P): Promise<T> => {
    // 取消之前的请求
    if (abortControllerRef.current) {
      abortControllerRef.current.abort()
    }
    
    abortControllerRef.current = new AbortController()
    
    setLoading(true)
    setError(null)

    try {
      const result = await asyncFunction(...params)
      
      // 组件已卸载则不更新状态
      if (!isMountedRef.current) {
        return result
      }
      
      setData(result)
      onSuccess?.(result)
      return result
    } catch (err) {
      // 组件已卸载则不更新状态
      if (!isMountedRef.current) {
        throw err
      }
      
      const error = err instanceof Error ? err : new Error(String(err))
      setError(error)
      onError?.(error)
      throw error
    } finally {
      if (isMountedRef.current) {
        setLoading(false)
      }
    }
  }, [asyncFunction, onSuccess, onError])

  const reset = useCallback(() => {
    setData(null)
    setError(null)
    setLoading(false)
  }, [])

  // 自动执行
  useEffect(() => {
    if (immediate) {
      execute()
    }
  }, [immediate, execute])

  // 清理函数
  useEffect(() => {
    return () => {
      isMountedRef.current = false
      if (abortControllerRef.current) {
        abortControllerRef.current.abort()
      }
    }
  }, [])

  return {
    data,
    error,
    loading,
    execute,
    reset
  }
}

// 使用示例
function UserProfile({ userId }: { userId: string }) {
  const { data: user, loading, error, execute } = useAsync(
    () => fetchUser(userId),
    { immediate: true }
  )

  if (loading) return <Spinner />
  if (error) return <Error message={error.message} />
  if (!user) return null

  return <div>{user.name}</div>
}
```

### 1.4 列表数据 Hook

```typescript
// hooks/useList.ts
import { useState, useCallback, useMemo } from 'react'

interface PaginationParams {
  page: number
  size: number
}

interface ListOptions<T, Q> {
  fetchList: (params: Q & PaginationParams) => Promise<{
    list: T[]
    total: number
  }>
  initialQuery?: Q
  defaultPageSize?: number
}

interface ListReturn<T, Q> {
  // State
  list: T[]
  loading: boolean
  total: number
  currentPage: number
  pageSize: number
  query: Q
  
  // Getters
  totalPages: number
  isEmpty: boolean
  hasMore: boolean
  
  // Actions
  setQuery: (query: Partial<Q>) => void
  setPage: (page: number) => void
  setPageSize: (size: number) => void
  refresh: () => Promise<void>
  reset: () => void
}

/**
 * 列表数据管理 Hook
 *
 * 【职责】
 * 1. 管理列表数据、分页、查询条件
 * 2. 提供刷新、重置等方法
 * 3. 计算派生状态（总页数、是否为空等）
 */
export function useList<T, Q extends Record<string, any> = Record<string, any>>(
  options: ListOptions<T, Q>
): ListReturn<T, Q> {
  const { fetchList, initialQuery = {} as Q, defaultPageSize = 10 } = options

  // State
  const [list, setList] = useState<T[]>([])
  const [loading, setLoading] = useState(false)
  const [total, setTotal] = useState(0)
  const [currentPage, setCurrentPage] = useState(1)
  const [pageSize, setPageSizeState] = useState(defaultPageSize)
  const [query, setQueryState] = useState<Q>(initialQuery)

  // Getters
  const totalPages = useMemo(() => Math.ceil(total / pageSize), [total, pageSize])
  const isEmpty = useMemo(() => !loading && list.length === 0, [loading, list])
  const hasMore = useMemo(() => currentPage < totalPages, [currentPage, totalPages])

  // Actions
  const fetchData = useCallback(async () => {
    setLoading(true)
    try {
      const result = await fetchList({
        ...query,
        page: currentPage,
        size: pageSize
      })
      setList(result.list)
      setTotal(result.total)
    } finally {
      setLoading(false)
    }
  }, [fetchList, query, currentPage, pageSize])

  const setQuery = useCallback((newQuery: Partial<Q>) => {
    setQueryState(prev => ({ ...prev, ...newQuery }))
    setCurrentPage(1) // 重置到第一页
  }, [])

  const setPage = useCallback((page: number) => {
    setCurrentPage(page)
  }, [])

  const setPageSize = useCallback((size: number) => {
    setPageSizeState(size)
    setCurrentPage(1)
  }, [])

  const refresh = useCallback(async () => {
    await fetchData()
  }, [fetchData])

  const reset = useCallback(() => {
    setList([])
    setTotal(0)
    setCurrentPage(1)
    setPageSizeState(defaultPageSize)
    setQueryState(initialQuery)
  }, [defaultPageSize, initialQuery])

  return {
    list,
    loading,
    total,
    currentPage,
    pageSize,
    query,
    totalPages,
    isEmpty,
    hasMore,
    setQuery,
    setPage,
    setPageSize,
    refresh,
    reset
  }
}
```

### 1.5 表单管理 Hook

```typescript
// hooks/useForm.ts
import { useState, useCallback, useMemo } from 'react'

type FormErrors<T> = Partial<Record<keyof T, string>>
type FormTouched<T> = Partial<Record<keyof T, boolean>>
type FormValidators<T> = Partial<{
  [K in keyof T]: (value: T[K], values: T) => string | undefined
}>

interface UseFormOptions<T> {
  initialValues: T
  validators?: FormValidators<T>
  onSubmit?: (values: T) => void | Promise<void>
}

interface UseFormReturn<T> {
  values: T
  errors: FormErrors<T>
  touched: FormTouched<T>
  isSubmitting: boolean
  isValid: boolean
  setValue: <K extends keyof T>(field: K, value: T[K]) => void
  setValues: (values: Partial<T>) => void
  setTouched: (field: keyof T, touched?: boolean) => void
  validate: () => boolean
  handleSubmit: (e?: React.FormEvent) => Promise<void>
  reset: () => void
}

/**
 * 表单管理 Hook
 *
 * 【职责】
 * 1. 管理表单值、错误、触摸状态
 * 2. 提供验证功能
 * 3. 处理表单提交
 */
export function useForm<T extends Record<string, any>>(
  options: UseFormOptions<T>
): UseFormReturn<T> {
  const { initialValues, validators = {}, onSubmit } = options

  const [values, setValues] = useState<T>(initialValues)
  const [errors, setErrors] = useState<FormErrors<T>>({})
  const [touched, setTouchedState] = useState<FormTouched<T>>({})
  const [isSubmitting, setIsSubmitting] = useState(false)

  // 验证单个字段
  const validateField = useCallback(<K extends keyof T>(
    field: K,
    value: T[K],
    allValues: T
  ): string | undefined => {
    const validator = validators[field]
    return validator ? validator(value, allValues) : undefined
  }, [validators])

  // 验证所有字段
  const validate = useCallback((): boolean => {
    const newErrors: FormErrors<T> = {}
    let isValid = true

    for (const key in validators) {
      const error = validateField(key, values[key], values)
      if (error) {
        newErrors[key] = error
        isValid = false
      }
    }

    setErrors(newErrors)
    return isValid
  }, [values, validators, validateField])

  // 计算是否有效
  const isValid = useMemo(() => {
    return Object.keys(errors).length === 0
  }, [errors])

  // 设置字段值
  const setValue = useCallback(<K extends keyof T>(field: K, value: T[K]) => {
    setValues(prev => ({ ...prev, [field]: value }))
    
    // 如果字段已触摸，实时验证
    if (touched[field]) {
      const error = validateField(field, value, { ...values, [field]: value })
      setErrors(prev => ({ ...prev, [field]: error }))
    }
  }, [touched, validateField, values])

  // 批量设置值
  const setValues = useCallback((newValues: Partial<T>) => {
    setValues(prev => ({ ...prev, ...newValues }))
  }, [])

  // 设置触摸状态
  const setTouched = useCallback((field: keyof T, isTouched = true) => {
    setTouchedState(prev => ({ ...prev, [field]: isTouched }))
    
    // 触摸时验证
    if (isTouched) {
      const error = validateField(field, values[field], values)
      setErrors(prev => ({ ...prev, [field]: error }))
    }
  }, [validateField, values])

  // 处理提交
  const handleSubmit = useCallback(async (e?: React.FormEvent) => {
    e?.preventDefault()

    // 标记所有字段为已触摸
    const allTouched = Object.keys(values).reduce((acc, key) => {
      acc[key as keyof T] = true
      return acc
    }, {} as FormTouched<T>)
    setTouchedState(allTouched)

    // 验证
    if (!validate()) {
      return
    }

    if (onSubmit) {
      setIsSubmitting(true)
      try {
        await onSubmit(values)
      } finally {
        setIsSubmitting(false)
      }
    }
  }, [values, validate, onSubmit])

  // 重置表单
  const reset = useCallback(() => {
    setValues(initialValues)
    setErrors({})
    setTouchedState({})
    setIsSubmitting(false)
  }, [initialValues])

  return {
    values,
    errors,
    touched,
    isSubmitting,
    isValid,
    setValue,
    setValues,
    setTouched,
    validate,
    handleSubmit,
    reset
  }
}

// 使用示例
function LoginForm() {
  const form = useForm({
    initialValues: { email: '', password: '' },
    validators: {
      email: (value) => {
        if (!value) return '请输入邮箱'
        if (!/\S+@\S+\.\S+/.test(value)) return '邮箱格式不正确'
      },
      password: (value) => {
        if (!value) return '请输入密码'
        if (value.length < 6) return '密码至少6位'
      }
    },
    onSubmit: async (values) => {
      await login(values)
    }
  })

  return (
    <form onSubmit={form.handleSubmit}>
      <input
        value={form.values.email}
        onChange={(e) => form.setValue('email', e.target.value)}
        onBlur={() => form.setTouched('email')}
      />
      {form.touched.email && form.errors.email && (
        <span>{form.errors.email}</span>
      )}
      
      <input
        type="password"
        value={form.values.password}
        onChange={(e) => form.setValue('password', e.target.value)}
        onBlur={() => form.setTouched('password')}
      />
      {form.touched.password && form.errors.password && (
        <span>{form.errors.password}</span>
      )}
      
      <button type="submit" disabled={form.isSubmitting}>
        登录
      </button>
    </form>
  )
}
```

---

## 二、Zustand 状态管理最佳实践

### 2.1 Store 模块化

```typescript
// stores/index.ts
import { create } from 'zustand'
import { devtools, persist, subscribeWithSelector } from 'zustand/middleware'
import { immer } from 'zustand/middleware/immer'

// 用户 Store
interface UserState {
  token: string
  userInfo: UserInfo | null
  setToken: (token: string) => void
  setUserInfo: (info: UserInfo | null) => void
  logout: () => void
}

export const useUserStore = create<UserState>()(
  devtools(
    persist(
      immer((set) => ({
        token: '',
        userInfo: null,
        setToken: (token) => set((state) => { state.token = token }),
        setUserInfo: (info) => set((state) => { state.userInfo = info }),
        logout: () => set((state) => {
          state.token = ''
          state.userInfo = null
        })
      })),
      { name: 'user-storage', partialize: (state) => ({ token: state.token }) }
    ),
    { name: 'UserStore' }
  )
)

// 应用 Store
interface AppState {
  theme: 'light' | 'dark'
  sidebarCollapsed: boolean
  setTheme: (theme: 'light' | 'dark') => void
  toggleSidebar: () => void
}

export const useAppStore = create<AppState>()(
  devtools(
    immer((set) => ({
      theme: 'light',
      sidebarCollapsed: false,
      setTheme: (theme) => set((state) => { state.theme = theme }),
      toggleSidebar: () => set((state) => { state.sidebarCollapsed = !state.sidebarCollapsed })
    })),
    { name: 'AppStore' }
  )
)
```

### 2.2 Store 选择器优化

```typescript
// ✅ 使用选择器避免不必要的重渲染
// 不好的做法：订阅整个 store
const userStore = useUserStore() // 任何状态变化都会触发重渲染

// 好的做法：只订阅需要的字段
const token = useUserStore(state => state.token)
const userInfo = useUserStore(state => state.userInfo)

// 更好的做法：使用 subscribeWithSelector 中间件
const useUserStore = create(
  subscribeWithSelector((set) => ({
    token: '',
    userInfo: null
  }))
)

// 订阅特定字段变化
useEffect(() => {
  const unsubscribe = useUserStore.subscribe(
    state => state.token,
    (token) => {
      console.log('Token changed:', token)
    }
  )
  return unsubscribe
}, [])
```

---

## 三、性能优化

### 3.1 组件优化

```tsx
// ✅ 使用 React.memo 避免不必要的重渲染
import { memo, useMemo, useCallback } from 'react'

interface ListItemProps {
  id: string
  name: string
  onSelect: (id: string) => void
}

// 使用 memo 包裹
const ListItem = memo<ListItemProps>(({ id, name, onSelect }) => {
  console.log('Render:', id)
  
  const handleClick = useCallback(() => {
    onSelect(id)
  }, [id, onSelect])

  return <div onClick={handleClick}>{name}</div>
})

// ✅ 使用 useMemo 缓存计算结果
function ExpensiveComponent({ items }: { items: Item[] }) {
  const sortedItems = useMemo(() => {
    return [...items].sort((a, b) => a.price - b.price)
  }, [items])

  const totalPrice = useMemo(() => {
    return items.reduce((sum, item) => sum + item.price, 0)
  }, [items])

  return (
    <div>
      <div>总价: {totalPrice}</div>
      {sortedItems.map(item => <Item key={item.id} {...item} />)}
    </div>
  )
}

// ✅ 使用 useCallback 缓存回调函数
function Parent() {
  const [count, setCount] = useState(0)
  
  // 不依赖 count，使用 useCallback 缓存
  const handleClick = useCallback(() => {
    console.log('Clicked')
  }, [])

  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
      <Child onClick={handleClick} />
    </div>
  )
}
```

### 3.2 代码分割

```tsx
// ✅ 路由级别代码分割
import { lazy, Suspense } from 'react'
import { BrowserRouter, Routes, Route } from 'react-router-dom'

const Home = lazy(() => import('./pages/Home'))
const About = lazy(() => import('./pages/About'))
const Dashboard = lazy(() => import('./pages/Dashboard'))

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<PageLoading />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/dashboard" element={<Dashboard />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  )
}

// ✅ 组件级别代码分割
import { lazy, Suspense } from 'react'

const HeavyChart = lazy(() => import('./components/HeavyChart'))

function Dashboard() {
  const [showChart, setShowChart] = useState(false)

  return (
    <div>
      <button onClick={() => setShowChart(true)}>显示图表</button>
      {showChart && (
        <Suspense fallback={<ChartLoading />}>
          <HeavyChart />
        </Suspense>
      )}
    </div>
  )
}
```

---

## 四、错误处理

### 4.1 错误边界

```tsx
// components/ErrorBoundary.tsx
import { Component, ErrorInfo, ReactNode } from 'react'

interface Props {
  children: ReactNode
  fallback?: ReactNode
  onError?: (error: Error, errorInfo: ErrorInfo) => void
}

interface State {
  hasError: boolean
  error: Error | null
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props)
    this.state = { hasError: false, error: null }
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error }
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo)
    this.props.onError?.(error, errorInfo)
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-fallback">
          <h2>出错了</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false, error: null })}>
            重试
          </button>
        </div>
      )
    }

    return this.props.children
  }
}

// 使用
<ErrorBoundary fallback={<ErrorPage />}>
  <App />
</ErrorBoundary>
```

### 4.2 异步错误处理

```typescript
// hooks/useErrorHandler.ts
import { useCallback } from 'react'
import { message } from 'antd'

export function useErrorHandler() {
  return useCallback((error: unknown, context?: string) => {
    const errorMessage = error instanceof Error ? error.message : String(error)
    
    console.error(`[Error${context ? ` - ${context}` : ''}]`, error)
    
    // 用户友好的错误提示
    if (errorMessage.includes('network')) {
      message.error('网络连接失败，请检查网络')
    } else if (errorMessage.includes('timeout')) {
      message.error('请求超时，请稍后重试')
    } else if (errorMessage.includes('unauthorized')) {
      message.error('登录已过期，请重新登录')
    } else {
      message.error(errorMessage || '操作失败，请重试')
    }
  }, [])
}
```

---

## 五、与 Vue Composables 对比

| 特性 | Vue Composables | React Custom Hooks |
|------|-----------------|-------------------|
| 命名规范 | useXxx | useXxx |
| 状态管理 | ref/reactive | useState/useReducer |
| 计算属性 | computed | useMemo |
| 副作用 | watch/watchEffect | useEffect |
| 生命周期 | onMounted/onUnmounted | useEffect 返回函数 |
| 全局状态 | Pinia | Zustand/Context |
| 响应式 | 自动追踪依赖 | 手动声明依赖数组 |

---

## 六、完整架构关系

```
基础层
├── 代码风格规范
├── 样式架构规范
└── TypeScript 基础
    │
    ▼
构建期基础层
├── Vite 配置
└── ESLint/Prettier
    │
    ▼
构建期 React 层
├── React 组件规范
├── React Router
└── Zustand 配置
    │
    ▼
运行期 React 层（本技能包）
├── Custom Hooks（useAuth, useAsync, useList, useForm）
├── Zustand 最佳实践
├── 性能优化（memo, useMemo, useCallback）
└── 错误处理（ErrorBoundary）
    │
    ▼
渲染期层
├── UI/UX 最佳实践
└── 动画与过渡
```

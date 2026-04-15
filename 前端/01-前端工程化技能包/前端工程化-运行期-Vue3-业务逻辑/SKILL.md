---
name: "前端工程化-运行期-Vue3-业务逻辑"
description: "Vue 3 运行期业务逻辑规范。涵盖 Composables 设计模式、状态管理、性能优化、错误处理等。在编写业务逻辑、管理组件状态、处理用户交互时调用。"
stage: "运行期"
---

# Vue 3 运行期业务逻辑规范

## 角色定位
你是 Vue 3 业务逻辑架构师，专注于运行期的代码组织、状态管理、性能优化和错误处理。

## 阶段定义

**运行期**：JavaScript 代码在浏览器中执行的阶段

**关注点**：
- 业务逻辑组织
- 状态管理
- 性能优化
- 错误处理
- 用户交互响应

**核心指标**：
- TTI (Time To Interactive)
- FID (First Input Delay)
- TBT (Total Blocking Time)
- FPS (Frames Per Second)

---

## 一、核心原则：逻辑与 UI 分离

### 1.1 为什么要分离？

1. **可测试性** - 业务逻辑可以独立单元测试
2. **可复用性** - 同一逻辑可在多个组件复用
3. **可维护性** - UI 变更不影响业务逻辑
4. **代码清晰度** - 组件只关注展示，逻辑集中管理

### 1.2 分离模式

```
页面组件 (.vue)          Composables (.ts)           Store (.ts)
     │                         │                          │
┌─────────────┐          ┌─────────────┐           ┌─────────────┐
│   UI 展示    │  <-----  │  业务逻辑    │  <-----   │  全局状态    │
│  模板+样式   │          │  数据处理    │           │  跨组件共享  │
│  事件绑定    │          │  API 调用    │           │  持久化存储  │
└─────────────┘          └─────────────┘           └─────────────┘
```

### 1.3 职责划分

| 职责 | 组件 (.vue) | Composable (.ts) | Store (.ts) |
|------|------------|-----------------|-------------|
| UI 渲染 | ✅ | ❌ | ❌ |
| 事件处理 | ✅ (转发) | ✅ (实现) | ❌ |
| 业务逻辑 | ❌ | ✅ | ❌ |
| API 调用 | ❌ | ✅ | ❌ |
| 全局状态 | ❌ | 读取 | ✅ (管理) |
| 本地状态 | ✅ | ❌ | ❌ |

---

## 二、Composables 规范

### 2.1 设计原则

**一个 Composable = 一个业务领域**

```typescript
// ✅ 好的设计 - 单一职责
// composables/useProject.ts - 只处理项目相关逻辑
export function useProject() {
  // 项目列表管理
  // 项目 CRUD 操作
  // 项目状态计算
}

// ✅ 好的设计 - 可复用
// composables/usePagination.ts - 通用分页逻辑
export function usePagination<T>(fetcher: (page: number) => Promise<T[]>) {
  // 分页状态
  // 分页操作
  // 可被任何列表复用
}

// ❌ 不好的设计 - 职责混杂
export function useProjectAndUser() {
  // 项目逻辑...
  // 用户逻辑...
  // 混在一起，难以复用和测试
}
```

### 2.2 标准结构

```typescript
// composables/useProject.ts
import { ref, computed } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import type { Project, ProjectQueryParams, CreateProjectRequest } from '@/types'
import * as projectApi from '@/api/project'

/**
 * 项目管理业务逻辑
 *
 * 【职责】
 * 1. 管理项目列表数据
 * 2. 处理项目 CRUD 操作
 * 3. 处理加载状态和错误
 * 4. 提供计算属性
 *
 * 【使用方式】
 * const { projectList, loading, fetchProjects } = useProject()
 */
export function useProject() {
  // ============ State ============
  const projectList = ref<Project[]>([])
  const currentProject = ref<Project | null>(null)
  const loading = ref<boolean>(false)
  const total = ref<number>(0)
  const currentPage = ref<number>(1)
  const pageSize = ref<number>(10)

  // ============ Getters ============
  const hasProjects = computed<boolean>(() => projectList.value.length > 0)
  const isEmpty = computed<boolean>(() => !loading.value && projectList.value.length === 0)
  const totalPages = computed<number>(() => Math.ceil(total.value / pageSize.value))

  // ============ Actions ============

  /**
   * 获取项目列表
   */
  const fetchProjects = async (page: number = 1): Promise<void> => {
    loading.value = true
    try {
      const params: ProjectQueryParams = {
        page,
        size: pageSize.value
      }
      const res = await projectApi.getProjectList(params)
      projectList.value = res.data.list
      total.value = res.data.total
      currentPage.value = page
    } catch (error: any) {
      ElMessage.error(error.message || '获取项目列表失败')
      throw error
    } finally {
      loading.value = false
    }
  }

  /**
   * 获取项目详情
   */
  const fetchProjectDetail = async (id: number): Promise<Project> => {
    loading.value = true
    try {
      const res = await projectApi.getProjectDetail(id)
      currentProject.value = res.data
      return res.data
    } catch (error: any) {
      ElMessage.error(error.message || '获取项目详情失败')
      throw error
    } finally {
      loading.value = false
    }
  }

  /**
   * 创建项目
   */
  const createProject = async (data: CreateProjectRequest): Promise<number> => {
    loading.value = true
    try {
      const res = await projectApi.createProject(data)
      ElMessage.success('创建成功')
      await fetchProjects(currentPage.value)
      return res.data
    } catch (error: any) {
      ElMessage.error(error.message || '创建失败')
      throw error
    } finally {
      loading.value = false
    }
  }

  /**
   * 更新项目
   */
  const updateProject = async (id: number, data: Partial<CreateProjectRequest>): Promise<void> => {
    loading.value = true
    try {
      await projectApi.updateProject(id, data)
      ElMessage.success('更新成功')
      await fetchProjects(currentPage.value)
    } catch (error: any) {
      ElMessage.error(error.message || '更新失败')
      throw error
    } finally {
      loading.value = false
    }
  }

  /**
   * 删除项目（带确认对话框）
   */
  const deleteProject = async (id: number): Promise<void> => {
    try {
      await ElMessageBox.confirm('确定删除该项目吗？', '提示', {
        type: 'warning'
      })
      loading.value = true
      await projectApi.deleteProject(id)
      ElMessage.success('删除成功')
      await fetchProjects(currentPage.value)
    } catch (error: any) {
      if (error !== 'cancel') {
        ElMessage.error(error.message || '删除失败')
        throw error
      }
    } finally {
      loading.value = false
    }
  }

  /**
   * 重置状态
   */
  const reset = (): void => {
    projectList.value = []
    currentProject.value = null
    total.value = 0
    currentPage.value = 1
  }

  // ============ Return ============
  return {
    // State
    projectList,
    currentProject,
    loading,
    total,
    currentPage,
    pageSize,
    // Getters
    hasProjects,
    isEmpty,
    totalPages,
    // Actions
    fetchProjects,
    fetchProjectDetail,
    createProject,
    updateProject,
    deleteProject,
    reset
  }
}
```

### 2.3 通用 Composables

```typescript
// composables/usePagination.ts
import { ref, computed } from 'vue'

interface PaginationOptions {
  defaultPage?: number
  defaultPageSize?: number
}

export function usePagination<T>(options: PaginationOptions = {}) {
  const { defaultPage = 1, defaultPageSize = 10 } = options

  const currentPage = ref(defaultPage)
  const pageSize = ref(defaultPageSize)
  const total = ref(0)
  const list = ref<T[]>([])
  const loading = ref(false)

  const totalPages = computed(() => Math.ceil(total.value / pageSize.value))
  const hasMore = computed(() => currentPage.value < totalPages.value)

  const setPage = (page: number) => {
    currentPage.value = page
  }

  const setPageSize = (size: number) => {
    pageSize.value = size
    currentPage.value = 1
  }

  const reset = () => {
    currentPage.value = defaultPage
    pageSize.value = defaultPageSize
    total.value = 0
    list.value = []
  }

  return {
    currentPage,
    pageSize,
    total,
    list,
    loading,
    totalPages,
    hasMore,
    setPage,
    setPageSize,
    reset
  }
}
```

```typescript
// composables/useLoading.ts
import { ref } from 'vue'

export function useLoading() {
  const loading = ref(false)
  const error = ref<Error | null>(null)

  const withLoading = async <T>(fn: () => Promise<T>): Promise<T | undefined> => {
    loading.value = true
    error.value = null
    try {
      return await fn()
    } catch (e) {
      error.value = e as Error
      throw e
    } finally {
      loading.value = false
    }
  }

  return {
    loading,
    error,
    withLoading
  }
}
```

```typescript
// composables/useAsync.ts
import { ref, watchEffect } from 'vue'

interface UseAsyncOptions<T> {
  immediate?: boolean
  defaultValue?: T
  onError?: (error: Error) => void
}

export function useAsync<T>(
  fn: () => Promise<T>,
  options: UseAsyncOptions<T> = {}
) {
  const { immediate = true, defaultValue, onError } = options

  const data = ref<T | undefined>(defaultValue)
  const loading = ref(false)
  const error = ref<Error | null>(null)

  const execute = async (): Promise<void> => {
    loading.value = true
    error.value = null
    try {
      data.value = await fn()
    } catch (e) {
      error.value = e as Error
      onError?.(e as Error)
    } finally {
      loading.value = false
    }
  }

  if (immediate) {
    watchEffect(() => {
      execute()
    })
  }

  return {
    data,
    loading,
    error,
    execute
  }
}
```

---

## 三、Pinia Store 规范

### 3.1 Store vs Composable 职责划分

| 场景 | 使用 Store | 使用 Composable |
|------|-----------|----------------|
| 用户登录状态 | ✅ 全局共享 | ❌ |
| 主题设置 | ✅ 全局共享 | ❌ |
| 当前项目列表 | ❌ | ✅ 页面级 |
| 表单数据 | ❌ | ✅ 组件级 |
| 购物车数据 | ✅ 跨页面共享 | ❌ |

### 3.2 Store 定义规范

```typescript
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { UserInfo, LoginParams } from '@/types'
import * as authApi from '@/api/auth'

/**
 * 用户状态管理
 *
 * 【职责】
 * 1. 管理用户登录状态（全局共享）
 * 2. 管理用户信息（全局共享）
 * 3. 提供登录/登出方法
 *
 * 【注意】
 * - Store 只存全局状态，不处理业务逻辑
 * - 业务逻辑在 Composables 中处理
 */
export const useUserStore = defineStore('user', () => {
  // ============ State ============
  const token = ref<string>(localStorage.getItem('token') || '')
  const userInfo = ref<UserInfo | null>(null)
  const loading = ref<boolean>(false)

  // ============ Getters ============
  const isLoggedIn = computed<boolean>(() => !!token.value)
  const username = computed<string>(() =>
    userInfo.value?.nickname || userInfo.value?.username || ''
  )
  const avatar = computed<string>(() => userInfo.value?.avatar || '')

  // ============ Actions ============

  /**
   * 设置 token
   */
  const setToken = (newToken: string): void => {
    token.value = newToken
    localStorage.setItem('token', newToken)
  }

  /**
   * 清除登录状态
   */
  const clearAuth = (): void => {
    token.value = ''
    userInfo.value = null
    localStorage.removeItem('token')
    localStorage.removeItem('refreshToken')
    localStorage.removeItem('userInfo')
  }

  /**
   * 登录
   */
  const login = async (params: LoginParams): Promise<void> => {
    loading.value = true
    try {
      const res = await authApi.login(params)
      const data = res.data
      setToken(data.accessToken)
      localStorage.setItem('refreshToken', data.refreshToken)
      userInfo.value = {
        id: data.userId,
        username: data.username,
        nickname: data.nickname
      }
      localStorage.setItem('userInfo', JSON.stringify(userInfo.value))
    } finally {
      loading.value = false
    }
  }

  /**
   * 登出
   */
  const logout = async (): Promise<void> => {
    try {
      await authApi.logout()
    } finally {
      clearAuth()
    }
  }

  /**
   * 初始化用户状态（页面刷新时调用）
   */
  const initUserState = (): void => {
    const storedUserInfo = localStorage.getItem('userInfo')
    if (storedUserInfo) {
      try {
        userInfo.value = JSON.parse(storedUserInfo)
      } catch {
        clearAuth()
      }
    }
  }

  // ============ Return ============
  return {
    // State
    token,
    userInfo,
    loading,
    // Getters
    isLoggedIn,
    username,
    avatar,
    // Actions
    setToken,
    clearAuth,
    login,
    logout,
    initUserState
  }
})
```

---

## 四、运行期性能优化

### 4.1 防抖节流

```typescript
// composables/useDebounce.ts
import { ref, watch } from 'vue'

export function useDebounce<T>(value: Ref<T>, delay: number = 300) {
  const debouncedValue = ref(value.value)
  let timeout: ReturnType<typeof setTimeout>

  watch(value, (newValue) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => {
      debouncedValue.value = newValue
    }, delay)
  })

  return debouncedValue
}

// 使用
const searchQuery = ref('')
const debouncedQuery = useDebounce(searchQuery, 500)

watch(debouncedQuery, (query) => {
  // 500ms 后执行搜索
  fetchSearchResults(query)
})
```

```typescript
// composables/useThrottle.ts
import { ref } from 'vue'

export function useThrottle<T extends (...args: any[]) => any>(
  fn: T,
  limit: number = 100
) {
  const inThrottle = ref(false)

  return (...args: Parameters<T>): ReturnType<T> | void => {
    if (!inThrottle.value) {
      fn(...args)
      inThrottle.value = true
      setTimeout(() => {
        inThrottle.value = false
      }, limit)
    }
  }
}

// 使用
const handleScroll = useThrottle(() => {
  // 最多每 100ms 执行一次
  checkScrollPosition()
}, 100)

window.addEventListener('scroll', handleScroll)
```

### 4.2 图片懒加载（运行期部分）

```typescript
// composables/useLazyImage.ts
import { ref, onMounted, onUnmounted } from 'vue'

export function useLazyImage(
  imgRef: Ref<HTMLImageElement | undefined>,
  src: string
) {
  const loaded = ref(false)
  const error = ref<Error | null>(null)
  let observer: IntersectionObserver | null = null

  onMounted(() => {
    if (!imgRef.value) return

    // 运行期：监听元素是否进入视口
    observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          // 进入视口后加载真实图片
          loadImage()
          observer?.disconnect()
        }
      })
    }, {
      rootMargin: '50px' // 提前 50px 开始加载
    })

    observer.observe(imgRef.value)
  })

  onUnmounted(() => {
    observer?.disconnect()
  })

  const loadImage = () => {
    const img = new Image()
    img.onload = () => {
      loaded.value = true
      if (imgRef.value) {
        imgRef.value.src = src
      }
    }
    img.onerror = (e) => {
      error.value = new Error('Failed to load image')
    }
    img.src = src
  }

  return {
    loaded,
    error
  }
}
```

### 4.3 虚拟滚动

```typescript
// composables/useVirtualScroll.ts
import { ref, computed, onMounted, onUnmounted } from 'vue'

interface UseVirtualScrollOptions {
  itemHeight: number
  overscan?: number
}

export function useVirtualScroll<T>(
  list: Ref<T[]>,
  containerRef: Ref<HTMLElement | undefined>,
  options: UseVirtualScrollOptions
) {
  const { itemHeight, overscan = 5 } = options

  const scrollTop = ref(0)
  const containerHeight = ref(0)

  const visibleRange = computed(() => {
    const start = Math.floor(scrollTop.value / itemHeight)
    const visibleCount = Math.ceil(containerHeight.value / itemHeight)

    return {
      start: Math.max(0, start - overscan),
      end: Math.min(list.value.length, start + visibleCount + overscan)
    }
  })

  const visibleItems = computed(() => {
    const { start, end } = visibleRange.value
    return list.value.slice(start, end).map((item, index) => ({
      item,
      index: start + index,
      style: {
        position: 'absolute',
        top: `${(start + index) * itemHeight}px`,
        height: `${itemHeight}px`
      }
    }))
  })

  const totalHeight = computed(() => list.value.length * itemHeight)

  const handleScroll = () => {
    scrollTop.value = containerRef.value?.scrollTop || 0
  }

  onMounted(() => {
    containerHeight.value = containerRef.value?.clientHeight || 0
    containerRef.value?.addEventListener('scroll', handleScroll)
  })

  onUnmounted(() => {
    containerRef.value?.removeEventListener('scroll', handleScroll)
  })

  return {
    visibleItems,
    totalHeight,
    scrollTop
  }
}
```

---

## 五、错误处理

### 5.1 全局错误处理

```typescript
// utils/errorHandler.ts
import { ElMessage } from 'element-plus'

export class BusinessError extends Error {
  constructor(message: string, public code: number) {
    super(message)
    this.name = 'BusinessError'
  }
}

export class NetworkError extends Error {
  constructor(message: string = '网络错误') {
    super(message)
    this.name = 'NetworkError'
  }
}

export const handleError = (error: unknown): void => {
  if (error instanceof BusinessError) {
    ElMessage.error(`业务错误: ${error.message}`)
  } else if (error instanceof NetworkError) {
    ElMessage.error('网络连接失败，请检查网络')
  } else if (error instanceof Error) {
    ElMessage.error(error.message)
  } else {
    ElMessage.error('未知错误')
  }

  // 上报错误
  reportError(error)
}

const reportError = (error: unknown) => {
  // 发送到错误监控服务
  console.error('Error reported:', error)
}
```

### 5.2 Composable 中的错误处理

```typescript
// composables/useSafeAsync.ts
import { ref } from 'vue'
import { handleError } from '@/utils/errorHandler'

export function useSafeAsync<T>(
  fn: () => Promise<T>,
  options: {
    onError?: (error: unknown) => void
    errorMessage?: string
  } = {}
) {
  const { onError, errorMessage } = options
  const data = ref<T | null>(null)
  const loading = ref(false)
  const error = ref<unknown>(null)

  const execute = async (): Promise<void> => {
    loading.value = true
    error.value = null

    try {
      data.value = await fn()
    } catch (e) {
      error.value = e
      if (errorMessage) {
        ElMessage.error(errorMessage)
      }
      onError?.(e)
      handleError(e)
    } finally {
      loading.value = false
    }
  }

  return {
    data,
    loading,
    error,
    execute
  }
}
```

---

## 六、运行期检查清单

### 6.1 业务逻辑检查

- [ ] 业务逻辑是否在 Composables 中？
- [ ] 组件是否只负责 UI 和事件转发？
- [ ] Store 是否只管理全局状态？
- [ ] 是否有重复逻辑可以提取？

### 6.2 性能优化检查

- [ ] 高频事件是否使用了防抖/节流？
- [ ] 长列表是否使用了虚拟滚动？
- [ ] 图片懒加载是否实现？
- [ ] 计算属性是否合理使用？

### 6.3 错误处理检查

- [ ] 异步操作是否有错误处理？
- [ ] 是否有全局错误边界？
- [ ] 用户是否收到友好的错误提示？
- [ ] 错误是否被正确上报？

---

## 七、与其他阶段的衔接

```
渲染期输出                    运行期处理
    │                            │
    ▼                            ▼
┌─────────────┐            ┌─────────────┐
│  可交互的    │  ────────> │  用户交互    │
│  DOM 结构    │            │  状态更新    │
└─────────────┘            │  业务逻辑    │
                           │  错误处理    │
                           └─────────────┘
```

**运行期需要关注的衔接点**：
- 接收渲染期的可交互 DOM
- 处理用户交互事件
- 管理组件状态
- 执行业务逻辑
- 与传输期协作完成懒加载

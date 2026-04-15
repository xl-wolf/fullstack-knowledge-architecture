---
name: "前端工程化-构建期-Vue3"
description: "Vue 3 构建期特定规范。涵盖 Vue 组件规范、Pinia 配置、Vue Router 配置、Vue 特定的 ESLint 规则等。在配置 Vue 3 项目构建环境时调用。"
layer: "构建期-框架特定"
dependencies: ["前端工程化-基础规范", "前端工程化-构建期-基础"]
---

# Vue 3 构建期特定规范

## 定位

这是 Vue 3 项目的**框架特定配置层**，在基础规范和构建期基础之上，补充 Vue 特定的语法、配置和最佳实践。

## 依赖

- **基础层**: [前端工程化-基础规范](../前端工程化-基础规范/SKILL.md)
- **构建期基础**: [前端工程化-构建期-基础](../前端工程化-构建期-基础/SKILL.md)

---

## 一、Vue 3 特定配置

### 1.1 完整 vite.config.ts

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { resolve } from 'path'

// 可选插件
import vueJsx from '@vitejs/plugin-vue-jsx'           // JSX 支持
import viteImagemin from 'vite-plugin-imagemin'       // 图片压缩
import compression from 'vite-plugin-compression'     // Gzip/Brotli

export default defineConfig({
  plugins: [
    vue(),
    vueJsx(),  // 可选：如果需要 JSX
    viteImagemin(),
    compression({ algorithm: 'gzip' }),
    compression({ algorithm: 'brotliCompress' })
  ],

  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
      '@components': resolve(__dirname, 'src/components'),
      '@composables': resolve(__dirname, 'src/composables'),
      '@stores': resolve(__dirname, 'src/stores'),
      '@utils': resolve(__dirname, 'src/utils'),
      '@types': resolve(__dirname, 'src/types'),
      '@views': resolve(__dirname, 'src/views')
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
          'vue-vendor': ['vue', 'vue-router', 'pinia'],
          'ui-vendor': ['element-plus'],  // 或其他 UI 库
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
    include: ['vue', 'vue-router', 'pinia', 'element-plus']
  }
})
```

### 1.2 Vue 特定 TypeScript 配置

```json
// tsconfig.json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "jsx": "preserve"
  },
  "include": [
    "src/**/*.ts",
    "src/**/*.tsx",
    "src/**/*.vue"
  ],
  "exclude": ["node_modules", "dist"]
}
```

```typescript
// src/env.d.ts
/// <reference types="vite/client" />

declare module '*.vue' {
  import type { DefineComponent } from 'vue'
  const component: DefineComponent<{}, {}, any>
  export default component
}

declare module '*.scss' {
  const content: { [className: string]: string }
  export default content
}
```

---

## 二、Vue 组件规范

### 2.1 组件代码组织顺序

```vue
<script setup lang="ts">
// ============================================
// 1. 类型导入
// ============================================
import type { Project } from '@/types/project'

// ============================================
// 2. Vue API 导入
// ============================================
import { ref, computed, onMounted, watch } from 'vue'

// ============================================
// 3. 第三方库导入
// ============================================
import { useRoute, useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'

// ============================================
// 4. 本地模块导入
// ============================================
import { useProject } from '@/composables/useProject'
import { useUserStore } from '@/stores/user'

// ============================================
// 5. Props/Emits 定义
// ============================================
interface Props {
  projectId: number
  readonly?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  readonly: false
})

const emit = defineEmits<{
  (e: 'update', id: number): void
  (e: 'delete', id: number): void
}>()

// ============================================
// 6. 使用 Composable
// ============================================
const {
  projectList,
  loading,
  fetchProjects
} = useProject()

const userStore = useUserStore()

// ============================================
// 7. 本地状态
// ============================================
const dialogVisible = ref(false)
const selectedProject = ref<Project | null>(null)

// ============================================
// 8. 计算属性
// ============================================
const filteredList = computed(() => {
  return projectList.value.filter(p => p.status === 'active')
})

// ============================================
// 9. 监听
// ============================================
watch(() => props.projectId, (newId) => {
  if (newId) {
    fetchProjectDetail(newId)
  }
})

// ============================================
// 10. 方法
// ============================================
const handleCreate = async () => {
  // ...
}

// ============================================
// 11. 生命周期
// ============================================
onMounted(() => {
  fetchProjects(1)
})
</script>

<template>
  <!-- 模板内容 -->
</template>

<style lang="scss" scoped>
// ============================================
// 样式导入 - 在 style 标签内使用 @use
// ============================================
@use './index.scss' as *;
</style>

### 2.2 Props 定义规范

```typescript
// ✅ 使用 interface + withDefaults
interface Props {
  title: string
  count?: number
  items: string[]
  config?: Record<string, any>
}

const props = withDefaults(defineProps<Props>(), {
  count: 0,
  config: () => ({})
})

// ✅ 复杂类型使用 validator
interface Props {
  status: 'pending' | 'success' | 'error'
  user: User | null
}

const props = defineProps<{
  status: {
    type: String as PropType<'pending' | 'success' | 'error'>,
    required: true,
    validator: (value: string) => {
      return ['pending', 'success', 'error'].includes(value)
    }
  }
}>()
```

### 2.3 Emits 定义规范

```typescript
// ✅ 使用类型定义
const emit = defineEmits<{
  (e: 'update', id: number): void
  (e: 'change', value: string, oldValue: string): void
  (e: 'submit', data: FormData): Promise<boolean>
}>()

// 使用
emit('update', 123)
emit('change', 'new', 'old')
const success = await emit('submit', formData)
```

---

## 三、ESLint Vue 特定配置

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
    'plugin:vue/vue3-recommended',
    '@vue/typescript/recommended',
    'plugin:prettier/recommended'
  ],
  parser: 'vue-eslint-parser',
  parserOptions: {
    ecmaVersion: 2021,
    parser: '@typescript-eslint/parser',
    sourceType: 'module'
  },
  plugins: ['@typescript-eslint', 'vue'],
  rules: {
    // Vue 特定规则
    'vue/multi-word-component-names': 'off',
    'vue/require-default-prop': 'off',
    'vue/require-prop-types': 'error',
    'vue/html-self-closing': ['error', {
      html: { void: 'always', normal: 'never', component: 'always' }
    }],
    'vue/max-attributes-per-line': ['error', {
      singleline: 3,
      multiline: 1
    }],
    'vue/singleline-html-element-content-newline': 'off',
    'vue/multiline-html-element-content-newline': 'off',
    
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

## 四、Pinia Store 配置

### 4.1 Store 文件结构

```typescript
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { UserInfo, LoginParams } from '@/types'
import * as authApi from '@/api/auth'

export const useUserStore = defineStore('user', () => {
  // State
  const token = ref<string>(localStorage.getItem('token') || '')
  const userInfo = ref<UserInfo | null>(null)
  const loading = ref(false)

  // Getters
  const isLoggedIn = computed(() => !!token.value)
  const username = computed(() => 
    userInfo.value?.nickname || userInfo.value?.username || ''
  )

  // Actions
  const setToken = (newToken: string) => {
    token.value = newToken
    localStorage.setItem('token', newToken)
  }

  const login = async (params: LoginParams) => {
    loading.value = true
    try {
      const res = await authApi.login(params)
      setToken(res.data.accessToken)
      userInfo.value = {
        id: res.data.userId,
        username: res.data.username,
        nickname: res.data.nickname
      }
    } finally {
      loading.value = false
    }
  }

  const logout = async () => {
    try {
      await authApi.logout()
    } finally {
      token.value = ''
      userInfo.value = null
      localStorage.removeItem('token')
    }
  }

  return {
    token,
    userInfo,
    loading,
    isLoggedIn,
    username,
    setToken,
    login,
    logout
  }
})
```

### 4.2 Store 与 Composable 职责划分

| 场景 | 使用 Store | 使用 Composable |
|------|-----------|----------------|
| 用户登录状态 | ✅ | ❌ |
| 主题设置 | ✅ | ❌ |
| 当前项目列表 | ❌ | ✅ |
| 表单数据 | ❌ | ✅ |
| 购物车数据 | ✅ | ❌ |

---

## 五、Vue Router 配置

### 5.1 路由配置规范

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import { useUserStore } from '@/stores/user'
import type { RouteRecordRaw } from 'vue-router'

const routes: RouteRecordRaw[] = [
  {
    path: '/login',
    name: 'Login',
    component: () => import('@/views/login/index.vue'),
    meta: { public: true, title: '登录' }
  },
  {
    path: '/',
    name: 'Layout',
    component: () => import('@/layouts/MainLayout.vue'),
    redirect: '/dashboard',
    children: [
      {
        path: 'dashboard',
        name: 'Dashboard',
        component: () => import('@/views/dashboard/index.vue'),
        meta: { title: '首页', icon: 'dashboard' }
      },
      {
        path: 'projects',
        name: 'Projects',
        component: () => import('@/views/projects/index.vue'),
        meta: { title: '项目管理', icon: 'project' }
      },
      {
        path: 'projects/:id',
        name: 'ProjectDetail',
        component: () => import('@/views/projects/detail.vue'),
        meta: { title: '项目详情', hidden: true },
        props: true
      }
    ]
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'NotFound',
    component: () => import('@/views/error/404.vue'),
    meta: { public: true }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes,
  scrollBehavior() {
    return { top: 0 }
  }
})

// 路由守卫
router.beforeEach((to, from, next) => {
  const userStore = useUserStore()
  
  document.title = to.meta.title ? `${to.meta.title} - 系统` : '系统'
  
  if (to.meta.public) {
    next()
    return
  }
  
  if (!userStore.isLoggedIn) {
    next('/login')
    return
  }
  
  next()
})

export default router
```

---

## 六、目录结构（Vue 特定）

```
src/
├── api/                    # API 接口
├── components/            # 组件
│   ├── common/           # 通用组件
│   └── business/         # 业务组件
├── composables/          # Vue Composables（Vue 特定）
│   ├── useProject.ts
│   ├── useUser.ts
│   └── useAuth.ts
├── layouts/              # 布局组件（Vue 特定）
│   ├── MainLayout.vue
│   └── BlankLayout.vue
├── router/               # 路由配置（Vue 特定）
│   └── index.ts
├── stores/               # Pinia Store
│   ├── user.ts
│   └── app.ts
├── styles/               # 全局样式
├── types/                # TypeScript 类型
├── utils/                # 工具函数
├── views/                # 页面视图（Vue 特定）
│   ├── login/
│   │   ├── index.vue
│   │   └── index.scss
│   └── projects/
│       ├── index.vue
│       └── index.scss
├── App.vue               # 根组件（Vue 特定）
└── main.ts               # 入口文件
```

---

## 七、package.json（Vue 特定依赖）

```json
{
  "dependencies": {
    "vue": "^3.4.0",
    "vue-router": "^4.2.0",
    "pinia": "^2.1.0",
    "axios": "^1.6.0",
    "element-plus": "^2.4.0",
    "@element-plus/icons-vue": "^2.3.0"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.0.0",
    "@vitejs/plugin-vue-jsx": "^5.0.0",
    "vue-tsc": "^1.8.0",
    "vite": "^5.0.0",
    "typescript": "~5.3.0",
    "sass": "^1.69.0"
  }
}
```

---

## 八、与上层技能包的关系

```
基础层
    │
    ▼
构建期基础层
    │
    ▼
构建期 Vue 特定层（本技能包）
├── Vue 插件配置 (@vitejs/plugin-vue)
├── Vue ESLint 规则 (plugin:vue/vue3)
├── Vue 组件规范 (<script setup>)
├── Pinia Store 规范
├── Vue Router 配置
└── Composables 规范
    │
    ▼
运行期 Vue 特定层
└── Composables 实现细节
```

**使用方式：**

1. 首先应用基础层规范
2. 然后应用构建期基础层配置
3. 最后应用本 Vue 特定层配置
4. 结合运行期技能包完成完整开发规范

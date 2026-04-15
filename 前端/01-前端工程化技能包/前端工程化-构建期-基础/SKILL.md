---
name: "前端工程化-构建期-基础"
description: "前端构建期通用配置规范。涵盖Vite基础配置、ESLint/Prettier通用配置、构建优化策略等。适用于Vue、React等各种前端框架的构建配置。"
layer: "构建期-基础"
dependencies: ["前端工程化-基础规范"]
---

# 前端构建期基础规范

## 定位

这是构建期的**通用配置层**，适用于所有使用 Vite 作为构建工具的前端项目（Vue、React 等）。

## 依赖

- **基础层**: [前端工程化-基础规范](../前端工程化-基础规范/SKILL.md)

---

## 一、Vite 基础配置

### 1.1 通用 vite.config.ts

```typescript
import { defineConfig } from 'vite'
import { resolve } from 'path'

// 根据项目类型导入对应插件
// import vue from '@vitejs/plugin-vue'           // Vue 项目
// import react from '@vitejs/plugin-react'       // React 项目

export default defineConfig({
  // ============ 路径解析 ============
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
      '@components': resolve(__dirname, 'src/components'),
      '@utils': resolve(__dirname, 'src/utils'),
      '@types': resolve(__dirname, 'src/types')
    }
  },

  // ============ 开发服务器 ============
  server: {
    port: 3000,
    open: true,
    cors: true,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  },

  // ============ 构建配置 ============
  build: {
    target: 'es2020',
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: true,
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,      // 生产环境移除 console
        drop_debugger: true      // 生产环境移除 debugger
      }
    },
    rollupOptions: {
      output: {
        // 代码分割策略
        manualChunks: {
          // 将第三方库分割到单独 chunk
          vendor: ['axios', 'dayjs'],
          // UI 库单独分割（根据项目调整）
          // ui: ['element-plus']     // Vue
          // ui: ['antd']             // React
        },
        // 资源文件命名
        entryFileNames: 'js/[name]-[hash].js',
        chunkFileNames: 'js/[name]-[hash].js',
        assetFileNames: (assetInfo) => {
          const info = assetInfo.name.split('.')
          const ext = info[info.length - 1]
          if (/\.(png|jpe?g|gif|svg|webp|ico)$/i.test(assetInfo.name)) {
            return 'img/[name]-[hash][extname]'
          }
          if (/\.(woff2?|eot|ttf|otf)$/i.test(assetInfo.name)) {
            return 'fonts/[name]-[hash][extname]'
          }
          if (ext === 'css') {
            return 'css/[name]-[hash][extname]'
          }
          return '[ext]/[name]-[hash][extname]'
        }
      }
    }
  },

  // ============ CSS 配置 ============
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

  // ============ 优化配置 ============
  optimizeDeps: {
    include: [
      'axios',
      'dayjs'
      // 根据项目添加
    ]
  }
})
```

### 1.2 环境变量配置

```typescript
// .env.development
NODE_ENV=development
VITE_APP_TITLE=开发环境
VITE_API_BASE_URL=/api
VITE_APP_DEBUG=true

// .env.production
NODE_ENV=production
VITE_APP_TITLE=生产环境
VITE_API_BASE_URL=https://api.example.com
VITE_APP_DEBUG=false

// .env.test
NODE_ENV=test
VITE_APP_TITLE=测试环境
VITE_API_BASE_URL=https://test-api.example.com
```

```typescript
// src/env.d.ts
/// <reference types="vite/client" />

declare module '*.vue' {
  import type { DefineComponent } from 'vue'
  const component: DefineComponent<{}, {}, any>
  export default component
}

interface ImportMetaEnv {
  readonly VITE_APP_TITLE: string
  readonly VITE_API_BASE_URL: string
  readonly VITE_APP_DEBUG: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

---

## 二、ESLint 通用配置

### 2.1 基础 ESLint 配置

```javascript
// .eslintrc.cjs - 通用基础配置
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
  plugins: ['@typescript-eslint'],
  rules: {
    // ============ TypeScript 规则 ============
    '@typescript-eslint/no-explicit-any': 'error',
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/explicit-module-boundary-types': 'off',
    '@typescript-eslint/no-non-null-assertion': 'warn',
    
    // ============ 通用规则 ============
    'no-console': process.env.NODE_ENV === 'production' ? 'warn' : 'off',
    'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off',
    'no-unused-vars': 'off',  // 使用 TypeScript 的规则
    'prefer-const': 'error',
    'no-var': 'error',
    'object-shorthand': 'error',
    'prefer-template': 'error'
  },
  ignorePatterns: ['dist', 'node_modules', '*.config.js']
}
```

### 2.2 框架特定扩展

Vue 项目在基础配置上扩展：

```javascript
// .eslintrc.cjs - Vue 项目
module.exports = {
  extends: [
    './.eslintrc.base.cjs',  // 继承基础配置
    'plugin:vue/vue3-recommended',
    '@vue/typescript/recommended'
  ],
  parser: 'vue-eslint-parser',
  parserOptions: {
    parser: '@typescript-eslint/parser'
  },
  rules: {
    // Vue 特定规则
    'vue/multi-word-component-names': 'off',
    'vue/require-default-prop': 'off',
    'vue/require-prop-types': 'error',
    'vue/html-self-closing': ['error', {
      html: { void: 'always', normal: 'never', component: 'always' }
    }]
  }
}
```

React 项目在基础配置上扩展：

```javascript
// .eslintrc.cjs - React 项目
module.exports = {
  extends: [
    './.eslintrc.base.cjs',  // 继承基础配置
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:react/jsx-runtime'  // React 17+ 不需要引入 React
  ],
  plugins: ['react', 'react-hooks'],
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
    'react/display-name': 'off'
  }
}
```

---

## 三、Prettier 配置

### 3.1 通用 Prettier 配置

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "none",
  "printWidth": 100,
  "arrowParens": "avoid",
  "endOfLine": "lf",
  "bracketSpacing": true,
  "jsxBracketSameLine": false,
  "vueIndentScriptAndStyle": true
}
```

### 3.2 .prettierignore

```
dist
node_modules
*.min.js
*.min.css
public
```

---

## 四、TypeScript 配置

### 4.1 基础 tsconfig.json

```json
{
  "compilerOptions": {
    // ============ 目标与模块 ============
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "preserve",
    
    // ============ 严格类型检查 ============
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    
    // ============ 代码质量 ============
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    
    // ============ 模块解析 ============
    "moduleResolution": "bundler",
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    },
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    
    // ============ 构建输出 ============
    "noEmit": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*.ts", "src/**/*.tsx"],
  "exclude": ["node_modules", "dist"]
}
```

### 4.2 Vue 项目扩展

```json
// tsconfig.json - Vue 项目
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "jsx": "preserve"
  },
  "include": ["src/**/*.ts", "src/**/*.tsx", "src/**/*.vue"]
}
```

### 4.3 React 项目扩展

```json
// tsconfig.json - React 项目
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "jsx": "react-jsx"  // React 17+ 新 JSX 转换
  }
}
```

---

## 五、构建优化策略

### 5.1 代码分割策略

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks(id) {
          // 将 node_modules 中的依赖分割
          if (id.includes('node_modules')) {
            // 大型库单独分割
            if (id.includes('echarts')) return 'echarts'
            if (id.includes('@wangeditor')) return 'editor'
            if (id.includes('lodash')) return 'lodash'
            
            // 其他依赖合并到 vendor
            return 'vendor'
          }
          
          // 按功能模块分割
          if (id.includes('/src/pages/dashboard/')) return 'dashboard'
          if (id.includes('/src/pages/reports/')) return 'reports'
        }
      }
    }
  }
})
```

### 5.2 资源优化插件

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import viteImagemin from 'vite-plugin-imagemin'
import compression from 'vite-plugin-compression'
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    // 图片压缩
    viteImagemin({
      gifsicle: { optimizationLevel: 7 },
      optipng: { optimizationLevel: 7 },
      mozjpeg: { quality: 80 },
      pngquant: { quality: [0.8, 0.9] }
    }),
    
    // Gzip 压缩
    compression({
      algorithm: 'gzip',
      ext: '.gz'
    }),
    
    // Brotli 压缩
    compression({
      algorithm: 'brotliCompress',
      ext: '.br'
    }),
    
    // 包体积分析（仅分析模式）
    process.env.ANALYZE && visualizer({
      open: true,
      gzipSize: true,
      brotliSize: true
    })
  ]
})
```

### 5.3 依赖预构建

```typescript
// vite.config.ts
export default defineConfig({
  optimizeDeps: {
    include: [
      // 大型依赖预构建
      'axios',
      'dayjs',
      'lodash-es'
    ],
    exclude: [
      // 不需要预构建的依赖
      'some-esm-only-lib'
    ]
  }
})
```

---

## 六、package.json 脚本

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vue-tsc --noEmit && vite build",  // Vue
    "build": "tsc && vite build",                // React
    "build:analyze": "cross-env ANALYZE=true vite build",
    "preview": "vite preview",
    "type-check": "vue-tsc --noEmit",            // Vue
    "type-check": "tsc --noEmit",                // React
    "lint": "eslint . --ext .ts,.tsx,.vue --fix",
    "lint:check": "eslint . --ext .ts,.tsx,.vue",
    "format": "prettier --write \"src/**/*.{ts,tsx,vue,scss,css}\"",
    "format:check": "prettier --check \"src/**/*.{ts,tsx,vue,scss,css}\""
  }
}
```

---

## 七、VS Code 配置

### 7.1 推荐扩展

```json
// .vscode/extensions.json
{
  "recommendations": [
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "bradlc.vscode-tailwindcss",
    "formulahendry.auto-rename-tag",
    "christian-kohler.path-intellisense"
  ]
}
```

### 7.2 工作区设置

```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.organizeImports": true
  },
  "editor.tabSize": 2,
  "editor.rulers": [100],
  "files.eol": "\n",
  "files.trimTrailingWhitespace": true,
  "typescript.tsdk": "node_modules/typescript/lib",
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

---

## 八、CI/CD 配置

### 8.1 GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint-and-build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Type check
        run: npm run type-check
      
      - name: Lint
        run: npm run lint:check
      
      - name: Format check
        run: npm run format:check
      
      - name: Build
        run: npm run build
      
      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist
```

---

## 九、与上下层的关系

```
基础层
├── 代码风格规范
├── 样式架构规范
├── TypeScript 基础
└── Git 工作流
    │
    ▼
构建期基础层（本技能包）
├── Vite 通用配置
├── ESLint/Prettier 配置
├── 构建优化策略
└── CI/CD 配置
    │
    ▼
框架特定层
├── Vue: @vitejs/plugin-vue, vue-eslint-parser
└── React: @vitejs/plugin-react, eslint-plugin-react
```

**使用方式：**

1. 所有 Vite 项目遵循本构建期基础规范
2. 根据框架类型（Vue/React）添加对应的插件和配置
3. 结合框架特定技能包完成完整配置

---
name: "前端工程化-传输期-性能优化"
description: "前端网络传输期性能优化规范。涵盖资源优化、HTTP缓存、CDN配置、压缩算法、懒加载策略等。在优化首屏加载、减少网络请求、配置缓存策略时调用。"
stage: "传输期"
---

# 前端网络传输期性能优化规范

## 角色定位
你是前端性能优化专家，专注于减少网络传输时间、优化资源加载策略、提升首屏体验。

## 阶段定义

**传输期**：资源从服务器传输到浏览器的阶段

**关注点**：
- 减少请求数量
- 减少传输体积
- 优化缓存策略
- 加速资源获取

**核心指标**：
- TTFB (Time To First Byte)
- FCP (First Contentful Paint)
- LCP (Largest Contentful Paint)
- 资源加载时间

---

## 一、资源优化

### 1.1 图片优化

**选择合适的图片格式**：

| 格式 | 适用场景 | 优势 |
|------|---------|------|
| WebP | 照片、复杂图像 | 体积小30-80% |
| AVIF | 新一代格式 | 体积更小，质量更好 |
| PNG | 透明背景、图标 | 无损压缩 |
| SVG | 图标、Logo | 矢量，无限缩放 |
| JPEG | 照片 | 广泛兼容 |

**图片压缩策略**：

```typescript
// vite.config.ts - 使用 vite-plugin-imagemin
import { defineConfig } from 'vite'
import viteImagemin from 'vite-plugin-imagemin'

export default defineConfig({
  plugins: [
    viteImagemin({
      gifsicle: { optimizationLevel: 7 },
      optipng: { optimizationLevel: 7 },
      mozjpeg: { quality: 80 },
      pngquant: { quality: [0.8, 0.9] },
      svgo: {
        plugins: [
          { name: 'removeViewBox' },
          { name: 'removeEmptyAttrs', active: false }
        ]
      }
    })
  ]
})
```

**响应式图片**：

```vue
<template>
  <!-- 使用 srcset 提供多尺寸图片 -->
  <img
    :src="imageSrc"
    :srcset="`${imageSmall} 400w, ${imageMedium} 800w, ${imageLarge} 1200w`"
    sizes="(max-width: 600px) 400px, (max-width: 1000px) 800px, 1200px"
    alt="描述"
  />
</template>
```

### 1.2 字体优化

**字体加载策略**：

```css
/* 使用 font-display: swap 避免 FOIT */
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-weight: 400;
  font-display: swap; /* 关键：先显示后备字体 */
}

/* 预加载关键字体 */
```

```html
<!-- 在 <head> 中预加载关键字体 -->
<link rel="preload" href="/fonts/custom.woff2" as="font" type="font/woff2" crossorigin>
```

**字体子集化**：
- 只加载需要的字符（如中文字体只加载常用3500字）
- 使用工具：font-spider、subset-font

### 1.3 代码压缩

**Gzip/Brotli 压缩**：

```nginx
# nginx 配置
server {
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript text/xml;
    
    # Brotli 压缩（效果更好）
    brotli on;
    brotli_types text/plain text/css application/json application/javascript;
}
```

**构建时压缩**：

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import compression from 'vite-plugin-compression'

export default defineConfig({
  plugins: [
    compression({
      algorithm: 'gzip',
      ext: '.gz'
    }),
    compression({
      algorithm: 'brotliCompress',
      ext: '.br'
    })
  ]
})
```

---

## 二、HTTP 缓存策略

### 2.1 缓存类型

```
┌─────────────────────────────────────────────────────────────┐
│                     浏览器缓存决策流程                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Service Worker 缓存?  ──Yes──>  使用 SW 缓存              │
│           │                                                 │
│          No                                                 │
│           │                                                 │
│           ▼                                                 │
│  2. 强缓存有效?  ──Yes──>  使用本地缓存 (200 from cache)      │
│           │                                                 │
│          No                                                 │
│           │                                                 │
│           ▼                                                 │
│  3. 协商缓存有效? ──Yes──>  使用本地缓存 (304 Not Modified)   │
│           │                                                 │
│          No                                                 │
│           │                                                 │
│           ▼                                                 │
│  4. 从服务器获取新资源 (200)                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 强缓存配置

```nginx
# 静态资源 - 长期缓存（因为文件名有 hash）
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# HTML 文件 - 永不缓存（总是获取最新版本）
location ~* \.html$ {
    expires -1;
    add_header Cache-Control "no-store, no-cache, must-revalidate";
}

# API 响应 - 根据业务设置
location /api/ {
    expires 5m;
    add_header Cache-Control "public, must-revalidate";
}
```

### 2.3 协商缓存配置

```nginx
# ETag 和 Last-Modified
location ~* \.(js|css)$ {
    etag on;
    add_header Last-Modified $date_gmt;
}
```

### 2.4 缓存清理策略

**文件名哈希（推荐）**：

```
构建输出：
├── assets/
│   ├── index.a3f2b1c.js      # 内容变化，hash变化
│   ├── index.a3f2b1c.css
│   └── logo.8d2e4f.png
└── index.html                 # 无缓存或短期缓存
```

**Cache Busting**：

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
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
          return '[ext]/[name]-[hash][extname]'
        }
      }
    }
  }
})
```

---

## 三、CDN 配置

### 3.1 CDN 选择

| CDN 服务商 | 特点 | 适用场景 |
|-----------|------|---------|
| 阿里云 CDN | 国内节点多 | 国内用户为主 |
| 腾讯云 CDN | 性价比高 | 预算有限 |
| Cloudflare | 全球节点 | 海外用户 |
| jsDelivr | 开源免费 | 开源项目 |

### 3.2 静态资源 CDN 化

```typescript
// vite.config.ts
export default defineConfig({
  base: 'https://cdn.example.com/',  // CDN 地址
  build: {
    assetsDir: 'assets'
  }
})
```

### 3.3 第三方库 CDN 引入

```html
<!-- 使用 CDN 加载常用库，减少打包体积 -->
<script src="https://cdn.jsdelivr.net/npm/vue@3.4.0/dist/vue.global.js"></script>
<script src="https://cdn.jsdelivr.net/npm/vue-router@4.2.0/dist/vue-router.global.js"></script>
<script src="https://cdn.jsdelivr.net/npm/pinia@2.1.0/dist/pinia.iife.js"></script>
```

```typescript
// vite.config.ts - 配置外部依赖
export default defineConfig({
  build: {
    rollupOptions: {
      external: ['vue', 'vue-router', 'pinia'],
      output: {
        globals: {
          vue: 'Vue',
          'vue-router': 'VueRouter',
          pinia: 'Pinia'
        }
      }
    }
  }
})
```

---

## 四、资源预加载策略

### 4.1 预加载类型

```html
<!-- 1. Preload - 预加载当前页面需要的资源（高优先级） -->
<link rel="preload" href="/critical.js" as="script">
<link rel="preload" href="/hero-image.webp" as="image">

<!-- 2. Prefetch - 预加载下一页可能需要的资源（低优先级） -->
<link rel="prefetch" href="/next-page.js">

<!-- 3. Preconnect - 预建立连接 -->
<link rel="preconnect" href="https://api.example.com">

<!-- 4. DNS-Prefetch - 预解析 DNS -->
<link rel="dns-prefetch" href="https://cdn.example.com">

<!-- 5. Modulepreload - 预加载 ES Module -->
<link rel="modulepreload" href="/app.js">
```

### 4.2 Vue Router 懒加载 + Prefetch

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/',
    component: () => import('@/views/Home.vue')
  },
  {
    path: '/about',
    component: () => import('@/views/About.vue'),
    // 预加载下一页
    meta: { prefetch: true }
  }
]

// 预加载逻辑
router.afterEach((to) => {
  const matched = to.matched
    .filter(record => record.meta.prefetch)
    .map(record => record.components?.default)
  
  matched.forEach(component => {
    if (typeof component === 'function') {
      component() // 触发懒加载
    }
  })
})
```

---

## 五、懒加载策略（传输期视角）

### 5.1 图片懒加载（传输期部分）

**核心原则：不立即发起图片请求**

```vue
<template>
  <!-- 使用 data-src 代替 src，不立即请求 -->
  <img
    ref="imgRef"
    :data-src="imageSrc"
    :src="placeholder"
    alt="描述"
  />
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const props = defineProps<{
  imageSrc: string
}>()

const imgRef = ref<HTMLImageElement>()
const placeholder = 'data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7'

// 传输期：初始不加载真实图片
// 渲染期：显示占位符
// 运行期：进入视口后再加载（见运行期技能包）
</script>
```

### 5.2 组件懒加载

```typescript
// 路由懒加载 - 减少初始包体积
const routes = [
  {
    path: '/dashboard',
    component: () => import('@/views/Dashboard.vue')
  },
  {
    path: '/settings',
    component: () => import('@/views/Settings.vue')
  }
]
```

### 5.3 代码分割策略

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          // 按功能分割
          'vendor': ['vue', 'vue-router', 'pinia'],
          'ui': ['element-plus'],
          'utils': ['axios', 'dayjs', 'lodash-es'],
          'charts': ['echarts'],
          'editor': ['@wangeditor/editor']
        }
      }
    }
  }
})
```

---

## 六、HTTP/2 和 HTTP/3 优化

### 6.1 HTTP/2 优势

- **多路复用**：一个连接并行传输多个请求
- **头部压缩**：HPACK 压缩减少头部大小
- **服务器推送**：服务器主动推送资源

### 6.2 Nginx HTTP/2 配置

```nginx
server {
    listen 443 ssl http2;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # HTTP/2 推送（谨慎使用）
    http2_push /css/critical.css;
    http2_push /js/app.js;
}
```

### 6.3 HTTP/3 (QUIC)

```nginx
# Nginx 1.25+ 支持 HTTP/3
server {
    listen 443 quic reuseport;
    listen 443 ssl;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # 启用 0-RTT
    ssl_early_data on;
}
```

---

## 七、传输期检查清单

### 7.1 资源优化检查

- [ ] 图片是否使用了 WebP/AVIF 格式？
- [ ] 图片是否经过压缩？
- [ ] 字体是否使用了 font-display: swap？
- [ ] 是否启用了 Gzip/Brotli 压缩？
- [ ] 代码是否经过 Tree Shaking？

### 7.2 缓存策略检查

- [ ] 静态资源是否设置了长期缓存？
- [ ] HTML 是否设置了不缓存？
- [ ] 是否使用了文件名哈希？
- [ ] API 响应缓存是否合理？

### 7.3 网络优化检查

- [ ] 是否使用了 CDN？
- [ ] 是否配置了预加载关键资源？
- [ ] 是否配置了预连接？
- [ ] 是否启用了 HTTP/2？

---

## 八、与构建期和渲染期的衔接

```
构建期输出                    传输期处理                    渲染期输入
    │                            │                            │
    ▼                            ▼                            ▼
┌─────────────┐            ┌─────────────┐            ┌─────────────┐
│  构建后的    │  ────────> │  压缩/缓存   │  ────────> │  渲染所需    │
│  静态资源    │            │  CDN分发    │            │  资源        │
└─────────────┘            └─────────────┘            └─────────────┘
```

**传输期需要关注的衔接点**：
- 接收构建期的优化输出（Tree Shaking、代码分割）
- 为渲染期提供快速可得的资源
- 懒加载资源的占位符策略（与渲染期协作）

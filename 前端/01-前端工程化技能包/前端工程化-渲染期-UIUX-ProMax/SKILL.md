---
name: "前端工程化-渲染期-UIUX-ProMax"
description: "前端渲染期UI/UX最佳实践。涵盖CSS架构、组件设计、骨架屏、SSR/SSG、懒加载占位符等。在设计UI组件、优化渲染性能、提升用户体验时调用。"
layer: "渲染期"
dependencies: ["前端工程化-基础规范"]
---

# 前端渲染期 UI/UX 最佳实践

## 定位

这是渲染期的**UI/UX 最佳实践层**，专注于首屏渲染优化、视觉体验提升、组件设计模式。适用于 Vue 和 React 项目。

## 依赖

- **基础层**: [前端工程化-基础规范](../前端工程化-基础规范/SKILL.md) - 包含 CSS 基础规范

---

## 一、渲染性能优化

### 1.1 首屏渲染优化

```scss
// ✅ 关键 CSS 内联（首屏必需样式）
// 在 <head> 中内联关键 CSS
/* Critical CSS */
body { margin: 0; font-family: system-ui; }
.header { height: 64px; background: #fff; }
.hero { min-height: 100vh; display: flex; }

// 非关键 CSS 异步加载
<link rel="preload" href="/styles/main.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="/styles/main.css"></noscript>
```

```tsx
// ✅ 骨架屏组件
export const SkeletonCard = () => (
  <div className="skeleton-card">
    <div className="skeleton-card__image skeleton--pulse" />
    <div className="skeleton-card__content">
      <div className="skeleton-card__title skeleton--pulse" />
      <div className="skeleton-card__text skeleton--pulse" />
      <div className="skeleton-card__text skeleton--pulse" style={{ width: '60%' }} />
    </div>
  </div>
)

// 骨架屏样式
.skeleton--pulse {
  background: linear-gradient(
    90deg,
    #f0f0f0 25%,
    #e0e0e0 50%,
    #f0f0f0 75%
  );
  background-size: 200% 100%;
  animation: skeleton-pulse 1.5s ease-in-out infinite;
  border-radius: 4px;
}

@keyframes skeleton-pulse {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

### 1.2 图片懒加载与优化

```tsx
// ✅ 图片懒加载组件
import { useState, useRef, useEffect } from 'react'

interface LazyImageProps {
  src: string
  alt: string
  placeholder?: string
  className?: string
}

export const LazyImage: React.FC<LazyImageProps> = ({
  src,
  alt,
  placeholder = '/placeholder.png',
  className
}) => {
  const [isLoaded, setIsLoaded] = useState(false)
  const [isInView, setIsInView] = useState(false)
  const imgRef = useRef<HTMLImageElement>(null)

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setIsInView(true)
          observer.disconnect()
        }
      },
      { rootMargin: '50px' }
    )

    if (imgRef.current) {
      observer.observe(imgRef.current)
    }

    return () => observer.disconnect()
  }, [])

  return (
    <div ref={imgRef} className={`lazy-image ${className || ''}`}>
      {!isLoaded && (
        <div className="lazy-image__placeholder skeleton--pulse" />
      )}
      {isInView && (
        <img
          src={src}
          alt={alt}
          className="lazy-image__img"
          style={{ opacity: isLoaded ? 1 : 0 }}
          onLoad={() => setIsLoaded(true)}
        />
      )}
    </div>
  )
}
```

### 1.3 虚拟滚动（长列表优化）

```tsx
// ✅ 虚拟滚动组件
import { useRef, useState, useCallback } from 'react'

interface VirtualListProps<T> {
  items: T[]
  itemHeight: number
  renderItem: (item: T, index: number) => React.ReactNode
  overscan?: number
}

export function VirtualList<T>({
  items,
  itemHeight,
  renderItem,
  overscan = 5
}: VirtualListProps<T>) {
  const containerRef = useRef<HTMLDivElement>(null)
  const [scrollTop, setScrollTop] = useState(0)

  const totalHeight = items.length * itemHeight
  const containerHeight = containerRef.current?.clientHeight || 0

  const startIndex = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan)
  const endIndex = Math.min(
    items.length,
    Math.ceil((scrollTop + containerHeight) / itemHeight) + overscan
  )

  const visibleItems = items.slice(startIndex, endIndex)
  const offsetY = startIndex * itemHeight

  const handleScroll = useCallback((e: React.UIEvent<HTMLDivElement>) => {
    setScrollTop(e.currentTarget.scrollTop)
  }, [])

  return (
    <div
      ref={containerRef}
      className="virtual-list"
      onScroll={handleScroll}
    >
      <div className="virtual-list__spacer" style={{ height: totalHeight }}>
        <div
          className="virtual-list__content"
          style={{ transform: `translateY(${offsetY}px)` }}
        >
          {visibleItems.map((item, index) => (
            <div key={startIndex + index} style={{ height: itemHeight }}>
              {renderItem(item, startIndex + index)}
            </div>
          ))}
        </div>
      </div>
    </div>
  )
}
```

---

## 二、UI 组件设计模式

### 2.1 复合组件模式

```tsx
// ✅ 复合组件 - 灵活组合
import { createContext, useContext, useState } from 'react'

// Context
const TabsContext = createContext<{
  activeTab: string
  setActiveTab: (id: string) => void
} | null>(null)

// 根组件
export const Tabs: React.FC<{ defaultTab: string; children: React.ReactNode }> = ({
  defaultTab,
  children
}) => {
  const [activeTab, setActiveTab] = useState(defaultTab)
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  )
}

// 子组件
export const TabList: React.FC<{ children: React.ReactNode }> = ({ children }) => (
  <div className="tabs__list" role="tablist">{children}</div>
)

export const Tab: React.FC<{ id: string; children: React.ReactNode }> = ({
  id,
  children
}) => {
  const context = useContext(TabsContext)
  if (!context) throw new Error('Tab must be used within Tabs')
  
  const { activeTab, setActiveTab } = context
  const isActive = activeTab === id

  return (
    <button
      role="tab"
      aria-selected={isActive}
      className={`tabs__tab ${isActive ? 'tabs__tab--active' : ''}`}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  )
}

export const TabPanel: React.FC<{ id: string; children: React.ReactNode }> = ({
  id,
  children
}) => {
  const context = useContext(TabsContext)
  if (!context) throw new Error('TabPanel must be used within Tabs')
  
  const { activeTab } = context
  if (activeTab !== id) return null

  return (
    <div role="tabpanel" className="tabs__panel">
      {children}
    </div>
  )
}

// 使用
<Tabs defaultTab="general">
  <TabList>
    <Tab id="general">基本信息</Tab>
    <Tab id="settings">设置</Tab>
    <Tab id="security">安全</Tab>
  </TabList>
  <TabPanel id="general">基本信息内容</TabPanel>
  <TabPanel id="settings">设置内容</TabPanel>
  <TabPanel id="security">安全内容</TabPanel>
</Tabs>
```

### 2.2 Render Props 模式

```tsx
// ✅ Render Props - 逻辑复用
interface ToggleProps {
  children: (props: {
    on: boolean
    toggle: () => void
    setOn: (value: boolean) => void
  }) => React.ReactNode
  defaultOn?: boolean
}

export const Toggle: React.FC<ToggleProps> = ({ children, defaultOn = false }) => {
  const [on, setOn] = useState(defaultOn)
  const toggle = () => setOn(!on)

  return <>{children({ on, toggle, setOn })}</>
}

// 使用
<Toggle>
  {({ on, toggle }) => (
    <button onClick={toggle}>
      {on ? 'ON' : 'OFF'}
    </button>
  )}
</Toggle>
```

### 2.3 受控与非受控组件

```tsx
// ✅ 受控组件
interface InputProps {
  value: string
  onChange: (value: string) => void
}

export const ControlledInput: React.FC<InputProps> = ({ value, onChange }) => (
  <input
    value={value}
    onChange={(e) => onChange(e.target.value)}
    className="input"
  />
)

// ✅ 非受控组件（使用 ref）
import { useRef, forwardRef } from 'react'

interface UncontrolledInputProps {
  defaultValue?: string
  placeholder?: string
}

export const UncontrolledInput = forwardRef<HTMLInputElement, UncontrolledInputProps>(
  ({ defaultValue, placeholder }, ref) => (
    <input
      ref={ref}
      defaultValue={defaultValue}
      placeholder={placeholder}
      className="input"
    />
  )
)

// ✅ 混合模式
interface HybridInputProps {
  value?: string
  defaultValue?: string
  onChange?: (value: string) => void
}

export const HybridInput: React.FC<HybridInputProps> = ({
  value,
  defaultValue,
  onChange
}) => {
  const isControlled = value !== undefined
  const [internalValue, setInternalValue] = useState(defaultValue || '')

  const handleChange = (newValue: string) => {
    if (!isControlled) {
      setInternalValue(newValue)
    }
    onChange?.(newValue)
  }

  return (
    <input
      value={isControlled ? value : internalValue}
      onChange={(e) => handleChange(e.target.value)}
      className="input"
    />
  )
}
```

---

## 三、动画与过渡

### 3.1 CSS 过渡动画

```scss
// ✅ 平滑过渡
.fade-enter {
  opacity: 0;
  transform: translateY(10px);
}

.fade-enter-active {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 300ms ease, transform 300ms ease;
}

.fade-exit {
  opacity: 1;
  transform: translateY(0);
}

.fade-exit-active {
  opacity: 0;
  transform: translateY(-10px);
  transition: opacity 200ms ease, transform 200ms ease;
}

// ✅ 微交互
.btn {
  transition: all 200ms ease;
  
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }
  
  &:active {
    transform: translateY(0);
  }
}

// ✅ 加载动画
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.spinner {
  animation: spin 1s linear infinite;
}
```

### 3.2 React Transition Group

```tsx
// ✅ 列表过渡动画
import { CSSTransition, TransitionGroup } from 'react-transition-group'

interface ListItem {
  id: string
  text: string
}

export const AnimatedList: React.FC<{ items: ListItem[] }> = ({ items }) => (
  <TransitionGroup className="list">
    {items.map((item) => (
      <CSSTransition
        key={item.id}
        timeout={300}
        classNames="list-item"
      >
        <div className="list-item">{item.text}</div>
      </CSSTransition>
    ))}
  </TransitionGroup>
)

// 对应 CSS
.list-item-enter {
  opacity: 0;
  transform: translateX(-20px);
}

.list-item-enter-active {
  opacity: 1;
  transform: translateX(0);
  transition: all 300ms ease;
}

.list-item-exit {
  opacity: 1;
}

.list-item-exit-active {
  opacity: 0;
  transform: translateX(20px);
  transition: all 300ms ease;
}
```

---

## 四、响应式设计

### 4.1 断点系统

```scss
// ✅ 移动优先响应式
// 基础样式（移动端）
.card {
  padding: 16px;
  font-size: 14px;
}

// 平板
@media (min-width: 768px) {
  .card {
    padding: 24px;
    font-size: 16px;
  }
}

// 桌面
@media (min-width: 1024px) {
  .card {
    padding: 32px;
  }
}

// 大屏
@media (min-width: 1280px) {
  .card {
    max-width: 1200px;
    margin: 0 auto;
  }
}
```

### 4.2 CSS Grid 布局

```scss
// ✅ 响应式网格
.grid {
  display: grid;
  gap: 16px;
  
  // 移动端：单列
  grid-template-columns: 1fr;
  
  // 平板：两列
  @media (min-width: 768px) {
    grid-template-columns: repeat(2, 1fr);
  }
  
  // 桌面：三列
  @media (min-width: 1024px) {
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }
  
  // 大屏：四列
  @media (min-width: 1280px) {
    grid-template-columns: repeat(4, 1fr);
  }
}

// ✅ 自适应网格
.auto-grid {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
}
```

---

## 五、无障碍设计 (a11y)

### 5.1 语义化 HTML

```tsx
// ✅ 正确的语义化
<nav aria-label="主导航">
  <ul>
    <li><a href="/">首页</a></li>
    <li><a href="/about">关于</a></li>
  </ul>
</nav>

<main>
  <article>
    <header>
      <h1>文章标题</h1>
      <time dateTime="2024-01-15">2024年1月15日</time>
    </header>
    <section>
      <h2>章节标题</h2>
      <p>内容...</p>
    </section>
  </article>
</main>

<footer>
  <p>&copy; 2024 公司名称</p>
</footer>
```

### 5.2 ARIA 属性

```tsx
// ✅ 按钮
<button
  aria-label="关闭对话框"
  aria-pressed={isPressed}
  onClick={handleClose}
>
  <CloseIcon />
</button>

// ✅ 模态框
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title"
  aria-describedby="dialog-desc"
>
  <h2 id="dialog-title">确认删除</h2>
  <p id="dialog-desc">此操作不可撤销</p>
</div>

// ✅ 进度条
<div
  role="progressbar"
  aria-valuenow={progress}
  aria-valuemin={0}
  aria-valuemax={100}
  aria-label="加载进度"
>
  <div style={{ width: `${progress}%` }} />
</div>
```

### 5.3 键盘导航

```scss
// ✅ 焦点样式
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

// ✅ 跳过链接
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: #000;
  color: #fff;
  padding: 8px;
  z-index: 100;
  
  &:focus {
    top: 0;
  }
}
```

---

## 六、暗黑模式

### 6.1 CSS 变量方案

```scss
// ✅ 暗黑模式变量
:root {
  // 亮色主题（默认）
  --bg-primary: #ffffff;
  --bg-secondary: #f5f5f5;
  --text-primary: #1a1a1a;
  --text-secondary: #666666;
  --border-color: #e0e0e0;
  --color-primary: #1890ff;
}

[data-theme="dark"] {
  // 暗色主题
  --bg-primary: #1a1a1a;
  --bg-secondary: #2a2a2a;
  --text-primary: #ffffff;
  --text-secondary: #a0a0a0;
  --border-color: #404040;
  --color-primary: #40a9ff;
}

// 使用变量
.card {
  background: var(--bg-primary);
  color: var(--text-primary);
  border: 1px solid var(--border-color);
}
```

### 6.2 系统偏好检测

```scss
// ✅ 跟随系统主题
@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) {
    --bg-primary: #1a1a1a;
    --bg-secondary: #2a2a2a;
    --text-primary: #ffffff;
    --text-secondary: #a0a0a0;
  }
}
```

---

## 七、性能监控

### 7.1 Core Web Vitals 监控

```typescript
// ✅ Web Vitals 监控
export function reportWebVitals(metric: {
  id: string
  name: string
  value: number
  delta?: number
}) {
  // 发送到分析服务
  console.log(metric)
  
  // 示例：发送到 Google Analytics
  if (window.gtag) {
    window.gtag('event', metric.name, {
      event_category: 'Web Vitals',
      value: Math.round(metric.value),
      event_label: metric.id,
      non_interaction: true
    })
  }
}

// 在入口文件使用
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals'

getCLS(reportWebVitals)
getFID(reportWebVitals)
getFCP(reportWebVitals)
getLCP(reportWebVitals)
getTTFB(reportWebVitals)
```

---

## 八、与上下层的关系

```
基础层
├── 样式架构规范（BEM、CSS变量）
└── 代码风格规范
    │
    ▼
渲染期 UI/UX 层（本技能包）
├── 首屏渲染优化（骨架屏、懒加载）
├── 组件设计模式（复合组件、Render Props）
├── 动画与过渡
├── 响应式设计
├── 无障碍设计
└── 性能监控
    │
    ▼
框架特定层
├── Vue: Transition、KeepAlive
└── React: React Transition Group
```

**使用方式：**

1. 首先应用基础层样式规范
2. 然后应用本渲染期 UI/UX 最佳实践
3. 结合框架特定动画库完成完整体验

﻿---
name: ui-ux-pro-max
description: "UI/UX 设计智能。50 种风格、21 套配色、50 组字体搭配、20 种图表、8 个技术栈（React、Next.js、Vue、Svelte、SwiftUI、React Native、Flutter、Tailwind）。动作：plan、build、create、design、implement、review、fix、improve、optimize、enhance、refactor、check UI/UX code。项目：website、landing page、dashboard、admin panel、e-commerce、SaaS、portfolio、blog、mobile app、.html、.tsx、.vue、.svelte。元素：button、modal、navbar、sidebar、card、table、form、chart。风格：glassmorphism、claymorphism、minimalism、brutalism、neumorphism、bento grid、dark mode、responsive、skeuomorphism、flat design。主题：color palette、accessibility、animation、layout、typography、font pairing、spacing、hover、shadow、gradient。"
---

# UI/UX Pro Max - 设计智能

可搜索的 UI 风格、配色方案、字体搭配、图表类型、产品推荐、UX 指南以及特定技术栈最佳实践数据库。

## 先决条件

检查是否已安装 Python：

```bash
python3 --version || python --version
```

若未安装 Python，请根据用户系统安装：

**macOS：**
```bash
brew install python3
```

**Ubuntu/Debian：**
```bash
sudo apt update && sudo apt install python3
```

**Windows：**
```powershell
winget install Python.Python.3.12
```

---

## 如何使用此技能

当用户请求 UI/UX 工作（design、build、create、implement、review、fix、improve）时，按以下流程执行：

### Step 1: 分析用户需求

从用户请求中提取关键信息：
- **产品类型**：SaaS、e-commerce、portfolio、dashboard、landing page 等
- **风格关键词**：minimal、playful、professional、elegant、dark mode 等
- **行业**：healthcare、fintech、gaming、education 等
- **技术栈**：React、Vue、Next.js，或默认 `html-tailwind`

### Step 2: 搜索相关域

多次使用 `search.py` 获取完整信息，直到上下文足够。

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<keyword>" --domain <domain> [-n <max_results>]
```

**推荐搜索顺序：**

1. **Product** - 获取产品类型的风格推荐
2. **Style** - 获取详细风格指南（颜色、效果、框架）
3. **Typography** - 获取含 Google Fonts 引用的字体搭配
4. **Color** - 获取配色方案（Primary、Secondary、CTA、Background、Text、Border）
5. **Landing** - 获取页面结构（若为落地页）
6. **Chart** - 获取图表推荐（若为仪表盘/分析）
7. **UX** - 获取最佳实践与反模式
8. **Stack** - 获取栈相关指南（默认：html-tailwind）

### Step 3: 技术栈指南（默认：html-tailwind）

若用户未指定技术栈，**默认使用 `html-tailwind`**。

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<keyword>" --stack html-tailwind
```

可用技术栈：`html-tailwind`、`react`、`nextjs`、`vue`、`svelte`、`swiftui`、`react-native`、`flutter`

---

## 搜索参考

### 可用 Domain

| Domain | 用途 | 示例关键词 |
|--------|------|------------|
| `product` | 产品类型推荐 | SaaS、e-commerce、portfolio、healthcare、beauty、service |
| `style` | UI 风格、颜色、效果 | glassmorphism、minimalism、dark mode、brutalism |
| `typography` | 字体搭配、Google Fonts | elegant、playful、professional、modern |
| `color` | 按产品类型配色 | saas、ecommerce、healthcare、beauty、fintech、service |
| `landing` | 页面结构、CTA 策略 | hero、hero-centric、testimonial、pricing、social-proof |
| `chart` | 图表类型、库推荐 | trend、comparison、timeline、funnel、pie |
| `ux` | 最佳实践、反模式 | animation、accessibility、z-index、loading |
| `prompt` | AI 提示词、CSS 关键词 | (style name) |

### 可用技术栈

| Stack | 关注点 |
|-------|--------|
| `html-tailwind` | Tailwind 工具类、响应式、a11y（默认） |
| `react` | State、hooks、性能、patterns |
| `nextjs` | SSR、路由、图片、API routes |
| `vue` | Composition API、Pinia、Vue Router |
| `svelte` | Runes、stores、SvelteKit |
| `swiftui` | Views、State、Navigation、Animation |
| `react-native` | Components、Navigation、Lists |
| `flutter` | Widgets、State、Layout、Theming |

---

## 示例工作流

**用户需求：**“为专业护肤服务制作落地页”

**AI 应该：**

```bash
# 1. Search product type
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service" --domain product

# 2. Search style (based on industry: beauty, elegant)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "elegant minimal soft" --domain style

# 3. Search typography
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "elegant luxury" --domain typography

# 4. Search color palette
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness" --domain color

# 5. Search landing page structure
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "hero-centric social-proof" --domain landing

# 6. Search UX guidelines
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "animation" --domain ux
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "accessibility" --domain ux

# 7. Search stack guidelines (default: html-tailwind)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "layout responsive" --stack html-tailwind
```

**然后：**综合所有搜索结果并实现设计。

---

## 获得更好结果的提示

1. **关键词要具体** - “healthcare SaaS dashboard” > “app”
2. **多次搜索** - 不同关键词会揭示不同洞察
3. **组合域** - Style + Typography + Color = 完整设计体系
4. **始终检查 UX** - 搜索“animation”“z-index”“accessibility”以避免常见问题
5. **使用 stack 参数** - 获取实现层面的最佳实践
6. **迭代** - 首次搜索不匹配就更换关键词

---

## 专业 UI 常见规则

这些是经常被忽视、会让 UI 看起来不专业的问题：

### 图标与视觉元素

| 规则 | 建议 | 不建议 |
|------|------|--------|
| **不要用 emoji 作为图标** | 使用 SVG 图标（Heroicons、Lucide、Simple Icons） | 使用类似 ðŸŽ¨ ðŸš€ âš™ï¸ 的 emoji 作为 UI 图标 |
| **稳定的悬停状态** | 悬停时使用颜色/透明度过渡 | 使用会导致布局位移的缩放变换 |
| **正确的品牌 Logo** | 从 Simple Icons 查找官方 SVG | 猜测或使用错误的 Logo 路径 |
| **一致的图标尺寸** | 使用固定 viewBox（24x24）且 w-6 h-6 | 随意混用不同图标尺寸 |

### 交互与光标

| 规则 | 建议 | 不建议 |
|------|------|--------|
| **光标指针** | 给所有可点击/可悬停卡片加 `cursor-pointer` | 交互元素保持默认光标 |
| **悬停反馈** | 提供明确的视觉反馈（颜色、阴影、边框） | 元素可交互但无任何提示 |
| **平滑过渡** | 使用 `transition-colors duration-200` | 状态瞬变或过慢（>500ms） |

### 明暗模式对比度

| 规则 | 建议 | 不建议 |
|------|------|--------|
| **玻璃卡片浅色模式** | 使用 `bg-white/80` 或更高不透明度 | 使用 `bg-white/10`（过透明） |
| **浅色文本对比** | 文本使用 `#0F172A`（slate-900） | 正文使用 `#94A3B8`（slate-400） |
| **浅色弱化文本** | 最少使用 `#475569`（slate-600） | 使用 gray-400 或更浅颜色 |
| **边框可见性** | 浅色模式使用 `border-gray-200` | 使用 `border-white/10`（不可见） |

### 布局与间距

| 规则 | 建议 | 不建议 |
|------|------|--------|
| **悬浮导航栏** | 添加 `top-4 left-4 right-4` 间距 | 导航栏贴边 `top-0 left-0 right-0` |
| **内容内边距** | 预留固定导航栏高度 | 让内容被固定元素遮挡 |
| **一致的最大宽度** | 使用统一的 `max-w-6xl` 或 `max-w-7xl` | 混用不同容器宽度 |

---

## 交付前检查清单

在交付 UI 代码前，请核对以下项目：

### 视觉质量
- [ ] 不使用 emoji 作为图标（改用 SVG）
- [ ] 所有图标来自一致的图标库（Heroicons/Lucide）
- [ ] 品牌 Logo 正确（从 Simple Icons 验证）
- [ ] 悬停状态不引起布局位移
- [ ] 直接使用主题色（bg-primary），不要用 var() 包装

### 交互
- [ ] 所有可点击元素都有 `cursor-pointer`
- [ ] 悬停状态提供清晰的视觉反馈
- [ ] 过渡平滑（150-300ms）
- [ ] 键盘导航的焦点状态可见

### 明暗模式
- [ ] 浅色模式文本对比度足够（至少 4.5:1）
- [ ] 透明/玻璃元素在浅色模式可见
- [ ] 边框在两种模式下可见
- [ ] 交付前测试明暗两种模式

### 布局
- [ ] 悬浮元素与边缘间距合理
- [ ] 内容不会被固定导航栏遮挡
- [ ] 在 320px、768px、1024px、1440px 下响应良好
- [ ] 移动端无横向滚动

### 可访问性
- [ ] 所有图片包含 alt 文本
- [ ] 表单输入有标签
- [ ] 颜色不是唯一的提示方式
- [ ] 遵循 `prefers-reduced-motion`

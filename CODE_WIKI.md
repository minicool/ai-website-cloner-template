# AI Website Cloner Template - Code Wiki

## 项目概述

AI Website Cloner Template 是一个使用 AI 编码代理将任意网站反向工程为现代化 Next.js 代码库的可复用模板。项目预置了 Next.js + shadcn/ui + Tailwind CSS v4 的基础脚手架，通过执行 `/clone-website <url>` 命令即可启动克隆流程。

**推荐使用 Claude Code (Opus 4.6)**，但也支持多种其他 AI 编码代理。

---

## 技术栈

| 类别 | 技术选型 | 说明 |
|------|---------|------|
| 框架 | Next.js 16 | App Router, React 19, TypeScript strict 模式 |
| UI 组件 | shadcn/ui | 基于 Radix primitives |
| 样式 | Tailwind CSS v4 | oklch 色彩模式 |
| 图标 | Lucide React | 默认图标库（克隆时会被提取的 SVG 替换） |
| 部署 | Vercel | 支持 Docker 独立部署 |

**Node.js 版本要求**: >= 24

---

## 目录结构

```
/workspace/
├── src/                          # 源代码目录
│   ├── app/                      # Next.js 路由
│   │   ├── layout.tsx            # 根布局组件
│   │   ├── page.tsx              # 首页/占位页面
│   │   └── globals.css           # 全局样式
│   ├── components/               # React 组件
│   │   ├── ui/                   # shadcn/ui 基础组件
│   │   │   └── button.tsx        # 按钮组件
│   │   └── icons.tsx             # 提取的 SVG 图标组件（克隆时生成）
│   ├── lib/
│   │   └── utils.ts              # cn() 工具函数
│   ├── types/                    # TypeScript 接口定义（克隆时扩展）
│   └── hooks/                    # 自定义 React Hooks（克隆时添加）
├── public/                       # 静态资源
│   ├── images/                   # 下载的目标网站图片
│   ├── videos/                   # 下载的目标网站视频
│   └── seo/                      # Favicons, OG 图片, webmanifest
├── docs/                         # 研究文档
│   ├── research/                 # 提取输出和组件规格
│   │   ├── components/           # 组件规格文件 (*.spec.md)
│   │   ├── INSPECTION_GUIDE.md   # 网站检查指南
│   │   ├── DESIGN_TOKENS.md      # 设计令牌 (克隆时生成)
│   │   ├── COMPONENT_INVENTORY.md # 组件清单 (克隆时生成)
│   │   ├── LAYOUT_ARCHITECTURE.md # 布局架构 (克隆时生成)
│   │   ├── INTERACTION_PATTERNS.md # 交互模式 (克隆时生成)
│   │   └── PAGE_TOPOLOGY.md      # 页面拓扑 (克隆时生成)
│   └── design-references/        # 截图和视觉参考
├── scripts/                      # 构建脚本
│   ├── sync-agent-rules.sh       # 同步 AI 代理配置
│   └── sync-skills.mjs           # 同步克隆技能到各平台
├── .claude/skills/               # Claude Code 技能定义
├── .github/                       # GitHub 配置
├── package.json                   # 项目依赖
├── next.config.ts                 # Next.js 配置
├── tsconfig.json                  # TypeScript 配置
├── Dockerfile                     # 生产环境 Docker
├── Dockerfile.dev                # 开发环境 Docker
├── docker-compose.yml            # Docker Compose 配置
├── AGENTS.md                     # AI 代理指令 (单一真相源)
├── CLAUDE.md                     # Claude Code 配置 (导入 AGENTS.md)
├── GEMINI.md                     # Gemini CLI 配置 (导入 AGENTS.md)
└── eslint.config.mjs            # ESLint 配置
```

---

## 核心模块详解

### 1. src/app/layout.tsx - 根布局

**职责**: 定义应用的根布局结构，包括字体配置和元数据。

**关键代码**:

```typescript
import type { Metadata } from "next";
import { Geist, Geist_Mono } from "next/font/google";
import "./globals.css";

const geistSans = Geist({
  variable: "--font-geist-sans",
  subsets: ["latin"],
});

const geistMono = Geist_Mono({
  variable: "--font-geist-mono",
  subsets: ["latin"],
});

export const metadata: Metadata = {
  title: "Website Clone",
  description: "Pixel-perfect website clone",
};

export default function RootLayout({ children }: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en" className={`${geistSans.variable} ${geistMono.variable} h-full antialiased`}>
      <body className="min-h-full flex flex-col">{children}</body>
    </html>
  );
}
```

**依赖关系**:
- `next/font/google` - Google Fonts 字体加载
- `./globals.css` - 全局样式

**扩展点**: 克隆时需更新字体配置以匹配目标网站。

---

### 2. src/app/page.tsx - 首页/占位页面

**职责**: 应用的主页面，克隆前显示占位提示。

**关键代码**:

```typescript
export default function Home() {
  return (
    <main className="flex min-h-screen items-center justify-center">
      <p className="text-muted-foreground">
        Clone target not yet built. Run <code className="font-mono text-foreground">/clone-website</code> to start.
      </p>
    </main>
  );
}
```

**说明**: 克隆完成后，此文件会被重新组装以包含所有提取的页面区域组件。

---

### 3. src/lib/utils.ts - 工具函数

**职责**: 提供 `cn()` 工具函数，用于合并 Tailwind CSS 类名。

**关键代码**:

```typescript
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

**依赖关系**:
- `clsx` - 类名拼接
- `tailwind-merge` - Tailwind 样式合并

---

### 4. src/components/ui/button.tsx - 按钮组件

**职责**: shadcn/ui 风格的按钮组件，支持多种变体和尺寸。

**变体 (Variants)**:
- `default` - 默认按钮
- `outline` - 边框按钮
- `secondary` - 次要按钮
- `ghost` - 幽灵按钮
- `destructive` - 危险操作按钮
- `link` - 链接样式按钮

**尺寸 (Sizes)**:
- `default` - 默认尺寸
- `xs`, `sm`, `lg` - 尺寸变体
- `icon`, `icon-xs`, `icon-sm`, `icon-lg` - 图标按钮

**关键代码**:

```typescript
"use client";

import { Button as ButtonPrimitive } from "@base-ui/react/button";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/lib/utils";

const buttonVariants = cva(
  "group/button inline-flex shrink-0 items-center justify-center rounded-lg border border-transparent bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 active:not-aria-[haspopup]:translate-y-px disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 ...",
  {
    variants: {
      variant: { /* 变体定义 */ },
      size: { /* 尺寸定义 */ },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
);

function Button({ className, variant = "default", size = "default", ...props }: ButtonPrimitive.Props & VariantProps<typeof buttonVariants>) {
  return (
    <ButtonPrimitive
      data-slot="button"
      className={cn(buttonVariants({ variant, size, className }))}
      {...props}
    />
  );
}

export { Button, buttonVariants };
```

---

### 5. src/app/globals.css - 全局样式

**职责**: 定义 Tailwind CSS v4 的全局样式和设计令牌。

**核心内容**:

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";

@custom-variant dark (&:is(.dark *));

/* 设计令牌定义 */
:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  /* ... 更多令牌 */
  --radius: 0.625rem;
}

.dark {
  /* 深色模式令牌 */
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground;
  }
}
```

**设计令牌映射**:
| 令牌 | 用途 | Light 模式值 | Dark 模式值 |
|------|------|-------------|-------------|
| `--background` | 背景色 | oklch(1 0 0) | oklch(0.145 0 0) |
| `--foreground` | 前景色 | oklch(0.145 0 0) | oklch(0.985 0 0) |
| `--primary` | 主色 | oklch(0.205 0 0) | oklch(0.922 0 0) |
| `--muted` | 次要/静音色 | oklch(0.97 0 0) | oklch(0.269 0 0) |
| `--border` | 边框色 | oklch(0.922 0 0) | oklch(1 0 0 / 10%) |
| `--destructive` | 破坏性操作色 | oklch(0.577 0.245 27.325) | oklch(0.704 0.191 22.216) |

---

## 配置详解

### package.json

**关键依赖**:

| 依赖包 | 版本 | 用途 |
|--------|------|------|
| `next` | 16.2.1 | React 框架 |
| `react` / `react-dom` | 19.2.4 | UI 库 |
| `shadcn` | 4.1.0 | UI 组件库 |
| `@base-ui/react` | 1.3.0 | Radix 组件封装 |
| `tailwindcss` | ^4 | CSS 框架 |
| `class-variance-authority` | 0.7.1 | 变体管理 |
| `lucide-react` | 1.6.0 | 图标库 |
| `clsx` / `tailwind-merge` | - | 类名工具 |

**脚本命令**:

```bash
npm run dev        # 启动开发服务器
npm run build      # 生产构建
npm run lint       # ESLint 检查
npm run typecheck  # TypeScript 类型检查
npm run check      # 运行 lint + typecheck + build
```

---

### next.config.ts

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",  // 输出独立可部署的包
};

export default nextConfig;
```

**说明**: `output: "standalone"` 使得 Next.js 输出一个独立的 Node.js 服务器，适合 Docker 部署。

---

### tsconfig.json

**关键配置**:

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "strict": true,           // 严格模式
    "noEmit": true,           // 不输出文件
    "moduleResolution": "bundler",
    "jsx": "react-jsx",       // React 17+ 新的 JSX 转换
    "paths": {
      "@/*": ["./src/*"]       // 路径别名
    }
  }
}
```

---

## 依赖关系图

```
┌─────────────────────────────────────────────────────────────┐
│                     入口点 (entry point)                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐     ┌──────────────┐     ┌────────────┐ │
│  │ layout.tsx   │────▶│ globals.css  │────▶│ shadcn CSS │ │
│  └──────────────┘     └──────────────┘     └────────────┘ │
│         │                    │                               │
│         ▼                    ▼                               │
│  ┌──────────────┐     ┌──────────────┐                     │
│  │ page.tsx     │────▶│  组件们       │                     │
│  └──────────────┘     └──────────────┘                     │
│         │                    │                               │
│         ▼                    ▼                               │
│  ┌──────────────┐     ┌──────────────┐     ┌────────────┐ │
│  │ icons.tsx    │◀────│ utils.ts     │◀────│ cn()       │ │
│  └──────────────┘     └──────────────┘     └────────────┘ │
│         │                    │                               │
│         │                    ▼                               │
│         │             ┌──────────────┐                       │
│         └────────────▶│ shadcn/ui    │◀─── Radix Primitives │
│                       └──────────────┘                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 关键设计原则

### 1. 像素级精确

克隆阶段必须 1:1 匹配目标网站的间距、颜色、排版。定制化在克隆完成后进行。

### 2. 真实内容优先

使用目标网站的实际文本、图片、视频等资源，而非占位符。

### 3. 行为驱动提取

不仅要提取静态 CSS 样式，还要提取交互行为：
- 滚动触发的动画
- 悬停状态变化
- 点击/选项卡切换
- 响应式断点

### 4. 组件规格优先

每个组件构建前必须生成规格文件 (`*.spec.md`)，包含完整的 CSS 值和交互描述。

### 5. 并行构建

通过 Git worktree 并行调度多个构建代理，提高克隆效率。

---

## 克隆工作流

### 阶段概览

```
┌─────────────┐    ┌─────────────┐    ┌─────────────────┐    ┌─────────────┐
│  侦察阶段    │───▶│  基础构建    │───▶│  组件规格与调度  │───▶│  页面组装    │
│Reconnaissance│    │Foundation   │    │Component Spec   │    │Assembly     │
└─────────────┘    └─────────────┘    └─────────────────┘    └─────────────┘
                                                                        │
                                                                        ▼
                                                         ┌─────────────────────────┐
                                                         │  视觉 QA 对比           │
                                                         │  Visual QA Diff         │
                                                         └─────────────────────────┘
```

### 详细阶段

#### Phase 1: 侦察 (Reconnaissance)

1. **截图** - 全页面截图（桌面 1440px，移动 390px）
2. **设计令牌提取** - 颜色、字体、间距、圆角、阴影
3. **交互扫描** - 滚动、点击、悬停、响应式行为
4. **页面拓扑** - 定义页面结构和区域划分

#### Phase 2: 基础构建 (Foundation)

1. 更新 `layout.tsx` 中的字体
2. 更新 `globals.css` 中的颜色令牌
3. 在 `src/types/` 中创建 TypeScript 接口
4. 提取 SVG 图标到 `icons.tsx`
5. 下载资源到 `public/` 目录

#### Phase 3: 组件规格与调度 (Component Spec & Dispatch)

1. 为每个区域/组件创建规格文件
2. 提取精确的 CSS 值（通过 getComputedStyle）
3. 记录所有状态和过渡动画
4. 在 worktree 中并行调度构建代理

#### Phase 4: 页面组装 (Page Assembly)

1. 合并 worktree 分支
2. 在 `page.tsx` 中组装所有组件
3. 实现页面级行为

#### Phase 5: 视觉 QA (Visual QA)

1. 与原始网站进行截图对比
2. 测试所有交互行为
3. 修复任何差异

---

## 部署方式

### Docker 部署

```bash
# 生产环境
docker compose up app --build

# 开发环境 (端口 3001)
docker compose up dev --build
```

### Vercel 部署

Next.js 项目原生支持 Vercel，可直接推送至 GitHub 并通过 Vercel 自动化部署。

---

## 支持的 AI 平台

| 平台 | 状态 | 配置方式 |
|------|------|---------|
| Claude Code | **推荐** | `CLAUDE.md` |
| Codex CLI | 支持 | `.codex/` |
| OpenCode | 支持 | `.opencode/` |
| GitHub Copilot | 支持 | `.github/` |
| Cursor | 支持 | `.cursor/` |
| Windsurf | 支持 | `.windsurfrules` |
| Gemini CLI | 支持 | `GEMINI.md` |
| Cline | 支持 | `.clinerules` |
| Roo Code | 支持 | `.clinerules` |
| Continue | 支持 | `.continue/` |
| Amazon Q | 支持 | `.amazonq/` |
| Augment Code | 支持 | `.augment/` |
| Aider | 支持 | `.aider.conf.yml` |

---

## 维护指南

### 更新代理配置

编辑 `AGENTS.md`（单一真相源）后，运行同步脚本：

```bash
bash scripts/sync-agent-rules.sh
```

### 更新克隆技能

编辑 `.claude/skills/clone-website/SKILL.md` 后，运行同步脚本：

```bash
node scripts/sync-skills.mjs
```

---

## 扩展点

### 添加新组件

1. 在 `src/components/ui/` 中创建新组件
2. 参考 `button.tsx` 的变体模式
3. 使用 `cva` 管理变体
4. 导出组件和变体常量

### 添加 TypeScript 类型

在 `src/types/` 目录中添加：

```typescript
// src/types/index.ts
export interface ComponentProps {
  // 定义组件属性
}
```

### 自定义设计令牌

编辑 `src/app/globals.css` 中的 `:root` 和 `.dark` 块，添加自定义令牌：

```css
@theme inline {
  --color-custom: var(--custom);
}
```

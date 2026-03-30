# TechDesign-REQ260330-001: 静态首页技术设计

## 1. 架构设计

### 1.1 系统架构

```
┌─────────────────────────────────────────┐
│              Browser                      │
│  ┌─────────────────────────────────┐     │
│  │           index.html              │     │
│  │  ├── Hero Section                │     │
│  │  ├── Features Section            │     │
│  │  ├── Architecture Section        │     │
│  │  ├── Getting Started Section      │     │
│  │  ├── Contribute Section          │     │
│  │  └── Footer                       │     │
│  └─────────────────────────────────┘     │
│         ↓ CSS            ↓ JS           │
│  ┌──────────────┐  ┌──────────────┐      │
│  │  styles/     │  │  scripts/    │      │
│  │  main.css    │  │  main.js    │      │
│  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────┘
              ↓ GitHub Pages
         ┌─────────────────────┐
         │  GitHub Pages Host  │
         └─────────────────────┘
```

### 1.2 目录结构

```
openclaw-mac-info/
├── index.html
├── styles/
│   └── main.css
├── scripts/
│   └── main.js
├── assets/
│   └── images/       # 静态图片（可选）
├── PRD-REQ260330-001.md
└── TechDesign-REQ260330-001.md
```

## 2. 技术方案

### 2.1 HTML 结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>openclaw-mac-info</title>
  <link rel="stylesheet" href="styles/main.css">
</head>
<body>
  <nav>...</nav>           <!-- 导航栏 -->
  <header id="hero">...</header>  <!-- Hero -->
  <section id="features">...</section>  <!-- 特性 -->
  <section id="architecture">...</section>  <!-- 架构 -->
  <section id="getting-started">...</section>  <!-- 快速上手 -->
  <section id="contribute">...</section>  <!-- 贡献 -->
  <footer>...</footer>
  <script src="scripts/main.js"></script>
</body>
</html>
```

### 2.2 CSS 设计要点

- **变量式设计**：CSS Custom Properties 管理颜色/字体/间距
- **Flexbox + Grid**：主要布局使用 Flexbox，特性卡片使用 CSS Grid
- **媒体查询**：断点 768px（平板）、480px（手机）
- **暗色模式**：`@media (prefers-color-scheme: dark)` 自动适配

### 2.3 JS 交互

- 导航栏滚动时吸顶（sticky）
- 平滑滚动到锚点（smooth scroll）
- 移动端汉堡菜单折叠/展开
- 无其他复杂交互

### 2.4 性能优化

- CSS/JS 直接内联到 HTML（减少请求数，适合简单页面）
- 或保持独立文件，利用浏览器缓存
- 图片使用 WebP 或 SVG
- 关键 CSS 内联于 `<head>`

## 3. 页面区块详细设计

| 区块 | 内容 | 布局 |
|------|------|------|
| Nav | Logo + 锚点导航链接 + GitHub 入口 | Flex，固定顶部 |
| Hero | 项目名、Slogan、一句话描述、CTA "View on GitHub" | 居中，大字 |
| Features | 4 个卡片：图标 + 标题 + 描述 | 2x2 Grid |
| Architecture | 简单架构图（SVG 或文字描述） | 左图右文 |
| Getting Started | 3 个步骤卡片：安装 / 配置 / 运行 | 3 列 |
| Contribute | 贡献方式列表 + 按钮 | 左文右按钮 |
| Footer | MIT License + 版权 + 社交链接 | 居中 |

## 4. 风险评估

| 风险 | 等级 | 应对 |
|------|------|------|
| GitHub Pages 部署延迟 | 低 | 等待 2-5 分钟即可 |
| 移动端布局偏差 | 中 | 用 Chrome DevTools 验证 |
| 暗色模式颜色对比度不足 | 低 | WCAG AA 标准验证 |

## 5. 开发计划

- **Day 1**：
  - 创建分支 `REQ260330-index`
  - 实现 `index.html` + `styles/main.css` + `scripts/main.js`
  - 本地验证（Chrome DevTools + Lighthouse）
  - 提交 PR 并合并到 main
  - 触发 GitHub Pages 部署

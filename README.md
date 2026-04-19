# Liquid Glass CSS

一套轻量级的液态玻璃设计风格 CSS 组件库。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![CSS](https://img.shields.io/badge/CSS-3-purple.svg)

## ✨ 特性

- 🪟 **玻璃卡片** - 真实的毛玻璃效果，带悬停动画
- 🔘 **按钮** - 渐变主按钮 + 玻璃次要按钮
- 📝 **输入框** - 玻璃风格表单输入
- 🏷️ **徽章/标签** - 多种风格标签组件
- 💻 **代码面板** - 仿编辑器代码展示
- 🎨 **液态背景** - 动态渐变光球背景
- 📱 **响应式** - 完美适配移动端
- 🚀 **零依赖** - 纯 CSS，无需 JavaScript

## 🚀 快速开始

### 1. 下载

```bash
git clone https://github.com/linruoxi666/liquid-glass-css.git
```

或直接下载 [liquid-glass.css](./liquid-glass.css)

### 2. 引入

```html
<link rel="stylesheet" href="liquid-glass.css">
```

### 3. 使用

```html
<!-- 玻璃卡片 -->
<div class="glass-card">
  <h3>标题</h3>
  <p>内容</p>
</div>

<!-- 按钮 -->
<button class="btn btn-primary">主要按钮</button>
<button class="btn btn-secondary">次要按钮</button>

<!-- 液态背景 -->
<div class="liquid-bg">
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
</div>
```

## 📦 组件列表

| 组件 | 类名 | 说明 |
|------|------|------|
| 玻璃卡片 | `.glass-card` | 核心组件，毛玻璃效果 |
| 主要按钮 | `.btn .btn-primary` | 渐变背景按钮 |
| 次要按钮 | `.btn .btn-secondary` | 玻璃背景按钮 |
| 输入框 | `.input` | 玻璃风格输入框 |
| 徽章 | `.badge .badge-*` | 多种风格徽章 |
| 标签 | `.tag .tag-*` | 细边框标签 |
| 导航栏 | `.navbar` | 固定顶部玻璃导航 |
| 代码面板 | `.code-panel` | 仿编辑器代码块 |
| 搜索框 | `.search-box` | 玻璃搜索输入 |
| 筛选标签 | `.filter-tabs` | 筛选按钮组 |
| 网格布局 | `.cards-grid` | 响应式卡片网格 |
| 液态背景 | `.liquid-bg` + `.orb` | 动态渐变背景 |

## 🎨 自定义变量

```css
:root {
  /* 背景色 */
  --bg-primary: #050816;
  
  /* 发光色系 */
  --glow-purple: #7C3AED;
  --glow-cyan: #06B6D4;
  
  /* 玻璃效果 */
  --glass-bg: rgba(255, 255, 255, 0.08);
  --glass-border: rgba(255, 255, 255, 0.18);
}
```

## 📝 浏览器支持

- Chrome 76+
- Firefox 70+
- Safari 9+
- Edge 79+

> 需要支持 `backdrop-filter` 属性的现代浏览器

## 📄 许可

MIT License © 2026 [linruoxi666](https://github.com/linruoxi666)

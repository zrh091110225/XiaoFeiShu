# 小飞薯RPA - 项目说明文档

## 项目概述

**项目名称**: 小飞薯RPA官方网站
**项目类型**: 企业官网 / 营销型静态网站
**项目定位**: 小红书自动化运营工具的产品展示和营销平台
**在线地址**: https://jici-zeroten.github.io/XiaoFeiShu/

本项目是一个专注于小红书自动化运营工具（RPA）的官方网站，提供产品介绍、功能展示、用户指南和咨询服务。

---

## 技术栈

### 前端核心
| 技术 | 版本 | 用途 |
|------|------|------|
| Tailwind CSS | v1.5.1 | CSS 框架，快速构建响应式界面 |
| PostCSS | - | CSS 预处理 |
| Animate.css | - | 页面滚动动画效果 |
| Tiny-slider | - | 轮播图和幻灯片组件 |
| LineIcons | v2.0 | 矢量图标库 |

### 构建工具
- **npm** - 包管理和依赖管理
- **自定义构建脚本** - Tailwind CSS 编译

### 其他特性
- SEO 优化（完整的 meta 标签、Open Graph、结构化数据）
- 响应式设计（支持移动端和桌面端）
- 安全保护（防爬虫、防复制）

---

## 项目结构

```
XiaoFeiShu/
├── docs/                           # 网站主目录
│   ├── index.html                   # 主页（产品介绍、功能展示）
│   ├── BanRoom.html                 # 小黑屋页面
│   ├── 404.html                     # 404 错误页面
│   ├── sitemap.xml                  # 站点地图
│   │
│   ├── tailwind.config.js           # Tailwind CSS 配置
│   ├── postcss.config.js            # PostCSS 配置
│   ├── package.json                 # npm 依赖配置
│   │
│   ├── src/                         # 源代码目录
│   │   ├── style.css                # 自定义样式源文件
│   │   ├── FAQ.css                  # FAQ 页面样式
│   │   └── BanRoom.css              # 小黑屋页面样式
│   │
│   └── assets/                      # 静态资源
│       ├── css/                     # 编译后的 CSS 文件
│       ├── js/                      # JavaScript 功能模块
│       │   ├── main.js              # 主要交互逻辑
│       │   ├── protect.js           # 防保护脚本（禁用右键等）
│       │   ├── contact-form.js      # 联系表单处理
│       │   ├── wow.js               # 滚动动画库
│       │   └── tiny-slider.js       # 滑块组件
│       └── img/                     # 图片资源
│           └── 404/                 # 404 页面 SVG 图片
│
├── README/                          # 项目演示图片
├── PDF文档/                         # 项目文档
└── PROJECT.md                       # 本说明文件
```

---

## 快速开始

### 环境要求
- Node.js (建议 v12 或更高版本)
- npm 或 yarn

### 安装依赖

```bash
cd docs
npm install
```

### 构建样式

```bash
# 开发环境构建
npm run build:css
```

### 本地预览

由于是纯静态网站，可以使用任意静态服务器：

**方法一：使用 Python**
```bash
cd docs
python -m http.server 8000
# 访问 http://localhost:8000
```

**方法二：使用 Node.js (http-server)**
```bash
npm install -g http-server
cd docs
http-server -p 8000
# 访问 http://localhost:8000
```

**方法三：使用 VS Code Live Server 插件**
1. 安装 Live Server 插件
2. 右键 `index.html` → Open with Live Server

---

## 架构设计

### 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                         展示层 (View)                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ index    │  │ BanRoom  │  │   404    │  │ sitemap  │    │
│  │ .html    │  │ .html    │  │ .html    │  │  .xml    │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                       样式层 (Style)                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Tailwind CSS (Utility-first CSS Framework)          │   │
│  │  + 自定义样式 (src/style.css, FAQ.css, BanRoom.css)  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                       交互层 (Logic)                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ main.js  │  │ protect  │  │ contact  │  │   wow    │    │
│  │          │  │   .js    │  │  -form   │  │   .js    │    │
│  │          │  │          │  │   .js    │  │          │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                       资源层 (Assets)                         │
│  图片 (img/) | 字体 | 图标 | 第三方库                         │
└─────────────────────────────────────────────────────────────┘
```

### 设计模式

1. **无框架组件化**: 虽然没有使用 Vue/React，但通过 Tailwind CSS 的工具类实现了类似组件化的开发方式
2. **响应式优先**: 移动端适配优先，使用 Tailwind 的响应式断点
3. **渐进增强**: 基础功能不依赖 JavaScript，增强体验时才使用 JS

---

## 主要功能模块

### 1. 主页 (index.html)

| 模块 | 功能描述 |
|------|----------|
| 导航栏 | 粘性导航，包含主页、服务内容、产品亮点、软件获取等入口 |
| Hero 区域 | 产品核心价值主张展示 |
| 服务展示 | 自动化养号、内容发布、舆情监控等服务介绍 |
| 产品亮点 | 轻量无感、功能强大、优质社群、运营理论结合 |
| 适用用户 | 新人、副业、职业运营等人群分析 |
| 用户评价 | 客户反馈和评价展示 |
| FAQ 专区 | 常见问题解答 |
| 联系表单 | 用户咨询入口 |

### 2. 小黑屋页面 (BanRoom.html)

用于展示特殊内容或违规用户信息的页面。

### 3. 404 页面 (404.html)

- 随机显示 15 种不同的 SVG 插图
- 友好的错误提示
- 返回主页功能

---

## SEO 优化

项目包含完整的 SEO 配置：

```html
<!-- Meta 标签 -->
<meta name="description" content="...">
<meta name="keywords" content="...">

<!-- Open Graph (社交分享) -->
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="...">

<!-- 结构化数据 (JSON-LD) -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  ...
}
</script>
```

---

## 安全保护

通过 `protect.js` 实现了多重安全保护：

| 保护措施 | 说明 |
|----------|------|
| 禁用右键 | 防止查看上下文菜单 |
| 禁用 F12 | 防止打开开发者工具 |
| 禁用快捷键 | Ctrl+U, Ctrl+P, Ctrl+C 等 |
| 禁用拖拽 | 防止图片拖拽保存 |
| 禁用复制 | 防止内容复制 |

---

## 部署方式

### GitHub Pages 部署

本项目使用 GitHub Pages 进行部署：

1. 将代码推送到 GitHub 仓库
2. 在仓库设置中启用 GitHub Pages
3. 选择 `docs/` 目录作为发布源
4. 访问 `https://username.github.io/XiaoFeiShu/`

### 其他部署方式

项目是纯静态文件，可以部署到任何静态托管服务：
- Netlify
- Vercel
- 阿里云 OSS
- 腾讯云 COS
- Nginx / Apache 服务器

---

## 开发指南

### 修改样式

1. 编辑 `docs/src/style.css`
2. 运行 `npm run build:css` 编译
3. 刷新浏览器查看效果

### 添加新页面

1. 在 `docs/` 目录创建新的 HTML 文件
2. 复用现有页面的头部和尾部结构
3. 在导航栏添加对应链接

### 修改配置

**Tailwind 配置** (`docs/tailwind.config.js`):
```javascript
module.exports = {
  purge: {
    enabled: true,
    content: ['*.html', './assets/js/main.js']
  },
  theme: {
    extend: {
      // 自定义配置
    }
  }
}
```

---

## 浏览器兼容性

| 浏览器 | 支持版本 |
|--------|----------|
| Chrome | 最新两个版本 |
| Firefox | 最新两个版本 |
| Safari | 最新两个版本 |
| Edge | 最新两个版本 |
| 移动端 | iOS 12+, Android 8+ |

---

## 项目特点

### 优势
- ✅ 轻量级，加载速度快
- ✅ SEO 优化完善
- ✅ 用户体验良好（动画效果、响应式）
- ✅ 安全措施到位
- ✅ 易于维护和部署

### 技术债务
- ⚠️ Tailwind CSS 版本较旧 (v1.5.1，当前最新 v3.x)
- ⚠️ 部分第三方库可能存在安全更新
- ⚠️ 缺少自动化测试

---

## 贡献指南

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 联系方式

如有问题或建议，请通过网站上的联系表单与我们联系。

---

## 更新日志

- **v1.0.0** - 初始版本发布，包含基础功能模块

---

**最后更新**: 2026-01-17

# React + shadcn/ui 项目

这是一个基于 React、TypeScript、Vite 和 shadcn/ui 的现代化 Web 应用模板。

## 技术栈

- **React 18** - 用户界面库
- **TypeScript** - 类型安全的 JavaScript 超集
- **Vite** - 快速的前端构建工具
- **Tailwind CSS** - 实用优先的 CSS 框架
- **shadcn/ui** - 高质量的 React 组件集合
- **Radix UI** - 无样式的可访问组件基础

## 项目结构

```
/workspace
├── src/
│   ├── components/
│   │   └── ui/          # shadcn/ui 组件
│   │       ├── button.tsx
│   │       └── card.tsx
│   ├── lib/
│   │   └── utils.ts     # 工具函数
│   ├── App.tsx          # 主应用组件
│   ├── main.tsx         # 应用入口
│   ├── index.css        # 全局样式
│   └── vite-env.d.ts    # Vite 类型定义
├── public/              # 静态资源
├── index.html           # HTML 模板
├── package.json         # 项目依赖
├── tsconfig.json        # TypeScript 配置
├── vite.config.ts       # Vite 配置
├── tailwind.config.js   # Tailwind CSS 配置
├── postcss.config.js    # PostCSS 配置
└── components.json      # shadcn/ui 配置
```

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 启动开发服务器

```bash
npm run dev
```

应用将在 `http://localhost:5173` 运行

### 3. 构建生产版本

```bash
npm run build
```

### 4. 预览生产构建

```bash
npm run preview
```

## 添加新的 shadcn/ui 组件

你可以使用 shadcn/ui CLI 添加更多组件：

```bash
npx shadcn-ui@latest add [component-name]
```

例如：
```bash
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add dropdown-menu
npx shadcn-ui@latest add input
```

## 可用的组件

当前项目包含以下 shadcn/ui 组件：

- **Button** - 各种样式的按钮组件
- **Card** - 卡片容器组件

## 自定义主题

编辑 `src/index.css` 文件中的 CSS 变量来自定义主题颜色：

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 222.2 47.4% 11.2%;
  /* ... 更多变量 */
}
```

## 代码规范

运行 ESLint 检查代码：

```bash
npm run lint
```

## 了解更多

- [React 文档](https://react.dev/)
- [Vite 文档](https://vitejs.dev/)
- [Tailwind CSS 文档](https://tailwindcss.com/)
- [shadcn/ui 文档](https://ui.shadcn.com/)
- [Radix UI 文档](https://www.radix-ui.com/)

## License

MIT
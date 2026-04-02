# Mind Map Monorepo

这是一个使用pnpm workspace的monorepo项目，包含思维导图核心库和Web应用。

## 项目结构

```
mind-map/
├── simple-mind-map/    # 核心思维导图库
├── web/                # Web应用
├── package.json        # 根package.json
├── pnpm-workspace.yaml # pnpm workspace配置
└── .npmrc              # pnpm配置
```

## 安装依赖

首先确保已安装pnpm：
```bash
npm install -g pnpm
```

然后安装项目依赖：
```bash
pnpm install
```

## 开发

启动开发服务器：
```bash
pnpm dev
```

## 构建

构建所有包：
```bash
pnpm build
```

构建核心库：
```bash
pnpm build:lib
```

## 其他命令

运行lint检查：
```bash
pnpm lint
```

格式化代码：
```bash
pnpm format
```

## 包说明

### simple-mind-map
核心思维导图库，提供思维导图的核心功能。

### web
基于Vue的Web应用，使用simple-mind-map库提供完整的思维导图编辑体验。

## 工作空间特性

- 依赖提升：所有公共依赖会被提升到根目录node_modules
- 工作空间协议：web包通过`workspace:*`引用simple-mind-map包
- 统一管理：可以统一管理所有包的依赖和脚本

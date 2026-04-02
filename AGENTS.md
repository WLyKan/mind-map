# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

思绪思维导图（simple-mind-map）—— 一个 Web 思维导图库及其配套 Vue 应用。采用 pnpm monorepo 结构。

## 常用命令

```bash
# 安装依赖
pnpm install

# 启动 web 开发服务器（web 包使用 vue-cli-service）
pnpm dev

# 构建全部（库 + web 应用）
pnpm build

# 仅构建库产物（UMD + ESM，输出到 simple-mind-map/dist/）
pnpm build:lib

# lint 全部包
pnpm lint

# 格式化
pnpm format

# 单独操作库
pnpm --filter simple-mind-map lint

# 单独操作 web
pnpm --filter web lint
```

## Monorepo 结构

```
simple-mind-map/   # 核心库：纯 JS，框架无关，使用 SVG.js 渲染
web/               # Vue 2 + Element UI 的 Web 应用，依赖 simple-mind-map
```

- `pnpm-workspace.yaml` 定义了两个 workspace 包
- web 通过 `"simple-mind-map": "workspace:*"` 引用本地库

## 核心库架构（simple-mind-map）

### 入口与实例化

- `index.js` — MindMap 主类，初始化时创建 SVG 画布、注册插件、启动渲染
- `full.js` — 打包入口，注册所有内置插件后导出 MindMap

MindMap 实例化的核心流程：`handleOpt` → `initContainer`（创建 SVG 层） → `initTheme` → 注册 preload 插件 → 初始化 Event/KeyCommand/Command/Render/View → 注册其余插件 → 首次 `render()`

### 核心模块（src/core/）

| 模块 | 职责 |
|------|------|
| `event/Event` | 事件总线，基于 eventemitter3 |
| `command/Command` | 命令系统，维护 undo/redo 历史栈 |
| `command/KeyCommand` | 快捷键绑定与分发 |
| `render/Render` | 渲染引擎，管理布局计算与节点渲染流程 |
| `render/node/MindMapNode` | 节点类，处理单个节点的创建、样式、交互 |
| `render/node/Style` | 节点样式计算 |
| `render/TextEdit` | 节点文本编辑（含富文本） |
| `view/View` | 视图操作：平移、缩放、适应画布 |

### 布局系统（src/layouts/）

所有布局继承自 `Base.js`。内置布局：LogicalStructure、MindMap、OrganizationStructure、CatalogOrganization、Timeline、VerticalTimeline、Fishbone。

布局类型常量定义在 `src/constants/constant.js` 的 `CONSTANTS.LAYOUT`。

### 插件系统

插件通过 `MindMap.usePlugin(PluginClass)` 静态方法注册，支持链式调用。每个插件是一个类，必须包含 `instanceName` 静态属性，实例化后挂载到 `mindMap[plugin.instanceName]`。

- 支持 `preload` 标记的插件会在核心模块初始化之前加载
- 插件目录：`src/plugins/`
- 主要插件：Export、ExportPDF、ExportXMind、Drag、Select、RichText、AssociativeLine、MiniMap、Watermark、Scrollbar、Search、TouchEvent、Demonstrate 等

### 解析器（src/parse/）

支持 XMind、Markdown 导入导出。文件：`xmind.js`、`markdown.js`、`toMarkdown.js`、`toTxt.js`。

### 节点数据结构

```js
{
  data: {
    text: '',       // 节点文本
    uid: '',        // 唯一标识
    // 样式字段（不在 nodeDataNoStylePropList 中的字段视为样式）
    // 非 `_` 开头的自定义字段需通过 MindMap.extendNodeDataNoStylePropList() 注册
  },
  children: []
}
```

### SVG 画布层级

从下到上：`lineDraw`（连线）→ `associativeLineDraw`（关联线）→ `nodeDraw`（节点）→ `otherDraw`（其他内容）

## Web 应用架构（web/）

- **技术栈**：Vue 2.6 + Element UI + Vue Router + Vuex + vue-i18n
- **入口**：`src/main.js`
- **页面**：`src/pages/Edit/` 为主编辑器页面，`Index.vue` 为入口组件
- **组件**：`src/pages/Edit/components/` 包含工具栏（Toolbar）、侧栏（Sidebar）、右键菜单（Contextmenu）、导入导出、AI 聊天等 40+ 组件
- **状态管理**：`src/store.js`
- **路由**：`src/router.js`
- **国际化**：`src/lang/` 目录，支持中文、英文等多语言
- **API**：`src/api/`

### takeOverApp 模式

`main.js` 支持 `window.takeoverApp` 模式——当设置为 true 时不自动初始化，而是暴露 `window.initApp` 供外部调用。用于嵌入其他应用场景。

## 构建产物

库构建（`pnpm build:lib`）生成三种格式到 `simple-mind-map/dist/`：
- `simpleMindMap.umd.min.js` — UMD 格式
- `simpleMindMap.esm.js` — ESM 格式
- `simpleMindMap.esm.min.js` — ESM 压缩格式

构建工具链：vue-cli-service（UMD）+ esbuild（ESM）。

## 关键约定

- 代码风格：JavaScript（非 TypeScript），有 ESLint + Prettier 配置
- 库无构建步骤，直接以源码分发（ES module 入口为 `index.js`）
- 节点样式字段与数据字段通过 `nodeDataNoStylePropList` 区分
- 事件通过 `mindMap.on/emit/off` 调用，事件总线为 Event 模块
- 命令通过 `mindMap.execCommand(name, ...args)` 执行

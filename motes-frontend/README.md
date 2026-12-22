# Motes 前端应用

[项目 README](../README.md) · [后端说明](../motes-backend/README.md) · [API 文档](../API_DOCUMENTATION.md) · [Agent 指南](../AGENTS.md)

基于 **Vue 3 + TypeScript + Vite 7 + Ant Design Vue 4 + AntV X6 + Pinia** 的单页 Web 应用，提供思维导图与大纲笔记双视图编辑、文档树管理及 AI 脑图生成 / 节点扩展界面。

## 目录结构

```text
motes-frontend/
├── package.json
├── vite.config.ts                # `@` -> `src/` 路径别名
└── src/
    ├── main.ts / App.vue         # 应用入口与根组件
    ├── router/index.ts           # SPA 路由与认证守卫
    ├── views/                    # HomePage / LoginPage / AppLayout / NotFoundPage
    ├── components/
    │   ├── LanguageSwitch.vue    # 中英文切换
    │   ├── layout/               # AppHeader / AppSidebar / AppDocGrid / AppMote / AppAiGenrate / AiExpandModal / DocTreeModal / DocContextMenu
    │   ├── map/                  # AntV X6 思维导图（MapRender / graphRenderer / graphEvents / NodeCard / NodeOperations）
    │   └── note/                 # 大纲笔记（NoteRender / NoteOutline / OutlineNode / ShortcutsPanel / useNoteScroll）
    ├── stores/                   # init / userStore / docStore / aiStore / moteStore
    │   └── mote/                 # keyboardStore / nodeStateStore / nodeOperationsStore / nodeFinderStore / importExportStore
    ├── services/                 # api.ts（Axios 实例与 401 自动刷新）及 userApi / docApi / moteApi / aiApi
    ├── i18n/locales/             # zh-CN.ts / en-US.ts
    ├── styles/antd-overrides.less
    └── utils/                    # idGenerator.ts 等工具函数
```

## 关键架构与路由

- **双视图共享状态**：`components/map/`（AntV X6 + `@antv/hierarchy` 布局）与 `components/note/`（大纲列表 + 滚动同步）共同读写 `useMoteStore` 的 `moteTree`，确保数据实时一致。
- **路由页面**：`/home`、`/login`、`/documents`、`/folder/:folderId`、`/mote/:moteId`、`/trash`、`/ai`。需登录路由由 `src/router/index.ts` 守卫拦截。
- **鉴权与 API 地址**：`src/services/api.ts` 读取 `VITE_API_BASE_URL`（默认 `http://localhost:3000/api`），自动注入 `localStorage.accessToken` 并在 `401` 时调用 `/api/user/refresh` 刷新重试。
- **AI 预设**：`src/stores/aiStore.ts` 内置 Ollama 本地模型与 OpenAI / DeepSeek / Gemini 等 OpenAI 兼容预设，同时支持自定义 `baseUrl` / `model` / `apiKey`。

## 脑图与大纲快捷键

定义见 `src/stores/mote/keyboardStore.ts`：

| 快捷键 | 行为 |
| --- | --- |
| `Enter` / `Shift+Enter` | 新增子节点 / 新增同级节点 |
| `Delete` | 删除选中节点 |
| `Alt+.` | 展开或折叠子节点 |
| `Tab` 或 `Ctrl+ArrowRight` | 降级节点 |
| `Shift+Tab` 或 `Ctrl+ArrowLeft` | 升级节点 |
| `Ctrl+ArrowUp` / `Ctrl+ArrowDown` | 同级上移 / 下移节点 |
| `ArrowUp` / `ArrowDown` / `ArrowLeft` / `ArrowRight` | 节点导航（大纲按可见节点、脑图按同级/父子节点移动） |
| `Ctrl+E` | 打开 AI 生枝（扩展选中节点）弹窗 |

## 快速开始与脚本

- 环境要求：Node.js >= 18.0.0

```bash
cd motes-frontend
npm install
npm run dev          # 开发服务器（默认 http://localhost:5173）
npm run type-check   # vue-tsc --build
npm run build        # 并行执行 type-check 与 vite build
npm run build-only   # 仅执行 vite build
npm run preview      # 预览生产构建（vite preview）
npm run lint         # eslint . --fix
npm run format       # prettier --write src/
```

如需指向非默认后端地址，可在 `.env.local` 中配置 `VITE_API_BASE_URL=http://<host>:<port>/api`。

# Motes - Agent Guide

Motes 是 AI 驱动的思维导图大纲笔记 Web 应用（**Vue 3 + AntV X6 + Express + MongoDB + OpenAI 兼容 / Ollama**），核心为“一份数据，两种视图（思维导图 + 大纲笔记）+ AI 生成与生枝”。

## 1. 文档路由（按需阅读）

代码与 `package.json` 是唯一事实源，按任务按需读取：

| 任务类型 | 参考文档 |
| --- | --- |
| 产品概览、截图与双语快速开始 | [README.md](./README.md) |
| REST API、MongoDB 模型、错误码与 AI 契约 | [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) |
| 前端组件、Pinia 状态、快捷键、路由与脚本 | [motes-frontend/README.md](./motes-frontend/README.md) |
| 后端分层、环境变量、代理与脚本 | [motes-backend/README.md](./motes-backend/README.md) |

## 2. 架构硬边界

1. **单一数据模型双视图**：思维导图（`components/map/`）与大纲（`components/note/`）共享 `useMoteStore` 的 `moteTree`，禁止视图层维护独立树状态；所有节点变更经 `src/stores/mote/` 执行并更新 `isDirty`。
2. **JWT 鉴权与用户隔离**：除 `GET /api/health` 与 `POST /api/user/{register,login,refresh}` 外，路由均须挂载 `authenticateToken`。每用户唯一对应一棵 `Doc.docTree`（根 `key === userId`）；`moteService` 读写前必须校验 `docKey` 归属当前用户的 `docTree`。
3. **分层与 HTTP 契约**：后端遵循 `routes -> controllers -> services -> models`，统一返回 `{ success, data/message }` 或 `{ success: false, error: { code, message, details? } }`。前端统一走 `src/services/api.ts`（自动带 `accessToken`，401 时用 `refreshToken` 刷新重试）。
4. **AI 代理与预览边界**：`LLMService` 统一请求 OpenAI 兼容 `/chat/completions`（Ollama 默认 `http://localhost:11434/v1`），代理与超时仅在后端消费 `HTTP_PROXY` / `HTTPS_PROXY` / `LLM_REQ_TIMEOUT_MS`；`provider.apiKey` 随请求传入，不硬编码。`/api/ai/generate-mote*` 仅返回预览（`created: false`），确认后由前端调导入/文档接口入库。
5. **删除顺序**：`DELETE /api/doc/node/:key/permanent` 仅允许删除已软删除（`isDeleted: true`）节点。

## 3. 代码地图

```text
motes-frontend/                   # Vue 3.5 + Vite 7 + Ant Design Vue 4 + AntV X6 + Pinia
└── src/
    ├── router/index.ts           # 路由与登录守卫（/home /login /documents /folder/:id /mote/:id /trash /ai）
    ├── views/                    # HomePage / LoginPage / AppLayout / NotFoundPage
    ├── components/
    │   ├── layout/               # 头部、侧边栏、文档网格、AppMote、AI 生成与生枝弹窗
    │   ├── map/                  # AntV X6 渲染与事件（MapRender / graphRenderer / graphEvents / NodeCard）
    │   └── note/                 # 大纲渲染与滚动同步（NoteRender / NoteOutline / OutlineNode / useNoteScroll）
    ├── stores/                   # userStore / docStore / aiStore / moteStore + stores/mote/*
    ├── services/                 # api.ts（Axios + 401 刷新）及 user/doc/mote/ai API
    └── i18n/locales/             # zh-CN.ts / en-US.ts

motes-backend/                    # Express 4 + Mongoose 8 + TS 5 + JWT + Multer(20MB) + pdf-parse + mammoth
├── env.example                   # 环境变量模板
└── src/
    ├── app.ts                    # Express 入口、10MB JSON、CORS、路由挂载、/api/health、错误处理
    ├── config/                   # database.ts / defaultData.ts
    ├── middleware/auth.ts        # JWT Bearer 鉴权
    ├── routes/ & controllers/    # user / doc / mote / ai
    ├── services/                 # user/doc/mote 业务、llmService、documentParser、textPreprocess
    ├── models/                   # User / Doc / Mote Schema 与索引
    └── utils/                    # jwt.ts / idGenerator.ts / outlineToMote.ts
```

## 4. 常用命令

```bash
# 后端（motes-backend/）
cd motes-backend && npm install
cp env.example .env
npm run dev          # tsx src/app.ts (http://localhost:3000)
npm run build        # rimraf dist && tsc
npm start            # node dist/app.js
npm run lint         # eslint src --ext .ts,.js  (修复: npm run lint:fix)
npx tsc --noEmit     # 仅类型检查

# 前端（motes-frontend/）
cd motes-frontend && npm install
npm run dev          # vite (http://localhost:5173)
npm run type-check   # vue-tsc --build
npm run build        # 并行 type-check + vite build  (预览: npm run preview)
npm run lint         # eslint . --fix
npm run format       # prettier --write src/
```

## 5. 变更耦合与自检

- 改动后端路由、参数或错误码 -> 同步 `motes-frontend/src/services/*.ts` 与 [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)。
- 改动界面文案或 AI 预设 -> 同步 `src/i18n/locales/{zh-CN,en-US}.ts`。
- 改动快捷键或双视图交互 -> 核对 `stores/mote/keyboardStore.ts`、`components/map/`、`components/note/` 并更新 [motes-frontend/README.md](./motes-frontend/README.md)。
- 提交前确认对应端的 `lint` + `build`/`type-check` 通过，禁止提交 `.env`、密钥或本机绝对路径。

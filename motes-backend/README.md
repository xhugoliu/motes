# Motes 后端服务

[项目 README](../README.md) · [前端说明](../motes-frontend/README.md) · [API 文档](../API_DOCUMENTATION.md) · [Agent 指南](../AGENTS.md)

基于 **Express 4 + TypeScript + MongoDB (Mongoose 8)** 的 RESTful API 服务，负责 JWT 用户认证、文档树与脑图笔记持久化、文档文件解析及 OpenAI 兼容 / Ollama LLM 调用转发。

## 目录结构

```text
motes-backend/
├── env.example                 # 环境变量模板
├── package.json                # 依赖与脚本
├── start-with-proxy.ps1 / .bat # Windows 代理启动辅助脚本
└── src/
    ├── app.ts                  # Express 入口、CORS、10MB JSON 限制、路由挂载与全局错误处理
    ├── config/
    │   ├── database.ts         # MongoDB 连接与生命周期监听
    │   └── defaultData.ts      # 新用户默认文档树（zh-CN / en-US）
    ├── middleware/auth.ts      # JWT Bearer 鉴权中间件
    ├── routes/                 # user.ts / doc.ts / mote.ts / ai.ts（multer 20MB 内存上传）
    ├── controllers/            # 参数校验与响应封装（user / doc / mote / ai）
    ├── services/               # user/doc/mote 业务、llmService、documentParser、textPreprocess
    ├── models/                 # User / Doc / Mote Mongoose Schema 与索引
    ├── types/                  # common.ts / externals.d.ts
    └── utils/                  # jwt.ts / idGenerator.ts / outlineToMote.ts
```

## 环境要求与配置

- Node.js >= 18.0.0，MongoDB >= 5.0.0

```bash
cd motes-backend
npm install
cp env.example .env
```

### 运行时环境变量

以下变量由 `src/` 代码通过 `process.env` 直接读取：

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `PORT` | `3000` | HTTP 监听端口 |
| `MONGODB_URI` | `mongodb://localhost:27017/motes` | MongoDB 连接串 |
| `CORS_ORIGIN` | `http://localhost:5173` | 允许的前端来源 |
| `JWT_SECRET` | 代码内置开发默认值 | Access Token 签名密钥（生产必填） |
| `JWT_EXPIRES_IN` | `7d` | Access Token 有效期 |
| `REFRESH_TOKEN_SECRET` | 代码内置开发默认值 | Refresh Token 签名密钥（生产必填） |
| `REFRESH_TOKEN_EXPIRES_IN` | `30d` | Refresh Token 有效期 |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | OpenAI 兼容默认基址（可被请求内 `provider.baseUrl` 覆盖） |
| `OLLAMA_BASE_URL` | `http://localhost:11434/v1` | Ollama 兼容默认基址 |
| `LLM_REQ_TIMEOUT_MS` | `300000` | 上游 LLM 请求超时（毫秒） |
| `HTTP_PROXY` / `HTTPS_PROXY` | 无 | 可选代理地址，经 `https-proxy-agent` 注入 LLM 请求 |

`env.example` 中还预留了 `MONGODB_DB_NAME`、`NODE_ENV`、`RATE_LIMIT_WINDOW_MS`、`RATE_LIMIT_MAX_REQUESTS` 作为配置占位。OpenAI API Key 由前端请求体 `provider.apiKey` 传入，不依赖后端环境变量。

## 常用脚本

```bash
npm run dev        # 开发启动（tsx src/app.ts，监听 http://localhost:3000）
npm run build      # 清理 dist 并执行 tsc 编译
npm start          # 启动生产构建（node dist/app.js）
npm run lint       # ESLint 检查（eslint src --ext .ts,.js）
npm run lint:fix   # ESLint 自动修复
npx tsc --noEmit   # 仅执行类型检查
```

## 接口概览

完整请求参数、数据模型与错误码见 [API_DOCUMENTATION.md](../API_DOCUMENTATION.md)：

- **系统**：`GET /api/health`
- **用户**：`POST /api/user/{register,login,logout,refresh}`
- **文档树**：`GET/PUT /api/doc/tree`、`POST /api/doc/node`、`POST /api/doc/node/:key/duplicate`、`PUT /api/doc/node/:key/{rename,move,delete,restore}`、`DELETE /api/doc/node/:key/permanent`
- **脑图笔记**：`GET/PUT /api/mote/:docKey`、`GET /api/mote/:docKey/export`、`POST /api/mote/import`
- **AI**：`POST /api/ai/{generate-mote,generate-mote-file,expand-node}`（支持 PDF via `pdf-parse`、DOCX via `mammoth`、Markdown / 纯文本）

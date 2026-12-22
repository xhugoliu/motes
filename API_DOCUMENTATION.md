# Motes API 文档

[项目 README](./README.md) · [前端说明](./motes-frontend/README.md) · [后端说明](./motes-backend/README.md) · [Agent 指南](./AGENTS.md)

## 基础约定

- **Base URL**: `http://localhost:3000/api`
- **认证方式**: `Authorization: Bearer <accessToken>`（JWT，包含 `userId` / `username`）
- **请求体限制**: JSON / URL-encoded 上限 `10MB`；AI 文件上传（`multipart/form-data`）上限 `20MB`
- **统一响应格式**:
  - 成功：`{ "success": true, "data": ... }` 或 `{ "success": true, "message": "..." }`
  - 失败：`{ "success": false, "error": { "code": "<ERROR_CODE>", "message": "...", "details"?: "..." } }`

## 数据模型与索引

定义位于 `motes-backend/src/models/{User,Doc,Mote}.ts`：

### User (`users`)

| 字段 | 类型 | 约束 / 说明 |
| --- | --- | --- |
| `_id` | `ObjectId` | 主键 |
| `username` | `string` | 唯一索引，2–20 字符 |
| `email` | `string` | 唯一索引，小写存储 |
| `password` | `string` | `bcryptjs`（salt=10）哈希存储 |
| `createdAt` / `updatedAt` | `Date` | Mongoose `timestamps` |

### Doc (`docs`)

每个用户唯一对应一棵文档树（`docTree` 根节点 `key === userId.toString()`），索引：`{ userId: 1 }`（unique）、`{ userId: 1, "docTree.key": 1 }`。

```ts
interface DocNode {
  key: string
  title: string
  type: 'folder' | 'mote'
  isDeleted?: boolean // 默认 false，支持软删除与回收站恢复
  children?: DocNode[]
}
```

### Mote (`motes`)

每个 `mote` 类型文档节点对应一条记录（`docId === DocNode.key`，根节点 `moteTree.id === docId` 且 `parentId === ""`），唯一索引：`{ docId: 1 }`。

```ts
interface MoteNode {
  id: string
  text: string
  collapsed: boolean
  parentId: string
  children?: MoteNode[]
}
```

## 系统与用户接口

| 方法 | 路径 | 鉴权 | 请求体 / 参数 | 成功状态与返回 `data` / `message` |
| --- | --- | --- | --- | --- |
| `GET` | `/api/health` | 否 | 无 | `200`: `{ success, message, timestamp }` |
| `POST` | `/api/user/register` | 否 | `{ username, email, password }` | `201`: `{ user, token, refreshToken }` |
| `POST` | `/api/user/login` | 否 | `{ username, password }`（`username` 可填用户名或邮箱） | `200`: `{ user, token, refreshToken }` |
| `POST` | `/api/user/logout` | 是 | 无 | `200`: `message: "登出成功"` |
| `POST` | `/api/user/refresh` | 否 | `{ refreshToken }` | `200`: `{ token, refreshToken }` |

## 文档管理接口 (`/api/doc`)

以下接口均需要 JWT 鉴权，操作范围自动限定在当前用户的文档树内。

| 方法 | 路径 | 请求体 / 查询参数 | 成功状态与说明 |
| --- | --- | --- | --- |
| `GET` | `/api/doc/tree` | `?language=zh-CN\|en-US`（可选，默认 `zh-CN`） | `200`: `{ docTree }`；若不存在则自动创建默认文档树 |
| `PUT` | `/api/doc/tree` | `{ docTree }` | `200`: 全量替换文档树 |
| `POST` | `/api/doc/node` | `{ title, type: "folder"\|"mote", parentKey }` | `201`: `{ newNode, message }` |
| `POST` | `/api/doc/node/:key/duplicate` | 无 | `201`: `{ duplicatedNode, message }`；递归复制并重生成所有 ID，标题追加 `" (副本)"` |
| `PUT` | `/api/doc/node/:key/rename` | `{ title }` | `200`: `{ updatedNode, message }` |
| `PUT` | `/api/doc/node/:key/move` | `{ newParentKey, position? }` | `200`: 移动节点至目标父节点指定位置 |
| `PUT` | `/api/doc/node/:key/delete` | 无 | `200`: 软删除（标记 `isDeleted: true`） |
| `PUT` | `/api/doc/node/:key/restore` | 无 | `200`: 从回收站恢复节点及子节点 |
| `DELETE` | `/api/doc/node/:key/permanent` | 无 | `200`: 永久删除；仅允许对已软删除节点调用，否则返回 `400 INVALID_OPERATION` |

## 脑图笔记接口 (`/api/mote`)

以下接口均需要 JWT 鉴权；访问前校验 `docKey` 必须属于当前用户的文档树。

| 方法 | 路径 | 请求体 / 查询参数 | 成功状态与说明 |
| --- | --- | --- | --- |
| `GET` | `/api/mote/:docKey` | 无 | `200`: `{ docKey, moteTree }`；若尚未创建则按文档标题初始化默认脑图 |
| `PUT` | `/api/mote/:docKey` | `{ moteTree }` | `200`: 保存完整 `moteTree` |
| `GET` | `/api/mote/:docKey/export` | `?format=json\|markdown`（默认 `json`） | `200`: `{ filename, content, size }`（`content` 为 Base64 Data URL） |
| `POST` | `/api/mote/import` | `{ parentKey, format?, title?, moteTree?, markdownContent? }` | `201`: `{ newNode, message }`；`format` 默认 `"json"`，Markdown 按 `#`–`######` 标题层级解析并重生成节点 ID |

## AI 功能接口 (`/api/ai`)

以下接口均需要 JWT 鉴权，底层由 `LLMService` 统一转发至 OpenAI 兼容 `/chat/completions` 接口（支持 `HTTP_PROXY` / `HTTPS_PROXY` 代理与 `LLM_REQ_TIMEOUT_MS` 超时配置）。

### 通用 `provider` 配置

```ts
interface ProviderConfig {
  type: 'openai' | 'ollama'
  model: string
  apiKey?: string       // OpenAI 兼容服务必填；随请求传递，不在服务端硬编码
  baseUrl?: string      // 可选；默认读取 OPENAI_BASE_URL / OLLAMA_BASE_URL
  temperature?: number  // 0–2
  top_p?: number        // 0–1
}
```

### 1. 文本 / 主题生成脑图预览

- **端点**: `POST /api/ai/generate-mote`（`application/json`）
- **请求体**:
  - `inputType`: `'theme' | 'text'`（必填）
  - `theme` / `text`: 对应输入内容
  - `docParentKey`: 目标父文件夹 `key`（必填）
  - `title`: 自定义标题（可选，缺省采用模型生成标题）
  - `provider`: `ProviderConfig`（必填 `type`、`model`）
  - `options`: `{ depthLimit?: 4, branchingFactor?: 4, language?: '中文', maxTokens?: 1200 }`（`maxTokens` 上限 `2000`）
- **响应 `200`**: `{ title, moteTree, docParentKey, created: false, fallbackUsed }`（仅返回预览数据，确认后由前端调用导入/创建接口持久化）

### 2. 文件上传生成脑图预览

- **端点**: `POST /api/ai/generate-mote-file`（`multipart/form-data`，文件上限 `20MB`）
- **表单字段**:
  - `document`: 上传文件（必填；支持 `.pdf`、`.docx`/`.doc`、`.md`、`text/*`）
  - `docParentKey`: 目标父文件夹 `key`（必填）
  - `provider`: `ProviderConfig` JSON 字符串（必填 `type`、`model`）
  - `title`、`options`（JSON 字符串）、`create`（可选，当前仍返回 `created: false` 预览）
- **响应 `200`**: `{ title, moteTree, docParentKey, created: false, fallbackUsed, parsedMeta: { mimeType, fileName, ext, source } }`

### 3. 节点扩展（AI 生枝）

- **端点**: `POST /api/ai/expand-node`（`application/json`）
- **请求体**:
  - `moteTree`: 当前完整 `MoteNode` 树（必填；服务端内部用 `***text***` 标记目标节点供上下文理解）
  - `selectedNodeId` / `selectedNodeText`: 选中节点 ID 与文本（必填）
  - `provider`: `ProviderConfig`（必填 `type`、`model`）
  - `options`: `{ maxNewNodes?: 4, depth?: 4, language?: '中文' }`（`maxNewNodes`、`depth` 上限均为 `16`）
- **响应 `200`**: `{ expandedNode: { text, children }, fallbackUsed }`

## 错误码与 HTTP 状态码

| 错误码 (`error.code`) | 常见 HTTP 状态码 | 含义 |
| --- | --- | --- |
| `BAD_REQUEST` | `400` | AI 接口缺少必要参数或上传文件 |
| `VALIDATION_ERROR` | `400` | 用户 / 文档 / 笔记字段或格式校验失败 |
| `INVALID_OPERATION` | `400` | 非法业务操作（如直接硬删除未软删除节点） |
| `EMPTY_CONTENT` | `400` | 上传文档未能解析出有效文本 |
| `PROVIDER_MODEL_NOT_FOUND` | `400` | Ollama / 上游未找到指定模型 |
| `UNAUTHORIZED` | `401` | 缺少、无效或过期的 Access / Refresh Token |
| `INVALID_CREDENTIALS` | `401` | 登录用户名/邮箱或密码错误 |
| `NOT_FOUND` | `404` | 接口、文档树、节点或脑图笔记不存在（含跨用户校验失败） |
| `USER_EXISTS` | `409` | 注册用户名或邮箱已存在 |
| `PROVIDER_ERROR` | `502` | 上游 LLM HTTP 请求失败 |
| `LLM_INVALID_OUTPUT` | `502` | 模型输出无法解析为合法 JSON 结构 |
| `SAVE_ERROR` / `UPDATE_ERROR` / `INTERNAL_ERROR` | `500` | 数据库写入失败或未捕获的服务端异常 |

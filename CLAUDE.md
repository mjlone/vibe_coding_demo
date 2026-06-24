# CLAUDE.md

## 项目简介

**工厂设备故障诊断 AI 智能体**（fault-diagnosis-ai）— 本地测试版

为工厂维修师傅提供 AI 辅助故障诊断系统的**本地开发/原型验证项目**。师傅输入工单号或自然语言描述故障，系统通过 RAG 检索维修手册 + 历史案例库，输出故障原因（按概率排序）+ 分步排查方案 + 安全提示。

> 本项目为本地测试验证用途，技术栈做轻量化处理，不涉及生产部署。后续验证通过后再按生产方案升级。

---

## 项目架构

```
fault-diagnosis-ai/
├── frontend/          # Vue 3 前端
├── backend/           # Python FastAPI 后端（含文档解析、AI 引擎）
├── data/              # 本地数据存储目录
│   ├── db.sqlite3     # SQLite 数据库文件
│   ├── uploads/       # 上传的手册原件（替代 MinIO）
│   └── chroma/        # ChromaDB 向量数据（替代 Milvus）
└── docs/              # 项目文档
```

> 对比生产方案：去掉 doc-processor 独立服务、llm-service 独立容器、nginx、docker-compose。
> 文档解析在后端内同步/异步执行，LLM 通过本地 Ollama 或远程 API 调用。

服务间通信：
- 前端 → 后端：HTTP REST + SSE 流式（Vite dev proxy 代理，无需 Nginx）
- 后端 → LLM：HTTPS（阿里云百炼 DashScope API，OpenAI 兼容格式）
- 后端 → 向量库：本地进程内调用（ChromaDB embedded）
- 后端 → 数据库：本地 SQLite 文件

---

## 技术栈

### 前端（frontend/）

| 模块 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 框架 | Vue 3 | ^3.4 | SPA 框架，Composition API |
| 语言 | TypeScript | ^5.3 | 类型安全 |
| 构建工具 | Vite | ^5 | 开发服务器（自带 proxy 代理后端）+ 打包 |
| UI 库 | Element Plus | ^2.7 | 组件库（表格/表单/上传/对话框） |
| 状态管理 | Pinia | ^2.1 | 全局状态（会话/用户/知识库） |
| HTTP 客户端 | Axios | ^1.7 | API 请求封装 |
| 路由 | Vue Router | ^4.3 | SPA 路由 |
| Markdown 渲染 | markdown-it + highlight.js | -- | AI 回复渲染 |
| SSE 流式 | 原生 EventSource | -- | 接收后端流式 token |

前端页面清单：

| 页面 | 文件 | 说明 |
|------|------|------|
| 对话主界面 | `views/Chat.vue` | 左侧会话列表 + 右侧对话区域，SSE 流式渲染 |
| 知识库管理 | `views/Knowledge.vue` | 手册上传/列表/解析状态/分块预览 |
| 工单查看 | `views/WorkOrder.vue` | 工单列表/详情（本地 Mock 数据） |
| 数据统计 | `views/Dashboard.vue` | 故障分布/诊断次数 |
| 登录 | `views/Login.vue` | 登录（本地开发简化鉴权） |

### 后端（backend/）

| 模块 | 技术 | 版本 | 用途 | 轻量替代说明 |
|------|------|------|------|------------|
| Web 框架 | FastAPI | ^0.111 | 异步 API，自动 OpenAPI 文档 | 保持不变 |
| AI 框架 | LangChain | ^0.2 | Agent（ReAct）+ RAG 工具链 | 保持不变 |
| ORM | SQLAlchemy 2.0 | ^2.0 | ORM 模型定义 | 保持不变，驱动换为 aiosqlite |
| 数据库驱动 | aiosqlite | ^0.20 | SQLite 异步驱动 | **替代 asyncpg + PostgreSQL** |
| 数据校验 | Pydantic v2 | ^2.7 | 请求/响应模型 | 保持不变 |
| 向量数据库 | chromadb | ^0.5 | 嵌入式向量数据库 | **替代 Milvus**（无需独立服务） |
| 文件存储 | 本地文件系统 | -- | `data/uploads/` 目录 | **替代 MinIO** |
| 会话缓存 | 内存 dict / 文件 | -- | 进程内存储 | **替代 Redis** |
| 认证 | python-jose + passlib | -- | JWT + bcrypt | 保持不变 |
| PDF 解析 | PyMuPDF (fitz) | ^1.24 | PDF 文本+图片提取 | **替代 MinerU**（更轻量） |
| OCR | pytesseract | ^0.3 | 扫描件 OCR | **替代 PaddleOCR**（安装更简单） |
| Word 解析 | python-docx | ^1.1 | .docx 文本+表格提取 | 保持不变 |
| 分块 | LangChain TextSplitter | -- | 512 tokens/chunk | 保持不变 |
| 后台任务 | FastAPI BackgroundTasks | -- | 文档解析异步执行 | **替代 Celery**（无需 Redis broker） |

后端目录结构：

```
backend/app/
├── api/               # 路由层
│   ├── auth.py        # POST /login, GET /me
│   ├── chat.py        # 会话 + 消息（SSE 流式）
│   ├── knowledge.py   # 手册上传/列表/删除/重新解析
│   ├── workorder.py   # 工单查询（本地 Mock）
│   ├── stats.py       # 统计接口
│   └── deps.py        # 依赖注入（get_db, get_current_user）
├── core/              # AI 引擎
│   ├── agent.py       # LangChain ReAct Agent 定义
│   ├── rag.py         # 检索引擎（ChromaDB 向量检索 + 关键词过滤）
│   ├── llm.py         # LLM 客户端封装（DashScope API，OpenAI SDK 兼容）
│   ├── embedding.py   # Embedding 封装（DashScope text-embedding-v3）
│   ├── document.py    # 文档解析（PyMuPDF + pytesseract + python-docx）
│   └── tools.py       # Agent 工具集（工单查询/知识库检索/案例检索）
├── models/            # SQLAlchemy ORM 模型
│   ├── user.py
│   ├── machine.py
│   ├── manual.py
│   ├── workorder.py
│   ├── fault_case.py
│   └── chat.py
├── schemas/           # Pydantic 请求/响应模型
│   ├── auth.py
│   ├── chat.py
│   ├── knowledge.py
│   ├── workorder.py
│   └── stats.py
├── services/          # 业务逻辑层
│   ├── auth_service.py
│   ├── chat_service.py
│   ├── knowledge_service.py
│   ├── workorder_service.py
│   └── stats_service.py
├── mock/              # 本地 Mock 数据
│   └── workorders.py  # 工单 Mock 数据（替代外部工单系统）
├── config.py          # Pydantic Settings（环境变量配置）
├── database.py        # SQLAlchemy async engine + session（SQLite）
└── main.py            # FastAPI app 入口 + CORS + 路由注册
```

### LLM 推理（阿里云 API）

| 组件 | 方案 | 说明 |
|------|------|------|
| API 平台 | **阿里云百炼（DashScope）** | 通义千问官方 API，按 token 计费 |
| 对话模型 | **qwen-plus** 或 **qwen-max** | 主力推理模型，中文能力强 |
| 备选模型 | **qwen-turbo** | 轻量快速模型，用于意图识别等简单任务 |
| Embedding | **text-embedding-v3**（DashScope） | 文本向量化，1024 维 |
| SDK | **openai** (Python) | DashScope 兼容 OpenAI API 格式，用 openai SDK 即可调用 |

调用方式（OpenAI 兼容接口）：
```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-xxx",                          # 阿里云百炼 API Key
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)

# 对话
response = client.chat.completions.create(
    model="qwen-plus",
    messages=[{"role": "user", "content": "..."}],
    stream=True
)

# Embedding
embedding = client.embeddings.create(
    model="text-embedding-v3",
    input="主轴不启动"
)
```

> 无需本地 GPU，无需部署 Ollama/vLLM。开发环境只需一个 API Key 即可运行全部功能。
> 生产迁移时：若需私有化部署，将 base_url 切换为本地 vLLM 地址，代码无需改动。

---

## 数据库设计

### SQLite（关系数据，文件: `data/db.sqlite3`）

| 表名 | 说明 | 关键字段 |
|------|------|---------|
| `users` | 用户（师傅/管理员） | id(UUID), username, role(technician\|admin) |
| `machine_models` | 机器型号 | id, model_code(CNC-5000X), model_name |
| `manuals` | 维修手册元数据 | id, machine_id(FK), file_path(本地路径), status(processing\|ready\|failed), chunk_count |
| `manual_chunks` | 手册分块 | id, manual_id(FK), chroma_id, content, page_number, section_title, chunk_type |
| `work_orders` | 工单数据（本地 Mock） | id, wo_number(WO-2026-03891), machine_id(FK), status(open\|in_progress\|closed) |
| `fault_cases` | 故障案例（工单关闭自动生成） | id, work_order_id(FK), machine_id(FK), fault_type, root_cause, solution, chroma_id |
| `chat_sessions` | 对话会话 | id, user_id(FK), work_order(可选) |
| `chat_messages` | 对话消息 | id, session_id(FK), role(user\|assistant), content, references(JSON) |

关系：
- `manuals` → `machine_models`（多对一）
- `manual_chunks` → `manuals`（多对一）
- `work_orders` → `machine_models`（多对一）
- `fault_cases` → `work_orders`（一对一）
- `chat_messages` → `chat_sessions`（多对一）

### ChromaDB（向量数据，目录: `data/chroma/`）

Collection: `knowledge_base`

| Metadata Key | 类型 | 说明 |
|-------------|------|------|
| source_type | string | `manual` 或 `case` |
| machine_model | string | 机器型号，用于 where 过滤 |
| chunk_type | string | troubleshooting / alarm_code / wiring / general |
| doc_id | string | 关联 SQLite 的 manual_chunks.id 或 fault_cases.id |
| page | int | 手册页码 |

向量维度：1024（text-embedding-v3）
距离度量：cosine

> ChromaDB 为嵌入式向量数据库，数据持久化到本地目录，无需启动独立服务。
> 生产迁移时：ChromaDB collection → Milvus collection，字段映射直接对应。

### 本地文件存储（`data/uploads/`）

```
data/uploads/
├── manuals/
│   ├── {manual_id}.pdf
│   ├── {manual_id}.docx
│   └── ...
└── temp/          # 临时文件（解析完成后可清理）
```

> 生产迁移时：本地文件 → MinIO bucket，file_path 字段改为 MinIO object key。

---

## API 文档

Base URL: `/api`

本地开发模式下鉴权可简化：默认提供测试 token，或关闭鉴权中间件。

### 认证

```
POST   /api/auth/login
  Body:     { username: string, password: string }
  Response: { access_token: string, token_type: "bearer", user: { id, username, name, role } }

GET    /api/auth/me
  Response: { id, username, name, role }
```

### 对话

```
POST   /api/chat/sessions
  Body:     { work_order?: string }
  Response: { id, work_order, started_at }

GET    /api/chat/sessions
  Query:    ?page=1&page_size=20
  Response: { items: [{id, work_order, started_at, last_message}], total }

GET    /api/chat/sessions/{session_id}
  Response: { id, work_order, messages: [{id, role, content, references, created_at}] }

DELETE /api/chat/sessions/{session_id}
  Response: 204

POST   /api/chat/sessions/{session_id}/messages
  Body:     { content: string }
  Response: text/event-stream（SSE 流式）
  SSE Event: data: {"token": "...", "done": false, "references": null}
  SSE Event: data: {"token": "", "done": true, "references": [{"manual_id", "page", "section"}]}
```

### 知识库

```
POST   /api/knowledge/manuals
  Body:     multipart/form-data { file, machine_model_id, title, version }
  Response: { id, status: "processing" }

GET    /api/knowledge/manuals
  Query:    ?machine_model_id=xxx&status=ready&page=1&page_size=20
  Response: { items: [{id, title, version, machine_model, file_type, status, chunk_count, created_at}], total }

GET    /api/knowledge/manuals/{manual_id}
  Response: { id, title, version, machine_model, file_type, status, chunk_count, page_count }

DELETE /api/knowledge/manuals/{manual_id}
  Response: 204（同步删除 ChromaDB 向量 + 本地文件）

POST   /api/knowledge/manuals/{manual_id}/reparse
  Response: { status: "processing" }

GET    /api/knowledge/manuals/{manual_id}/chunks
  Query:    ?page=1&page_size=20
  Response: { items: [{id, chunk_index, content, page_number, section_title, chunk_type}], total }

POST   /api/knowledge/annotations
  Body:     { machine_model_id, title, content, fault_type }
  Response: { id }

GET    /api/knowledge/models
  Response: [{ id, model_code, model_name, manufacturer }]

POST   /api/knowledge/models
  Body:     { model_code, model_name, manufacturer? }
  Response: { id, model_code, model_name }
```

### 工单（本地 Mock）

```
GET    /api/workorders
  Query:    ?status=open&page=1&page_size=20
  Response: { items: [{id, wo_number, machine_model, fault_description, status, reported_at}], total }

GET    /api/workorders/{wo_number}
  Response: { id, wo_number, machine_model, fault_description, status, reported_at, history: [{date, fault, solution}] }

POST   /api/workorders/closed
  Body:     { wo_number, solution_notes }
  Response: { status: "case_created" }
```

> 本地测试阶段工单数据从 `backend/app/mock/workorders.py` 读取，
> 后续对接真实工单系统时替换 workorder_service.py 中的数据源即可。

### 统计

```
GET    /api/stats/overview
  Response: { total_diagnoses, total_manuals, total_cases, avg_diagnosis_time_seconds }

GET    /api/stats/fault-distribution
  Query:    ?period=month&year=2026&month=6
  Response: { by_model: [{model, count}], by_type: [{fault_type, count}] }
```

---

## 开发环境启动

```bash
# 1. 获取阿里云百炼 API Key
#    访问 https://bailian.console.aliyun.com/ 开通百炼服务，创建 API Key

# 2. 配置环境变量
cd backend
cp .env.example .env
# 编辑 .env，填入:
#   DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxx
#   LLM_MODEL=qwen-plus
#   EMBEDDING_MODEL=text-embedding-v3

# 3. 启动后端
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# 4. 启动前端
cd frontend
npm install
npm run dev  # Vite dev server, 自动代理 /api → localhost:8000
```

---

## 生产升级路径（后续）

当前本地测试版与生产版的差异，后续升级时逐项替换：

| 本地测试 | 生产方案 | 升级要点 |
|---------|---------|---------|
| SQLite | PostgreSQL 16 | SQLAlchemy 模型无需改动，仅换驱动为 asyncpg + 连接串 |
| ChromaDB | Milvus | 向量操作接口类似，需重写 `core/rag.py` 中的向量 CRUD |
| 本地 `data/uploads/` | MinIO | 文件操作封装为 StorageClient 接口，实现 LocalStorage / MinioStorage |
| 阿里云百炼 API (qwen-plus) | vLLM 本地部署 (Qwen2.5-72B) | 均兼容 OpenAI API，`core/llm.py` 仅改 base_url 和 api_key |
| FastAPI BackgroundTasks | Celery + Redis | 任务定义逻辑不变，从 BackgroundTasks 迁移到 Celery task |
| Vite dev proxy | Nginx | 添加 nginx 配置，托管前端静态资源 |
| Mock 工单数据 | 对接真实工单系统 API | 替换 `workorder_service.py` 数据源 |

---

## 开发 Skills

### 后端开发
- **Python 3.11+**: 异步编程，类型注解
- **FastAPI**: 路由定义、依赖注入、SSE 流式响应、BackgroundTasks
- **LangChain**: ReAct Agent 构建、自定义 Tool 编写、Prompt 工程
- **SQLAlchemy 2.0**: ORM 模型定义、aiosqlite 异步驱动
- **ChromaDB**: 嵌入式向量数据库操作（创建 collection、插入、查询、where 过滤）
- **PyMuPDF + pytesseract**: PDF 文本提取、扫描件 OCR

### AI/ML
- **RAG 工程**: 文档分块策略、向量检索、检索质量评估
- **Prompt 工程**: System Prompt 设计（安全约束、引用规范、输出格式）
- **DashScope API**: 阿里云百炼平台调用（OpenAI SDK 兼容接口）、流式输出、Embedding

### 前端开发
- **Vue 3 + TypeScript**: Composition API、组件设计
- **Element Plus**: 表格/表单/上传组件
- **SSE 流式渲染**: EventSource + Markdown 实时渲染
- **Pinia**: 状态管理

---

## 开发规范

- 后端代码风格：Ruff（linter + formatter），遵循 PEP 8
- 前端代码风格：ESLint + Prettier，遵循 Vue 官方风格指南
- 分支策略：`main` → `feature/*`（本地测试项目可简化分支流程）
- 提交信息：`type(scope): description`，如 `feat(chat): add SSE streaming response`
- 测试：后端 pytest，前端 vitest；AI 核心模块需有检索准确率测试集
- 所有 API 变更需同步更新本文档的 API 章节

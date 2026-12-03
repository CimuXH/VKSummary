<div align="center">

<img src="frontend/src/assets/vksummary_logo_dark.svg" width="320" alt="VKSummary" />

# 把视频内容，整理成可以追问的知识

**B 站字幕 → AI 知识框架 → 交互式思维导图 → Chat 问答**

支持本地知识库检索、独立对话、长上下文管理和远程 Docker 工作区。

[界面预览](#界面预览) · [快速开始](#快速开始) · [功能与技术](#功能与技术) · [远程沙箱](#远程沙箱可选)

</div>

## 界面预览

### 从一个视频链接开始

粘贴 B 站链接，解析单视频、合集或分 P，选择要处理的内容。

![VKSummary 首页，提供视频链接输入与解析入口](docs/images/home.png)

### 用思维导图回顾知识

按层级浏览知识框架，点击节点阅读详细讲解；合集可以切换分集，并从大纲定位节点。

![思维导图界面，以 Redis 缓存设计示例展示知识节点](docs/images/mindmap.png)

### 在独立会话中继续追问

每个页签保存自己的消息和草稿，可以在回答生成期间切换对话。需要查字幕或运行代码时，由模型按需发现工具。

![Chat 界面，以示例问答展示独立会话](docs/images/chat.png)

<sub>截图来自本项目实际运行的前端。导图和聊天使用示例数据展示界面，未调用视频解析或大模型生成这些示例。截图不含个人配置或凭据。</sub>

## 功能与技术

| 能力 | 项目中的实现 |
| --- | --- |
| 视频与字幕 | 解析单视频、合集和分 P，使用 B 站登录 Cookie 获取 CC 字幕 |
| 知识框架 | LangGraph 编排提取、审查、修订，输出层级化知识节点 |
| 思维导图 | SVG 交互导图、节点讲解、分集切换与大纲导航 |
| 字幕问答 | Chroma 向量检索 + SQLite FTS5 关键词检索，RRF 融合排序 |
| 中文检索 | 中文双字切分 + `unicode61`，完整短语优先，旧关键词索引自动迁移 |
| 工具调用 | 按需发现字幕检索、历史消息回读和沙箱执行工具 |
| 对话记忆 | SQLite 保存完整问答，按 token 预算生成带来源消息 ID 的摘要 |
| 远程执行 | 按会话创建 Docker 工作区，跨轮复用、资源限额和空闲回收 |
| 实时进度 | SSE 推送处理进度与 Chat 流式回答 |

前端使用 **React 18、Vite、Tailwind CSS**，后端使用 **FastAPI、Uvicorn**。字幕向量化使用仓库内的 **bge-small-zh-v1.5** 模型。

## 快速开始

准备 **Python 3.11 或 3.12**、**Node.js 18+** 和 **Git LFS**。模型服务需兼容 OpenAI API，Chat 模型需支持流式工具调用。获取字幕需要 B 站登录 Cookie，视频本身也需要有可获取的字幕。

### 1. 下载与安装

以下命令适用于 **Windows CMD**。已有项目时，进入项目目录后从安装依赖开始。

```cmd
git lfs install
git clone https://github.com/CimuXH/VKSummary.git
cd VKSummary
git lfs pull

python -m venv .venv
call .venv\Scripts\activate.bat
python -m pip install -r backend\requirements.txt
npm --prefix frontend ci
if not exist backend\.env copy backend\.env.example backend\.env
```

### 2. 启动后端

在项目根目录打开一个 CMD 窗口。

```cmd
call .venv\Scripts\activate.bat
cd backend\app
python main.py
```

后端运行于 `http://localhost:5000`。

### 3. 启动前端

在项目根目录再打开一个 CMD 窗口。

```cmd
npm --prefix frontend run dev
```

浏览器打开 **http://localhost:3000**。Vite 将 `/api` 请求转发到后端。

### 4. 配置并使用

1. 打开右上角环境配置，填写模型名称、API 地址、API Key 和 B 站 Cookie，再测试连通性。Cookie 获取方式见页面内教程。
2. 粘贴视频链接，选择分集并开始处理。
3. 等待字幕下载和知识提取完成，打开思维导图浏览结果。
4. 点击右上角 Chat 提问，或新建页签讨论另一个话题。

配置保存在本机 `backend/.env`。公开仓库提供空值示例，个人密钥与 Cookie 应保留在本地。

<details>
<summary><strong>Linux / macOS 安装与启动命令</strong></summary>

```bash
git lfs install
git clone https://github.com/CimuXH/VKSummary.git
cd VKSummary
git lfs pull
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
npm --prefix frontend ci
test -f backend/.env || cp backend/.env.example backend/.env
cd backend/app
python main.py
```

另开终端，在项目根目录执行 `npm --prefix frontend run dev`。

</details>

## 工作流程

```mermaid
flowchart LR
    A[视频链接] --> B[解析视频与获取字幕]
    B --> C[提取 → 审查 → 修订]
    C --> D[知识框架与思维导图]
    B --> E[字幕分块与混合索引]
    F[Chat 提问] --> G[会话上下文]
    G --> H[模型按需发现工具]
    H --> E
    H --> I[历史原文回读]
    H --> J[远程 Docker 工作区]
    E --> K[流式回答]
    I --> K
    J --> K
```

<details>
<summary><strong>对话上下文如何管理</strong></summary>

每个新问题读取一次历史快照。默认工作窗口为 32,768 tokens，输入超过 24,000 时将旧问答压成摘要，目标降到 14,000 以内。摘要和原文保存在 SQLite 中，模型可以按消息 ID 回读原文。

同一问题的工具循环复用内存中的消息，发送前做增量预算检查，过长工具结果会裁剪。可在 `backend/.env` 中调整 `CHAT_CONTEXT_WINDOW` 和 `CHAT_MAX_OUTPUT_TOKENS`，修改后重启后端。token 数量由本地估算。

</details>

## 远程沙箱（可选）

启用后，可以在 Chat 中说“运行 Python，把 hello 写入 hello.txt”，下一轮继续读取同一份文件。工作区支持直接访问 IPv4 公网，也可以用 `pip install --target /workspace/lib` 安装 Python 包。

<details>
<summary><strong>部署与连接</strong></summary>

服务器需要 Linux、systemd、Docker、Python 3.11+、pip 和 nftables。将 `deploy/sandbox/` 中的文件复制到服务器的临时目录，在该目录运行：

```sh
sudo sh install.sh
```

Runner 监听服务器的 `127.0.0.1:15051`。将已获授权的 SSH 私钥和经过指纹核对的主机记录分别放入本机项目的：

- `.secrets/vksummary_sandbox_deploy_ed25519`
- `.secrets/vksummary_sandbox_known_hosts`

经 SSH 安全复制服务器的 `/opt/vksummary-sandbox/runner.token` 到本机 `.secrets/runner.token`，在 `backend/.env` 中设置：

```dotenv
SANDBOX_RUNNER_URL=http://127.0.0.1:15051
```

在项目根目录的 CMD 中建立隧道，保留窗口，并重启后端：

```cmd
powershell.exe -NoProfile -ExecutionPolicy Bypass -File deploy\sandbox\connect.ps1 -Server your-server -Login your-ssh-user
```

每个页签第一次执行命令时创建工作区。默认最多保留两个，命令串行执行，空闲 30 分钟回收。普通命令限时 20 秒，直接执行包管理命令限时 90 秒；超时会回收当前工作区。工作区以非 root 用户运行，系统目录只读，临时工作目录限额 16 MiB。公网出站通过项目专用网桥，限制访问宿主机服务、私网和云元数据。

该部署面向受信任用户使用，前后端运行在个人环境中。

</details>

## 项目目录

```text
VKSummary/
├── backend/
│   ├── app/
│   │   ├── api/               # FastAPI 路由
│   │   ├── agent_framework/   # 知识提取、审查与修订
│   │   ├── services/          # Chat、上下文管理与工具
│   │   ├── utils/             # 字幕检索与 SQLite 存储
│   │   └── main.py            # 后端入口
│   ├── data/                  # 本地字幕、总结结果与索引
│   └── tests/                 # 上下文管理回归测试
├── frontend/src/              # React 页面与交互组件
├── deploy/sandbox/            # 远程 Runner、镜像与部署脚本
└── docs/images/               # README 界面截图
```

运行数据位于 `backend/data/`，日志位于 `backend/app/logs/`，本地凭据位于 `backend/.env` 和 `.secrets/`。这些路径已由 Git 忽略规则排除。

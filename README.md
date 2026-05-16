# 智扫通 · 智能客服

基于 LangChain ReAct Agent + RAG 检索增强的扫地机器人智能客服系统。

## 功能特性

- 🤖 **ReAct 思考引擎**：严格遵循"思考→行动→观察→再思考"流程
- 📚 **RAG 知识增强**：从向量数据库检索专业知识回答用户问题
- 🔄 **动态提示词切换**：根据场景自动切换普通客服/报告生成模式
- 👤 **个性化服务**：获取用户信息、天气数据、使用记录等
- 📊 **报告生成**：为用户生成个性化的扫地机器人使用报告
- 🌐 **流式输出**：实时显示 Agent 思考过程

## 可用工具

| 工具 | 说明 |
|------|------|
| `rag_summarize` | 从向量库检索扫地机器人专业知识 |
| `get_weather` | 获取指定城市天气信息 |
| `get_user_location` | 获取用户所在城市 |
| `get_user_id` | 获取用户 ID |
| `get_current_month` | 获取当前月份 |
| `fetch_external_data` | 获取用户指定月份的使用记录 |
| `fill_context_for_report` | 为报告生成注入上下文 |

## 项目结构

```
LangChain-Agent/
├── agent/                    # Agent 核心模块
│   ├── react_agent.py       # ReAct Agent 实现
│   └── tools/               # 工具和中间件
│       ├── agent_tools.py   # Agent 工具定义
│       └── middleware.py    # 中间件
├── config/                   # 配置文件
│   ├── agent.yml           # Agent 配置
│   ├── chroma.yml          # 向量库配置
│   ├── prompts.yml         # 提示词配置
│   └── rag.yml             # RAG/模型配置
├── data/                     # 知识库数据
│   ├── external/           # 外部数据
│   └── *.txt, *.pdf        # 知识文档
├── model/                    # 模型工厂
│   └── factory.py          # 通义千问模型封装
├── prompts/                  # 提示词模板
│   ├── main_prompt.txt     # 主提示词
│   ├── rag_summarize.txt   # RAG 总结提示词
│   └── report_prompt.txt    # 报告生成提示词
├── rag/                      # RAG 服务
│   ├── rag_service.py      # RAG 总结服务
│   └── vector_store.py     # 向量存储服务
├── utils/                    # 工具模块
│   ├── config_handler.py   # 配置加载
│   ├── file_handler.py     # 文件处理
│   ├── logger_handler.py   # 日志管理
│   ├── path_tool.py        # 路径工具
│   └── prompt_loader.py    # 提示词加载
├── app.py                   # Streamlit Web 应用入口
└── requirements.txt         # Python 依赖
```

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置环境变量

复制 `.env.example` 为 `.env`，并配置阿里云 DashScope API Key：

```bash
cp .env.example .env
```

编辑 `.env` 文件：
```
DASHSCOPE_API_KEY=your_api_key_here
```

### 3. 启动应用

```bash
streamlit run app.py
```

## 配置说明

### 模型配置 (config/rag.yml)

```yaml
chat_model_name: qwen3-max        # 聊天模型名称
embedding_model_name: text-embedding-v4  # 向量嵌入模型
```

### 向量库配置 (config/chroma.yml)

```yaml
collection_name: agent
persist_directory: chroma_db     # 向量库持久化目录
k: 3                              # 检索返回数量
chunk_size: 200                  # 文本分片大小
chunk_overlap: 20                # 分片重叠大小
```

### 知识库数据

将扫地机器人相关的知识文档（.txt 或 .pdf）放入 `data/` 目录，系统会自动：
1. 计算文件 MD5 去重
2. 分词处理
3. 向量化存储到 ChromaDB

## 技术栈

- **框架**: LangChain + LangGraph
- **向量库**: ChromaDB
- **模型**: 阿里云通义千问 (Qwen3-max)
- **嵌入**: DashScope Embeddings
- **Web**: Streamlit

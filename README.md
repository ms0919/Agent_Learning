# Agent Learning

Java 后端转 Agent 开发工程师的学习仓库（总仓库，包含全部内容）。

## 目录结构

```text
Agent_Learning/
├── Java后端转Agent开发工程师-28周详细学习计划.md   # 总纲：完整路线、逐周计划、项目规格
├── agent-learning-log/              # 每周笔记、实验记录、复盘
├── llm-agent-from-scratch/          # 项目一：从零手写 Agent
├── rag-eval-lab/                    # 项目二：RAG 与检索评测
├── java-ai-lab/                     # Spring AI / LangChain4j 实验
└── enterprise-agent-platform/       # 项目三：旗舰项目（Java + Python + MCP）
```

各子目录的详细说明见其自身的 `README.md`。

## 学习计划

完整路线在 [Java后端转Agent开发工程师-28周详细学习计划.md](./Java后端转Agent开发工程师-28周详细学习计划.md)。

- 周期：28 周
- 投入：每周 12～15 小时，总计约 350～420 小时
- 目标：独立设计、开发、评测、部署一个生产级 Agent 应用，形成可公开验证的求职作品集

## 环境要求

| 项 | 版本 / 选择 |
|---|---|
| Java | 17 或 21（以 Spring AI 兼容矩阵为准）|
| Python | 3.11+ |
| 包管理 | uv（优先）或 venv + pip |
| 数据库 | PostgreSQL + pgvector |
| 缓存 | Redis（按需）|
| 部署 | Docker & Docker Compose |
| 测试 | pytest、JUnit、Testcontainers |

## 安全约定（重要）

本仓库是**公开仓库**，因此：

- ❌ **不提交任何真实密钥**：API Key 只走环境变量或本地未跟踪配置
- ❌ 不提交 `.env`（已加入 `.gitignore`），只提交 `.env.example`
- ❌ 不使用原单位代码、文档、接口、设备数据或内部截图
- ❌ 学习笔记不记录密钥、个人敏感信息、内部保密信息
- ✅ 所有写操作默认作用于模拟业务服务
- ✅ 工具调用默认有超时、参数校验和权限检查

详见学习计划文档 §3.4「开工前安全检查」。

## 分支约定

默认分支 `main`。

## 本地开发

```bash
# 克隆
git clone git@github.com:ms0919/Agent_Learning.git
cd Agent_Learning

# 配置环境变量
cp .env.example .env
# 编辑 .env 填入真实值（.env 不会被提交）

# 日常同步
git add .
git commit -m "描述改动"
git push
```

永远相信美好的事情即将发生！

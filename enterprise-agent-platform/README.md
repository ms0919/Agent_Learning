# enterprise-agent-platform

项目三：旗舰项目——生产级 Agent 应用平台。

## 目标

接入真实后端服务的生产级 Agent：Java 业务系统 + Python Agent + MCP 工具协议。

## 规划目录

```text
enterprise-agent-platform/
  agent-python/         # LangGraph Agent
  mcp-server-java/      # Java 业务与 MCP 工具
  java-client/          # 可选 Java 客户端
  web/                  # 简单演示界面，可选
  evals/                # 数据集、评测脚本、报告
  security-tests/       # 注入、越权、工具滥用测试
  deploy/               # Docker Compose 与配置示例
  docs/                 # 架构、ADR、故障报告、演示脚本
```

## 技术栈

| 层 | 技术 |
|---|---|
| Agent | LangGraph (Python) |
| 业务 | Java / Spring Boot |
| 工具协议 | MCP |
| 检索 | pgvector |
| 缓存 | Redis |
| 部署 | Docker Compose |
| 可观测性 | Langfuse / OpenTelemetry |
| 测试 | pytest、JUnit、Testcontainers |

## 关键要求

### 安全（必须）

- 所有写操作默认作用于**模拟业务服务**，不碰真实数据
- 工具调用必须有超时、参数校验、权限检查
- 必须包含注入、越权、工具滥用测试

### 文档产出

- `docs/architecture.md` —— 架构设计
- `docs/adr/` —— 架构决策记录
- `docs/evaluation-report.md` —— 评测报告
- `docs/security-report.md` —— 安全测试报告

### 指标要求

**所有指标必须能由仓库脚本重新计算**，不接受手工数据。

详见学习计划文档「五、三个作品集项目的详细规格」与「六、评测指标手册」。

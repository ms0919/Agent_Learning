# llm-agent-from-scratch

项目一：从零手写 Agent。

## 目标

不依赖框架，用原生模型 API 手写工具调用循环，理解 Agent 的最小可行实现。

## 规划目录

```text
llm-agent-from-scratch/
  src/                  # 源码
  tests/                # 测试
  docs/                 # 设计与实验报告
  .env.example          # 环境变量模板
```

## 技术栈

- Python 3.11+
- 原生 OpenAI 兼容 API（不引入 LangChain 等框架）
- pytest 测试

## 安全要求

- API Key 走环境变量，不硬编码
- 工具调用必须有超时、参数校验和权限检查

详见学习计划文档「五、三个作品集项目的详细规格」。

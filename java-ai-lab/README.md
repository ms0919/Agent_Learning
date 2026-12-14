# java-ai-lab

Spring AI / LangChain4j 实验区。

## 目标

作为 Java 后端开发者，验证在 JVM 生态里接入大模型的实际方式，避免重复做同构 Demo。

## 规划目录

```text
java-ai-lab/
  spring-ai-demo/       # Spring AI 实验
  langchain4j-demo/     # LangChain4j 实验
  docs/                 # 对比笔记
```

## 技术栈

- Java 17 或 21（具体以 Spring AI 稳定版兼容矩阵为准）
- Maven 或 Gradle
- Spring AI（主线）/ LangChain4j（辅助了解）

## 注意

学习计划 §3.2 明确要求：**不同时精通多个框架**，`LangChain4j` 只做辅助了解，避免重复做多个同构 Demo。

## 安全要求

- API Key 走环境变量或 `application-local.yml`（已被 .gitignore 忽略）
- 仓库只提交 `.env.example` 或配置模板
